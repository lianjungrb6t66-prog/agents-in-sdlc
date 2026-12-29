---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合、そのガイダンスを Copilot が利用できるようにします。[指示ファイル][instruction-files]には、求めるコードだけでなく、その構成方法も記載します。フィルタリングを実装したので、Copilot が使用した指示を確認し、ドキュメントの標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパス別の指示ファイルがエージェントに伝わる方法を確認します。
- コーディング標準が守られるよう指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインや要件があります。

- コメントではコードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数には、該当する場合は注入可能な `db` 引数を含め、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連コードを変更したときはコメントを最新に保ちます。
- 既存のフォーマットと lint の指針を維持します。

指示ファイルを使って Copilot に必要な情報を伝え、これらのプラクティスに沿って作業できるようにします。

## 指示ファイル

カスタム指示を使うと、Copilot がコーディングスタイルや要件を理解するためのコンテキストや好みを伝えられます。コーディング規約、ライブラリ、含めたいコメントの種類などを指定して、より適切な提案やコード生成を促せます。リポジトリ全体、または特定のファイル種別に対する指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の指示ファイルです。ほとんどのリクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに適用するガイドラインを記載します。

> [!NOTE]
> ほかの指示形式と対応状況は環境によって異なります。特定形式に依存する前に、[カスタム指示の対応状況に関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、すでに複数の指示ファイルが含まれています。変更による影響を見る前に、既存のファイルを確認します。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディングに関するガイダンスを確認します。この指示は、このリポジトリでの Copilot とのやり取りすべてに適用されます。
4. `.github/instructions` フォルダーを開き、Astro ファイル、Drizzle データレイヤー、テストなどの指示ファイルを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、指示を適用するファイルを指定する glob を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、別の指示ファイルや既存のプロジェクトファイルへのリンクを確認します。指示を小さく再利用可能なファイルに分割し、Copilot が参考にできる例を示す方法がわかります。

## チームの指針に合わせて指示ファイルを更新する

既存のファイルはよい出発点ですが、まだ不足があります。中心となる `copilot-instructions.md` を変更し、新たに生成する TypeScript コードに TSDoc コメントを付けるよう指示します。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** セクション（35 行目付近）を見つけます。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を保存した後、フィルタリングの会話を終了して再開します。機能のコンテキストを保持しながら、新しい指示を読み込めます。

1. フィルタリングの会話を開いている場合は、`/exit` を入力して終了します。Copilot CLI が会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. Copilot に更新後の指示を適用するよう依頼します。

   ```plaintext
   指示とコードガイダンスを更新しました。生成したコードをこのガイダンスに合わせて更新してください。
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが生成され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを得る方法を確認し、新しい標準を機能に適用しました。次のことを行いました。

- リポジトリの指示とパス別の指示ファイルがエージェントに伝わる方法を確認した。
- コーディング標準が守られるよう指示ファイルを更新した。
- 指示ファイルがコードに与える影響を確認した。

次は再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して行えるようにします。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [カスタム指示の対応状況][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
