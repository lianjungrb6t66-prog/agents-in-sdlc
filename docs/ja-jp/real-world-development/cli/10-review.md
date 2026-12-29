---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、今後の学習リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の開発ワークフローを一貫して進めました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、フィルタリングの Issue を見つけた。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプルリクエスト（PR）を手動でマージした。
- フィルタリングの Issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューした。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリング機能を確認した。
- 品質保証（QA）カスタムエージェントを作成、選択し、要件、カバレッジ、スキルの結果、ブラウザーでの根拠を評価した。
- フィルタリングに関する変更全体をレビューし、Agent Merge にフィルタリングの PR を任せた。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使うスラッシュコマンドを確認した。

## 作成したもの

このワークショップには、更新済みの `main` からそれぞれ別のブランチを作成して取り組む、2 つの PR の段階があります。

1. **星評価:** 既存の `starRating` と評価がない場合の表示をゲームカードに追加します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

ワークショップを簡略化するため、フィルタリングの計画から PR の作成までを同じ会話とブランチで進めました。

## さまざまな方法による検証

自動テスト、ブラウザーでの手動確認、MCP を使った Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルではユニットテスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、要件とテストカバレッジの確認にこれらの結果を加えてから PR に進みました。

追加するテストは、実際に不足している箇所を補う必要があります。QA の実行結果として追加テストが不要になる場合もあります。変更を加えたら、コードと根拠をレビューし、関連する検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールは、作業結果に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。これらのカスタマイズを会話間で再利用し、チームの必要に合わせて調整してください。指示は標準を設定し、スキルは繰り返し行うタスクをまとめ、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけではなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選択します。構築前の方針検討には **Plan**、範囲を絞った変更を対話形式で進めるには **Interactive**、十分に範囲を決めたタスクには **Autopilot** を使います。定型的な変更には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じく、コンテキストも重要です。何を、なぜ、どのように構築するかを明確に説明すると、結果が大きく変わります。

## さらに試す

中心となるワークフローを完了しました。Copilot CLI には、ほかにも便利な機能があります。

- `/review` でコードレビューエージェントに変更を分析させる。
- `/rubber-duck` で問題を話し合い、別の視点から考える。
- `/fleet` で独立したサブタスクを並行して進める。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送る。

## 次のステップ

どのツールも、使い続けることが上達への近道です。本番コード、趣味のコード、長い間作りたいと思っていた小さなアプリなどで試してください。チームと学びを共有し、お互いの経験から学びましょう。いつものように、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境を確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
