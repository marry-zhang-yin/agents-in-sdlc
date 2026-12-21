---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。作業方法や背景情報を Copilot が参照できるようにする方法の 1 つが、コード生成の指針を伝える[指示ファイル][instruction-files]です。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパス指定の指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約が Copilot に伝わる方法を確認します。
- 既存の指示を使って、絞り込み機能の最初のデータ部分 (publishers ヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい規約を追加します。
- 同じプロンプトをもう一度実行し、生成コードに新しい規約が反映されることを確認します。
- 指示の変更と絞り込みの基盤を `main` にコミットし、次の演習で新しい指示を使えるようにします。

> [!CAUTION]
> 生成コードが設定した規約の一部に従わない場合があります。Copilot は確率的に動作します。この演習では、出力の文字列が完全に一致することではなく、指示の更新後に傾向が変わることを確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データレイヤーには必ずユニットテストを作成します。
- UI はダークモードを使い、現代的な見た目にします。
- コードのドキュメントには TSDoc のコメントを使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

指示ファイルを使い、Copilot がこれらの慣行に沿って作業できるようにします。

### カスタム指示

カスタム指示では、コーディングスタイルや要件に関するコンテキストを Copilot に伝えます。規約、ライブラリ、コードに含めるコメントなどを指定し、関連性の高い提案やコードを生成できるようにします。

指示ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送信されます。技術スタック、開発内容の概要、ベストプラクティスなど、プロジェクト全体に関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスクに関する指針を記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ単位の指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使ってコードを生成します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの形式の指示ファイルにも対応しています。詳細は[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

このプロジェクトにある例を参考に、次の点を意識してください。

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体的な規約など、プロジェクト全体に関係する情報を記載します。
- `*.instructions.md` には、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイルの種類や、特定のタスクに関する指針を記載します。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示します。

指示ファイルの作成にも AI の使い方にも唯一の方法はありません。プロジェクトで試しながら適切な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルの生成を依頼することもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境によって操作が異なります。
>
> ひな形を探している場合は、指示ファイルやカスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

1. Codespace に戻ります。
2. エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内には、**GitHub Actions Workflows** の指示もあります。これらは Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどに関する指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドが、適用対象のファイルを指定する glob を設定していることを確認します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルやプロジェクト内のファイルへのリンクを確認します。指示を再利用しやすい単位に分け、Copilot が例を参照できるようにします。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの規約が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc コメントとファイルヘッダーに関する規則を追加します。

## 変更用ブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開きます。**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示を使ってプロンプトを送信します。後で指示を更新し、同じプロンプトの結果を比べます。

1. 前の演習で開いたエディタータブを閉じ、必要なコンテキストだけを Copilot に渡します。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント一覧から **Agent** を選び、ファイルの変更を許可します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、ヘルパーとテストを含むファイルを更新します。
6. ヘルパーが、最初の引数として `db` クライアントを受け取り、パブリッシャーの型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 生成されたコードに TSDoc コメントとファイル単位のコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもコメントを追加する可能性があります。その場合も問題ありません。この演習では、指示を更新した後の一貫性向上を確認します。

## リポジトリの規約を追加する

`.github/copilot-instructions.md` を更新し、コード提案の品質を高めるため、リポジトリの規約を記載します。

1. `.github/copilot-instructions.md` を開き直します。
2. **Code formatting requirements** セクション (27 行目付近) を探します。現在の規約には、コード内ドキュメントについてのルールがありません。
3. 既存の規約の下に次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体の指示は `.github/copilot-instructions.md` に、言語やタスクに関する指示は `*.instructions.md` に記載できます。ここで追加する規約はプロジェクト全体に適用するため、リポジトリ単位のファイルに記載します。

## 同じプロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot に対象ファイルを示します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 生成されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト規約を伝え、次の演習で使うコードに適用できました。

## 指示とブランチをコミット、プッシュする

指示ファイルもほかのファイルと同様に、ソース管理で管理します。変更をコミットしてブランチをリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、ターミナルを開きます。
2. `git status` を実行し、指示の変更とヘルパーが含まれていることを確認します。

   ```bash
   git status
   ```

3. 指示の変更と、ヘルパーのために Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの関連変更が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント規約の Issue と関連付けたプルリクエストを作成します。GitHub ツールはすでにプロジェクトに接続されているので、Copilot に Issue を探して PR を作成し、マージを依頼します。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上で操作します。プロジェクトテンプレートでは GitHub ツールが事前に接続されているため、追加設定は不要です。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められる場合があります。表示された案内に従ってください。Model Context Protocol (MCP) による接続方法は、後の演習で説明します。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Chat ビューを開き、エージェント一覧で **Agent** を選択します。
3. 次のように依頼し、指示の更新とパブリッシャーヘルパーの作成を説明する PR を現在のブランチから作成します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が GitHub 操作の **Allow** を求めた場合は、操作内容を確認して許可します。
5. PR が作成されたら、次のプロンプトでマージし、ローカルのブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. GitHub 操作やシェルコマンドの実行許可を求められた場合は、内容を確認して許可します。

これで GitHub Copilot の支援を使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存の指示でコード生成プロンプトを送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する規約を追加しました。
- 同じプロンプトを再実行し、生成コードに規約が反映されることを確認しました。
- 次の演習で使う指示とヘルパーの基盤を `main` にコミットしました。

次は[エージェントモード][next-lesson]で指示を活用し、Copilot にコードベース全体にわたる機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
