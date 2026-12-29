---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキストの管理、モデルの選択、セッションの共有、任意のクラウドへの委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

一般的な CLI ツールと同じく、GitHub Copilot CLI にも多くのスラッシュコマンドがあります。これらのコマンドでは、高度な機能、内部の情報、追加の構成オプションを利用できます。これまで `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などのコマンドを使いました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使って、Copilot が会話のコンテキストを管理する方法を確認します。
- `/model` で利用可能なモデルを確認します。
- `/share` でセッションをエクスポート、共有する方法を学びます。
- 並列作業、worktree、cloud agent への委任に使えるコマンドを確認します。

## シナリオ

CLI の中心的なワークフローを完了しました。ここでは、コンテキストの管理、モデルの切り替え、セッションの共有、[Copilot cloud agent][about-cloud-agent]への任意の委任など、ほかの機能を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑な作業では、モデルのコンテキストウィンドウの上限に達する場合があります。Copilot CLI は必要に応じて会話を自動的にコンパクト化します。また、スラッシュコマンドを使って状態を確認したり、自分でコンパクト化したりできます。

1. Codespace に戻り、Copilot CLI が開いていない場合はリポジトリのルートから起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域の内訳を確認します。
4. 会話をコンパクト化します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を実行して結果を比較します。会話がすでに短い場合、あまり変化しないことがあります。

> [!NOTE]
> コンテキストウィンドウが埋まると、Copilot CLI は自動的にコンパクト化します。タイミングを自分で決める場合は `/compact` を実行します。無関係なタスクに切り替えて会話を新しくしたい場合は、`/clear` または `/new` を使います。

## モデルを選択する

モデルごとに得意なことが異なり、開発者によって好みも異なります。Copilot CLI では、利用可能なモデルを確認して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを使うか、別のモデルを選ぶか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有すると、AI ツールの活用方法を高められます。`/share` コマンドを使うと、セッションを Markdown または HTML ファイルにエクスポートしたり、共有リンクを作成したり、GitHub gist として公開したりできます。

1. `/help` を実行し、インストールされているバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、ローカルの Markdown エクスポートなら `/share file` など、目的に合った方法を選びます。
3. エクスポートした内容を他の人に送信または公開する前に確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有する予定のないリポジトリや会話の内容は公開しないでください。

## 任意: 作業を拡大または委任する

ワークショップの中心的な内容は完了です。Copilot CLI には、大きなタスクに使えるコマンドも用意されています。

- `/fleet` は、独立したサブタスクに分けて複数のサブエージェントを並行実行できます。
- `/worktree` は、別のタスク向けに独立した Git worktree を作成できます。
- `/delegate` は、非同期に作業してプルリクエストを開くことがある Copilot cloud agent にタスクを送信できます。

これらのコマンドは追加の worktree やリモートの作業を作成することがあるため、任意です。試す場合は、範囲を明確にした新しいタスクを始め、通常のワークフローに沿って結果をレビューしてください。非同期エージェントの作業をさらに知りたい場合は、[cloud agent のワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使うと、構成を変更したり、セッションを共有したり、内部の動作を確認したりできます。このレッスンでは、次のことを行いました。

- `/context` と `/compact` を使って、Copilot が会話のコンテキストを管理する方法を確認した。
- `/model` で利用可能なモデルを確認した。
- `/share` でセッションをエクスポート、共有する方法を学んだ。
- 並列作業、worktree、cloud agent への委任に使えるコマンドを確認した。

Copilot CLI にはほかにも多くのスラッシュコマンドがあります。[学習内容を振り返り][next-lesson]、次のステップを確認して学習を続けましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
