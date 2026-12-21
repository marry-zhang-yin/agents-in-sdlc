---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップアプリケーションです。エージェントを使った開発を、集中して作業できる単一のワークスペースにまとめます。複数のエージェントセッション、切り替え可能なセッションモード、共有 Canvas、GitHub Issue とプルリクエストのネイティブな管理機能を備えています。**Agent Merge** はリベース、レビューへの対応、継続的インテグレーション (CI) の修正、マージを通じてプルリクエストを進めます。

このワークショップでは、Tailspin Toys の一連のワークフローを順番に進めます。

1. プロジェクトを準備し、アプリをインストールして、リポジトリに接続し、ワークスペースと初期バックログを確認します。
2. 星評価の変更に取り組み、ブラウザーで確認して、最初のプルリクエスト (PR) を手動でマージします。
3. 絞り込み機能の Issue から始め、**Plan** モードで方針を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの指示を更新し、絞り込み機能の作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズし、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーで絞り込み機能を確認します。
7. 品質保証 (QA) カスタムエージェントを作成し、要件、テスト範囲、検証結果をレビューします。
8. 絞り込み機能の変更全体をレビューし、2 つ目の PR に Agent Merge を使います。
9. Canvas を利用できるか確認した後、Database Explorer を使い、リポジトリに接続したトリアージ用 Canvas を作成してテストします。必要な機能を利用できない場合は、制約を記録し、読み取り専用の代替手段を使うか、まとめに進みます。

ワークショップに集中できるよう、作成する PR は 2 つです。1 つ目は星評価、2 つ目は絞り込み機能と指示、スキル、QA プロファイル、テストの変更です。それぞれ、更新済みの `main` から開始します。絞り込みと品質のワークフローでは、同じセッション、worktree、ブランチを使い、各ツールを試しながら作業を続けます。最後の Canvas 演習も同じセッションで行い、PR の手順を繰り返さずに共有スペースの作成とテストに集中します。

## レッスン

| レッスン | トピック | 実施する内容 |
| ------ | ----- | ---------------- |
| [0. 前提条件とセットアップ][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトのコピーを作成します |
| [1. Copilot app をインストールする][ex1] | セットアップ | アプリをインストールし、プロジェクトに接続して、ワークスペースを確認します |
| [2. 星評価を追加する: 手早く成果を出す][ex2] | 最初の変更 | 既存の評価と null の場合の表示を追加し、1 つ目の PR をマージします |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で構築して、Interactive モードでレビューします |
| [4. カスタム指示で Copilot を導く][ex4] | コンテキスト | 指示を確認、更新し、絞り込み機能の作業に適用します |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 繰り返し可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの確認 | Customize で MCP を設定し、絞り込み機能の動作を確認します |
| [7. QA エージェントを作成して使う][ex7] | 要件とテスト範囲 | 専門エージェントのプロファイルを作成して選択し、最終的な検証結果を集めます |
| [8. 機能の PR を作成してマージする][ex8] | レビューとマージ | 絞り込み、指示、スキル、QA プロファイル、テストをレビューし、2 つ目の PR に Agent Merge を使います |
| [9. Canvas を試して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに接続したトリアージ用 Canvas を作成してテストします |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、さらに学ぶためのリソースを確認します |

## 前提条件

ワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかを実行するコンピューター
- [ ] コンピューターにインストールした [Git][install-git]

> [!TIP]
> 有料プランを利用できない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、どの実行環境でもすべての演習に取り組めます。

> [!NOTE]
> Copilot app は Codespace ではなくローカルコンピューターで動作します。そのため、[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトのコピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を利用する場合、管理者が **GitHub Copilot app** ポリシーを有効にする必要があります。この設定は Copilot CLI のポリシーとは別です。

## はじめに

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
