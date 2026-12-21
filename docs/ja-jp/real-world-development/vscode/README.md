---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** から、普段使っているコードエディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat のエージェントモードを使い、MCP 経由で外部ツールに接続し、カスタムエージェントを活用します。IDE を離れずに作業でき、Copilot はファイル、ターミナル、問題を確認できます。

最初にカスタム指示を追加し、Copilot がその指示に従うことを確認します。次にエージェントモードを使って、UI、データレイヤー、テストにわたる絞り込み機能を実装します。続いて Playwright MCP サーバーを接続し、ブラウザーを操作する Copilot で機能をテストしてからプルリクエストを作成します。最後にアクセシビリティ対応のカスタムエージェントを確認して使い、エディターを離れずに Copilot の変更を監視、調整、改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Code でカスタム指示を追加して動作を確認します |
| [2. エージェントモード][ex2] | コード生成 | エージェントモードで絞り込み機能を実装します |
| [3. Playwright を使った MCP][ex3] | 外部ツール | Playwright MCP サーバーを使って、ブラウザーで機能をテストします |
| [4. カスタムエージェント][ex4] | 専門エージェント | カスタムエージェントを確認して使います |
| [5. エージェントを管理する][ex5] | 監視 | エージェントセッションを監視して指示を出します |
| [6. 反復して改善する][ex6] | レビュー | Copilot の作業をローカルで確認し、次の手順を選びます |
| [任意: Foundry を取り入れる][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit でモデルを準備し、エージェントをデプロイして、3 つのモジュールを通じてサイトに接続します |

## 前提条件

ワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] GitHub Codespaces にアクセスできること

> [!TIP]
> 有料プランを利用できない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どの実行環境でもすべての演習に取り組めます。

[callout-student-plan-education]: https://github.com/education/students

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
