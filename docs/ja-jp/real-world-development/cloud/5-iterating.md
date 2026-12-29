---
title: "演習 5: GitHub Copilot の作業を改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot にユーザー体験の向上や機能追加に関するタスクを複数依頼しました。コードへのドキュメント追加、デザインチームが改善できる関連ゲーム機能の作成、ハイコントラストモードとライトモードを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを返して、チームのコードレビューを有効にする前に成果を改善します。

### シナリオ

これまで何度も説明したように、生成 AI を使ってもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。まず、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認し、その後チーム向けのレビューを有効にします。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を保つためのセキュリティ制約があります。

- Copilot はリポジトリへの読み取りアクセス権のみを持ち、書き込みはコード用ブランチに限られます。
- cloud agent は GitHub Actions 内で、作業用に独立した一時的な環境を作成します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- [外部リソースへのアクセスはデフォルトで制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーへのアクセスも制限されます。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加するために GitHub Copilot cloud agent が作成した最初のプルリクエスト（PR）を確認します。GitHub.com の通常の PR 画面を使います。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。デフォルトで外部リソース（外部 MCP サーバーへの呼び出しなど）へのアクセスが制限されているため、想定される動作です。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は、Copilot が完了するまで待ちます。数分かかる場合があるので、休憩したり、学習内容を振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選択して変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc の doc コメントや、その他のドキュメントを確認します。変更の詳細は状況によって異なります。

    確認するときは、演習 2 の冒頭で確認したカスタム指示ファイルに由来する TSDoc の doc コメント、TypeScript の規約、ファイルコメントのヘッダーも確認します。

6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションでワークフローがキューに追加されたことを確認します。問題がなければ、単一の Astro アプリに対するプロジェクトのチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot とやり取りする方法はほかにもあります。チームメンバーに依頼するように、PR のコメントやコードへのインラインコメントで Copilot にメンションできます。Copilot はコメントを確認して、変更に対応する新しいセッションを開始します。結果は確定的ではないため、依頼文を一つに限定することはできません。たとえば、次のような変更を依頼できます。

- 各コードファイルの先頭に、ファイルの役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript ファイルと Astro ファイルに TSDoc の doc コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の例、またはコードベースに追加したいドキュメントについての別の提案を使い、**@copilot** にメンションして生成されたドキュメントへの変更をコメントで依頼します。
2. **View Session** を選択し、Copilot の作業を確認します。Copilot が更新用の新しいセッションを開始することを確認します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

納得できるまで改善を続けてください。準備ができたら、ドラフト PR をレビュー可能にして `main` ブランチにマージできます。

![PR をレビュー可能にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

次に、ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を開きます。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す表示を確認します。
7. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションでワークフローがキューに追加されたことを確認します。問題がなければ、単一の Astro アプリに対するプロジェクトのチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace を開いてターミナルで次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名、例: **copilot/fix-8** に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同じように、追加の変更をコメントで依頼して反復改善できます。たとえば、表示する関連ゲームの数を変えたり、カスタム指示の更新**前**に依頼した作業だったため、コメントヘッダーと TSDoc の doc コメントを追加したりできます。**Conversation** タブにコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタムエージェントで実装した機能を確認します。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 で Mission control から追加を依頼したライトモードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は、Copilot が完了するまで数分待ちます。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 次の点を中心に、実装を確認します。
   - 表示モードを切り替える UI
   - 利用者の設定を保持する local storage の使い方
   - ハイコントラストモードとライトモードの CSS またはスタイル変更
   - アクセシビリティ属性（ARIA ラベル、キーボード操作など）
   - 表示モードを切り替える JavaScript / TypeScript コード

6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローの承認待ちを示す表示を確認します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションでワークフローがキューに追加されたことを確認します。問題がなければ、単一の Astro アプリに対するプロジェクトのチェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace を開いてターミナルで次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えを試します。ページを再読み込みした後も設定が保持されることを確認します。

アクセシビリティ用カスタムエージェントが、アクセシビリティのベストプラクティスに沿って Copilot の実装をガイドしたことを確認してください。アクセシビリティに関する問題や改善点を見つけたら、前の PR と同じようにコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — さらに作業を委任する

cloud agent には、実際のバックログの作業を渡し、その間に別の作業を進める方法が適しています。この習慣を身に付けるため、リポジトリに Issue をいくつか追加して Copilot に割り当ててみましょう。たとえば、次のような内容を試せます。

- ゲーム詳細ページに支援者向けの関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent のハーネスを完了しました。これらのレッスンでは次のことを行いました。

- **リポジトリに含まれるカスタム指示ファイルを確認**し、cloud agent の出力にどのように反映されるかを確認しました。
- **Copilot cloud agent に Issue を割り当て**、環境を準備し、計画を立て、非同期で作業する様子を確認しました。
- **アクセシビリティ用カスタムエージェントを作成して利用**し、ハイコントラストモードとライトモードの切り替えを追加しました。
- **Copilot agents ページを Mission control として利用**し、作業中のアクセシビリティセッションを監視、誘導しました。
- **cloud agent のプルリクエストをレビューして改善**し、`@copilot` に変更を依頼してワークフローを承認しました。

## 振り返りと次のステップ

Cloud agent のハーネスを完了しました。さらに学習する場合は、ほかのハーネスで今回の内容を補完できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェントモードや MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、cloud agent との任意の `/delegate` 連携を使い、ターミナルからレビュー済みの変更を 2 つ届けます。

自身のリポジトリで、次のアイデアを試してみましょう。

- リファクタリングやテストカバレッジに関する Issue を cloud agent に割り当てる。
- 別の分野向けのカスタムエージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
