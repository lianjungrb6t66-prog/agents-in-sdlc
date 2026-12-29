---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織が、未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなどの技術的負債に悩んでいます。GitHub Copilot の cloud agent は、コードの更新や機能追加などを自律的に実行できます。作業が終わると、人間がレビューできるドラフト PR を作成します。これにより、面倒な作業を任せ、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次のことを行います。

- コード生成環境をカスタマイズします。
- 操作を安全に実行する方法を確認します。
- 明確に範囲を定めた Issue の重要性を学びます。
- Issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した開発者は、ドキュメントを十分に整備していません。まず、アプリケーションのエクスポートされた関数すべてに TSDoc の doc コメントを追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示して、閲覧を続けられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使えるものがあれば十分です。これは対応が必要な課題ですが、現時点では優先度の高い Issue がほかにあります。

このような作業は後回しになりがちですが、Copilot cloud agent に割り当てるのに適しています。開発者がほかの作業を進めている間に cloud agent が非同期で作業し、後から成果をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)方法などで作業を依頼できます。割り当て後、Copilot は進捗を記録するドラフトプルリクエストを作成し、環境を準備してタスクを開始します。作業中も完了後もセッションを確認できます。提案内容のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な作業にも複雑さがあります。[Copilot cloud agent に依頼する作業範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペアプログラマーとして扱い、段階的に進めて学び、試し、調整します。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示とその役割を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認し、後でその影響を確認できるようにします。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクションで、TypeScript の規約と TSDoc の doc コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、作成されたプルリクエストに TSDoc の doc コメント、TypeScript の規約、ファイルコメントのヘッダーが反映されているかを確認してください。後の演習で PR をレビューするときにも確認します。

## Copilot cloud agent の開発環境を設定する

コードを作るときは、開発環境を用意し、セットアップスクリプトを実行しておく必要があります。Copilot にタスクを割り当てる場合も同じです。cloud agent は SWE と同じように作業します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業開始前に実行する特別なセットアップワークフローを `.github/workflows/copilot-setup-steps.yml` に作成すると、[環境をカスタマイズ][setup-workflow]して必要な開発ツールや依存関係を利用できるようにできます。このラボでは、学習を進めやすいように事前設定されています。単一の Astro アプリに必要な Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションとシードを適用した SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各手順*に必要な最小限の権限を設定します。Copilot は操作用に独自のトークンを取得します。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の一部でリポジトリをクローンする場合は、`contents: read` 権限が必要です。手順でクローンしない場合は、完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストに必要なデータを用意するため、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

通常の GitHub ワークフローと同じ形式ですが、主なポイントがいくつかあります。

- `copilot-setup-steps` という単一のジョブがあります。Copilot がプルリクエストの作業を始める前に、GitHub Actions でこのジョブが実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずにセットアップが成功するかを確認するのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、多くのプロジェクトでは情報が古かったり、ドキュメントが不足していたりします。この種の技術的負債を放置すると、生産性が下がり、コードベースの保守や新しい開発者の参加が難しくなります。Copilot はドキュメントの作成が得意なので、cloud agent に割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを作成します。後の演習で成果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue の画面を開きます。
4. **Blank issue** を選択して Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    組織では、役立つ場合に関数やメソッドへ TSDoc コメントを付けることが求められています。しかし、最近の更新ではこの標準が守られていません。動作を明確にできる箇所に TSDoc コメントを追加するよう、既存のコードを更新してください。
    ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択し、割り当て画面を開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 作成されたプルリクエスト（PR）を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。新しい PR が表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成したことを確認します。

> [!NOTE]
> Copilot が PR に TODO リストを表示するまで数分かかる場合があります。Copilot は環境（前述のワークフロー）を作成し、プロジェクトを分析して、課題に取り組む方法を決めています。

13. リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションを表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されていない場合は、ウィンドウを更新してください。

16. セッションをライブで確認し、Copilot がコードを調査して状況を把握し、計画を検討して決定した後、コードを作成する流れを確認します。

これには数分かかります。Copilot cloud agent の主な利点は、作業を非同期で実行し、ほかの作業に集中できることです。別のタスクも cloud agent に割り当て、その間にアプリケーションへ機能を追加する作業に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の一つは、作業を分担できることです。デザインチーム向けの関連ゲーム表示に時間がかからないとしても、その時間をほかの作業に充てられます。これも cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue の画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択し、割り当て画面を開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことがわかります。

![Copilot が Issue に取り組んでいることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent は SWE と同様に動くため、常に監視する必要はありません。完了後にレビューできます。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents] を使って Issue を非同期に処理する方法を確認しました。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などを Copilot に依頼できます。

次の内容を学びました。

- コード生成環境のカスタマイズ
- 操作を安全に実行する方法
- 範囲を明確に定めた Issue の重要性
- Issue を Copilot に割り当てる方法

cloud agent がバックグラウンドで作業している間に、カスタムエージェントの作成と利用に取り組みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示にも対応します。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
