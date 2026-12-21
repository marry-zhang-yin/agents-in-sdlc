---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さな変更でも、通常は複数のファイルを更新し、テストなどを実行する必要があります。開発者は必要なファイルを探して変更し、テストを実行し、問題を修正します。ファイルの見落としがあれば、再び更新します。

Copilot エージェントモードを使うと、IDE の中でより自律的に作業できます。既存のプロジェクト構成を調査し、必要なファイルを更新し、テストを実行して、見つかった問題を自動的に修正します。エージェントモードで新しい機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途向けです。エージェントモードは IDE で作業し、すばやいフィードバックと対話を可能にします。cloud agent はチームメンバーのように非同期で作業し、Issue やプルリクエストを通じてやりとりします。

この演習では、次の方法を学びます。

- Copilot エージェントモードでプロジェクトを調査し、関連ファイルを特定して、複数の変更を連携して行う。
- UI とデータレイヤーにわたって機能を実装する。
- 生成された変更とテストをレビューしてからコードベースにマージする。

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリやパブリッシャーで絞り込めるようにします。前の演習ですでに publishers ヘルパーを追加したので、Copilot エージェントモードでデータレイヤー、UI、テストの残りを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。単一の Astro アプリであり、ビルド時に静的 HTML を生成します。ページは frontmatter から Drizzle ORM を介してローカル SQLite データベースを直接参照します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使うスコープ付き Astro `<script>` を使います。

### Web サイトを起動する

`npm run dev` タスクで、単一の Astro 開発サーバーを起動できます。

1. Codespace に戻ります。前の演習の後で `main` にいることを確認します。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 絞り込み機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動転送されます。これは Codespace の Web サーバーに接続するプライベートなトンネルです。

### Web サイトを確認する

Web サイトの主な機能は次のとおりです。

- **ホームページ**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどを確認できます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開きます。**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に用意されます。Copilot に一覧を表示してもらいます。

1. Chat ビューのエージェント一覧から **Agent** を選択します。エージェントモードでは、自律的に変更を計画・実装し、ターミナルコマンドやツールを実行できます。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップは特定のモデルを推奨するものではありません。作成時に Claude Sonnet 4.5 を使ったため、比較的一貫した体験になるよう記載しています。LLM は確率的に動作するため、提案は例と異なる場合があります。これは通常の動作です。

> [!NOTE]
> LLM の性質上、Copilot が別の MCP コマンドを使う場合がありますが、タスクは同様に完了できるはずです。

3. 次のプロンプトを Copilot に送信して、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、Issue 一覧を取得するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot が利用者にとって役立つ順に Issue を優先順位付けしたことを確認してください。

## 指示ファイルを確認する

Copilot にコードを生成させる前に、作業のコンテキストを伝えるために使う指示ファイルを確認します。この演習では、Web サイトに機能を追加する方法が記載された [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の進め方に関するガイダンスを確認します。アーキテクチャ、コンポーネントの設計原則、テスト容易性、アクセシビリティ、Astro、Tailwind CSS、Drizzle などの指示ファイルへのリンクが含まれます。

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準とします。指示を再利用しやすく分割し、例やひな形を示せます。

## 絞り込み機能を実装する

絞り込み機能を完成させるには、少なくとも次の変更が必要です。

- データレイヤー (`src/lib/`) の絞り込みロジックを追加または調整する。
- 絞り込み動作のテストを追加または更新する。
- ゲーム一覧ページに絞り込み UI を追加する。

マージする前にテストが成功する必要があります。Copilot エージェントモードに実装を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選び、指示ファイルを追加します。

   ![UI 指示ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント一覧で **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が関連するデータヘルパー、UI、テストを探し、ファイルを更新してテストを実行する様子を確認します。

   ![Copilot がプロジェクトファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更して、テストを実行します。タスクの複雑さによっては数分かかります。作業中、エディターに **Keep** と **Undo** が表示される場合があります。作業の途中で選択する必要はありません。完了後に変更ごとに確認できます。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテスト実行の確認を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストに失敗したりする場合があります。Copilot は、エラーが検出されなくなるまでコード生成とテストを繰り返します。

   ![Copilot エージェントモードの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を試します。
11. 動作を確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードを使い、Tailspin Toys の Web サイトに機能を追加しました。この演習では、次のことを学びました。

- Copilot エージェントモードで UI とデータレイヤーにわたる機能を実装する。
- プロジェクトを調査し、関連ファイルを見つけて、連携した変更を行う。
- コードベースにマージする前に、生成された変更とテストをレビューする。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを開きます。

### ボーナス演習 — ページネーションを実装する

ゲームの一覧が増えた場合、ページネーションが必要です。この演習で学んだことを使い、Copilot にページネーションの実装を依頼します。既存の指示ファイルなどのベストプラクティスに従い、ページサイズを利用者が選択できるようにするか固定するかを決め、希望する動作を具体的に伝えてください。必要に応じて Copilot に追加の変更やコンテキストを伝えます。

## リソース

- [Copilot の Ask、Edit、Agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
