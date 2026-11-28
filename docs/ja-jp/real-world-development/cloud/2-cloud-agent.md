---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシ コード、バックログに残ったままの機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかるタスクを委任し、開発者がより大きな課題に集中できるようになります。

Copilot cloud agent で次の内容を確認します。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 範囲を明確にした Issue の重要性
- Copilot への Issue の割り当て

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを作成した委託先がドキュメントを残さなかったため、まずアプリケーションのエクスポート関数すべてに TSDoc ドキュメント コメントを追加したいと考えています。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。ゲーム詳細ページに同じカテゴリの他のゲームを表示し、完成度の高い実装ではなく、UX の受け入れテストに使える状態にします。現在はブロッカーですが、優先度の高い別の Issue があります。

どちらも、優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てると、開発者が別の作業を進めている間に非同期で処理できます。後で結果をレビューし、要件を満たしていることを確認します。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]方法などがあります。割り当てると、Copilot は進行状況を追跡するドラフト プル リクエストを作成し、環境を準備してタスクに取り組みます。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、プル リクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot に魔法はなく、考える作業を省略できるわけではありません。簡単そうに見える操作にも、掘り下げると複雑な面があります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして扱い、段階的に学び、試し、改善します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習ではカスタム指示とその働きを学びました。`.github/copilot-instructions.md` を実際に確認した場合は、その効果を後で確認できます。まだの場合は、cloud agent に作業を割り当てる前に、このリポジトリに用意された指示ファイルを読み取り専用で確認してください。

リポジトリの GitHub Web UI、または起動中の Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript の規約と TSDoc ドキュメント コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` に適用されます。

次のセクションで **Code lacks documentation** Issue を cloud agent に割り当てます。生成されたプル リクエストに TSDoc コメント、TypeScript の規約、コメント ヘッダーが反映されているか確認します。後の演習で PR をレビューするときにもう一度取り上げます。

## Copilot cloud agent の開発環境をセットアップする

コードの作成には、通常、特定の環境やセットアップ スクリプトが必要です。Copilot にタスクを割り当てる場合も同様で、ソフトウェア エンジニアのように作業を進めます。

Cloud agent は GitHub Actions を使って作業環境を構築します。`.github/workflows/copilot-setup-steps.yml` に[特別なセットアップ ワークフロー][setup-workflow]を作成し、作業開始前に実行することで、開発ツールや依存関係を利用できるようにできます。このラボでは、単一の Astro アプリ用に Node.js、プロジェクトの依存関係、E2E テスト用のブラウザー、マイグレーションとシードを適用した SQLite データベースを利用できるよう、設定済みのファイルを用意しています。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対し、可能な限り低い権限を設定します。Copilot の操作には専用トークンが使われます。
    permissions:
      # 依存関係のインストールなど、セットアップ中にリポジトリをクローンする場合は `contents: read` が必要です。クローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカル SQLite データベースをマイグレーションし、ビルドとテスト用データを追加します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じですが、次の点に注意してください。

- `copilot-setup-steps` という1つのジョブがあります。Copilot がプル リクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot が動かすのを待たずに、正常に実行されるかテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、情報が古かったり、まったくなかったりするプロジェクトもあります。技術的負債が放置されると生産性が低下し、コードベースの保守や新しいチーム メンバーの受け入れが難しくなります。Copilot はドキュメントの作成を得意とするため、cloud agent に割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを作成し、後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択して Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプル リクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のような内容です。新しい PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が To Do リストを作成します。

> [!NOTE]
> Copilot が環境を作成し (前述のワークフローを実行)、プロジェクトを分析して、問題に取り組む方法を判断するため、To Do リストが PR に表示されるまで数分かかることがあります。

13. リストと、Copilot が実行しようとしているタスクを確認します。
14. プル リクエストのタイムラインを下にスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ウィンドウを更新する必要がある場合があります。

16. ライブ セッションをスクロールし、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、方針を考え、コードを作成するまでの動きを確認できます。

この作業には数分かかる場合があります。Copilot cloud agent の主な利点は、非同期にタスクを進め、開発者が別の作業に取り組めることです。この利点を活かすため、もう1つのタスクを cloud agent に割り当ててから、アプリの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の1つは、作業を分けられることです。デザイン チーム向けの関連ゲーム機能に時間がかからない場合でも、その時間を別の作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す目の絵文字が Issue の最初のコメントに表示されます。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取り組んでいます。cloud agent はソフトウェア エンジニアと同じように作業するため、継続的に監視する必要はありません。作業が完了したらレビューできます。次は、カスタム エージェントの作成と使用を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を使うと、Issue を割り当てて非同期に作業を進められます。技術的負債の解消、新しい機能の作成、別のフレームワークへのコード移行などを依頼できます。

この演習では、次の内容を確認しました。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 範囲を明確にした Issue の重要性
- Copilot への Issue の割り当て

Cloud agent がバックグラウンドで作業している間に、次はカスタム エージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用できます][cloud-agent-mcp]。前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
