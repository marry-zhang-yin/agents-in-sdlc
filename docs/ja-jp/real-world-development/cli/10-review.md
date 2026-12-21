---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、参考リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、登録済みの絞り込み Issue を見つけました。
- 星評価を追加し、転送ブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- 絞り込み Issue から始め、Plan モードで方針を決め、Autopilot モードで実装して、Interactive モードでレビューしました。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込み機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの検証結果を確認しました。
- 絞り込み機能の変更全体をレビューし、その PR で Agent Merge を実行できるようにしました。
- コンテキスト、モデル、共有、任意の cloud agent への委任に使えるスラッシュコマンドを確認しました。

## リリースした内容

ワークショップでは、更新済みの `main` からそれぞれ別のブランチを作り、2 つの PR を作成しました。

1. **星評価**: ゲームカードに既存の `starRating` と未評価であることを示す表示を追加します。
2. **絞り込みと品質のワークフロー**: 絞り込み機能を実装し、指示を更新して機能に適用します。`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

絞り込み機能の計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめました。

## 複数の方法で検証する

自動テスト、自分で行うブラウザー確認、MCP 経由で Copilot が行うブラウザー確認を使ってコードを検証しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、カスタマイズした形式で結果を報告しました。QA はこれらの結果に要件とテスト範囲のレビューを加え、PR の前にまとめて確認しました。

追加するテストは、実際に不足しているテストを補うものにします。新しいテストが不要という QA の結果が正しい場合もあります。マージを許可する前にコードと検証結果をレビューし、変更後は関連する検証を再実行してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。チームのニーズに合わせて、これらのカスタマイズを会話間で再利用し、調整してください。指示は規約を示し、スキルは繰り返し実行する作業を定義し、カスタムエージェントは専門的な役割を定義します。MCP サーバーは外部ツールに接続します。エージェントの要約だけではなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。実装前に方針を検討するときは **Plan**、変更を細かく確認しながら進めるときは **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選択します。

基盤となるツールだけでなく、コンテキストも重要です。何を、なぜ、どのように作るのかを明確に伝えると、出力が大きく変わります。

## さらに試す

主要なワークフローを完了しました。次の CLI 機能も試せます。

- `/review` でコードレビューエージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を話し合い、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して実行します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot cloud agent に作業を委任します。

## 次のステップ

ツールの使い方を身につけるには、実際に使い続けるのが一番です。本番コード、趣味のコード、長年作ってみたいと思っていた小さなアプリなどで試してください。学んだことをチームで共有し、互いの経験から学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境も試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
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
