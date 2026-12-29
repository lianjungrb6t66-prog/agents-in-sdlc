---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の向上や機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。

GitHub.com の[エージェントページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールはいくつかあります。この Mission control では、オープンなプルリクエスト（PR）があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼します。

## シナリオ

エージェントにハイコントラストモードの作成を依頼した後、チームはライトモードも追加したいと考えました。サイトのスタイル更新と切り替え機能をすでに実装しているため、ライトモードも含めるのが自然です。エージェントの作業を誘導して、ハイコントラストとライトモードの両方を追加します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メインペインと左ペインにあるタスクの一覧を確認します。割り当てたタスクとして、次のようなものが表示されます。
    - コードベースのドキュメント更新
    - ゲームを更新する API の生成
    - Web サイトへのハイコントラストモード追加
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。次のような手順が含まれる場合があります。
    - リポジトリのチェックアウト
    - Copilot が作業する環境の作成
    - MCP サーバーのセットアップ
    - 割り当てられたタスクを完了するための各種作業

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト（PR）ペインも確認します。PR と変更されたファイルを監視できます。

## cloud agent に追加の指示を出す

実行中のタスクを確認したので、ハイコントラストモードを作成している Copilot にライトモードの切り替えも依頼します。

1. ハイコントラストモードのタスクに対応するセッションを選択します。Copilot が付けたタイトルや作業状況によって、正確な表示は異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。作業開始後は、以下に似たメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    ハイコントラストモードとあわせて、ライトモードも追加してください。ユーザーが希望する表示モードを選べるように、こちらにも切り替えスイッチを用意してください。
    ```

    ![Copilot が作業中の cloud agent タスクで、Steer active session while Copilot is working ダイアログを表示](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot の作業を待つ

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを受け取った時点で実行中の手順を終えた後、新しい依頼を作業に反映します。

この作業にも数分かかるため、ここまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視、誘導する中心的な場所である Copilot agents ページを確認しました。Mission control で、実行中と完了済みのタスクを追跡し、作業を確認し、実行中のタスクを方向付けられます。

次の内容を学びました。

- Mission control とエージェントページで cloud agent のタスクを監視する方法
- 実行中のセッションに追加機能を依頼する方法

Copilot がアクセシビリティ機能を実装している間に、次は作成されたプルリクエストを[改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
