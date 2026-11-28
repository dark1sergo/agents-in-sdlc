---
title: "演習 2 - Copilot エージェント モードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリの小さな更新でも、通常は複数のファイルを変更し、テストを実行する必要があります。開発者は、必要なファイルを探し、変更を加え、テストを実行して、デバッグし、変更漏れがあればさらに修正します。この作業は何度も繰り返されることがあります。

Copilot エージェント モードを使うと、IDE でより自律的に作業できます。開発者と同じように、まずプロジェクトの構造を調べ、必要な変更を加え、テストなどのタスクを実行し、見つかった問題を自動で修正します。エージェント モードでサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる用途向けです。エージェント モードは IDE 内で動作し、すばやいフィードバックと対話を可能にします。Cloud agent はチーム メンバーのように非同期で作業し、Issue やプル リクエストを通じてやり取りします。

この演習では、次の操作を学びます。

- Copilot エージェント モードでプロジェクトを調べ、関連ファイルを特定して、複数のファイルを連携して変更します。
- UI とデータ レイヤーをまたいで新機能を実装します。
- コードベースにマージする前に、Copilot が生成した変更とテストをレビューします。

## シナリオ

ゲームの一覧が増えているため、ユーザーがカテゴリやパブリッシャーで絞り込めるようにします。前の演習でパブリッシャー ヘルパーを追加しました。残りのデータ レイヤー、UI、テストを Copilot エージェント モードで完成させます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、現在の機能を確認します。

Web サイトは、開発者をテーマにしたボード ゲームのクラウドファンディング プラットフォームです。ゲームを一覧表示し、詳細を表示します。Astro アプリはビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を通じてローカル SQLite データベースを直接参照します。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` にあり、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

Web サイトを起動する `npm run dev` タスクが用意されています。次の手順で GitHub Codespace から実行します。

1. 前の演習で使った Codespace に戻ります。`main` ブランチにいることを確認します。
2. Codespace で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押し、新しいターミナルを開きます。
3. フィルター機能の作業用ブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くように求めるダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。Codespace へのプライベート トンネルで Web サーバーをホストしています。

### Web サイトを確認する

Web サイトの主な機能は次のとおりです。

- **ホーム ページ**: タイトル、画像、説明を含むボード ゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加します。テンプレートからプロジェクトを設定すると Issue のバックログも自動的に作成されます。GitHub Copilot に内容を表示させます。

1. Chat ビューのエージェント選択メニューから **Agent** を選びます。**Agent** は複数のファイルにまたがる変更を計画・実装し、ターミナル コマンドやツールを実行します。

   ![Chat ビューでエージェントを選ぶ画面。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選びます。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップ作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。提案の一貫性を高めることが目的ですが、LLM は確率的に動作するため、結果が記載内容と異なることがあります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な動作により、Copilot は別の MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを Copilot に送信して、Issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択してすべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

ユーザーに最も役立つと思われる順に、Copilot が Issue の優先順位も付けています。

## 指示ファイルを確認する

Copilot にコードを生成させる前に、作業のコンテキストを提供する指示ファイルを確認します。Web サイトへの機能追加方法を説明する[ユーザー インターフェイス (UI) の指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関するガイダンスを確認します。アーキテクチャの概要、コンポーネントの設計、テスト容易性、アクセシビリティの原則、Astro、Tailwind CSS、Drizzle などのファイル向け指示へのリンクが含まれます。

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準とします。これにより、ガイダンスを再利用し、大きな指示を小さなファイルに分け、Copilot に例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の3種類の変更が必要です。

- データ レイヤー (`src/lib/`) の残りのフィルター ロジックを追加または調整します。
- フィルター動作のテストを追加または更新します。
- ゲーム一覧ページにフィルター UI を追加します。

また、コードベースにマージする前にテストが成功する必要があります。Copilot エージェント モードに機能を追加させます。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルの選択例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択メニューで **Agent** が選択されていることを確認します。

   ![Chat ビューでエージェントを選ぶ画面。](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データ レイヤー、UI、テストなど関連ファイルを探して変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトのファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調べ、ファイルを変更して、テストを実行します。タスクやコードベースの複雑さによって数分かかる場合があります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。作業中に選択する必要はなく、完了後に変更ごとに表示されます。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat ペインにテスト実行の確認ダイアログが表示された画面](../../../_images/ex3-agent-mode-run-tests.png)

8. Copilot がコード生成とテストを繰り返す間、停止したりテストが失敗したりすることがあります。タスクが完了し、エラーがないと判断されるまで反復します。

   ![Copilot エージェント モードのチャット セッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェント モードを使って、Tailspin Toys Web サイトに機能を追加しました。次の操作を行いました。

- Copilot エージェント モードで UI とデータ レイヤーをまたぐ機能を実装しました。
- エージェント モードでプロジェクトを調べ、関連ファイルを特定し、複数ファイルを調整しました。
- コードベースにマージする前に、生成された変更とテストをレビューしました。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プル リクエストを開きます。

### 追加の演習 — ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要になります。この演習で学んだ方法を使い、Copilot に実装を依頼します。既存の指示ファイルなどのベスト プラクティスに従い、ページ サイズをユーザーが選べるようにするか固定値にするか決め、求める実装に必要なガイダンスをプロンプトに含めます。Copilot に変更やコンテキストの追加を依頼して反復することもあります。これは Copilot を使う通常のワークフローです。

## リソース

- [Copilot の Ask、Edit、Agent モードの使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
