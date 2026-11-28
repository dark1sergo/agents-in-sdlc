---
title: "演習 5 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的とする複数のタスクに GitHub Copilot と取り組みました。コードにドキュメントを追加し、デザイン チームが改善できる関連ゲーム機能を構築し、ハイ コントラスト モードとライト モードの切り替えなどのアクセシビリティ機能を実装するよう依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送って改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを進めます。チーム全体にレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関して GitHub Copilot が提案した内容を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監視されていない状態で非同期にタスクを実行するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセスのみを持ち、コードを変更するブランチへの書き込みだけが許可されます。
- Cloud agent は GitHub Actions 内に一時的な独立環境を作成して実行されます。
- GitHub Actions ワークフローを実行するには、人間の承認が必要です。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent がコードにドキュメントを追加した最初のプル リクエスト (PR) を、通常の GitHub.com の画面で確認します。

> [!NOTE]
> PR に、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。Copilot は、外部 MCP サーバーへの呼び出しなど、既定で外部リソースへのアクセスが制限されているためです。必要であれば、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルのプル リクエストを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、プル リクエストには **[WIP]** が表示されます。作業が完了するまで待ちます。数分かかることがあります。その間に、これまでに学んだことを振り返りましょう。

4. 準備ができたら **Files changed** タブを選択し、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc ドキュメント コメントなどのコードを確認します。具体的な変更は実行ごとに異なります。演習 2 で確認したカスタム指示ファイルによる TSDoc コメント、TypeScript の規約、コメント ヘッダーを確認します。
6. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを示す表示を探します。
8. 承認待ちのワークフローがある場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows を選択する画面](../../../_images/shared-approve-workflows.png)

9. プル リクエストのチェック セクションにワークフローが追加されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

プル リクエストで Copilot と作業するのは一方通行ではありません。チーム メンバーに依頼するのと同じように、プル リクエストやコードへのインライン コメントで Copilot に言及できます。Copilot はコメントを確認し、対応する新しいセッションを開始します。結果は確率的に変わるため、決まった依頼文はありません。次のような変更を依頼できます。

- 各コード ファイルの先頭に、ファイルの内容を説明するコメント ヘッダーを追加します。
- TypeScript と Astro ファイルに TSDoc ドキュメント コメントを追加します。
- Astro アプリの構造を説明する README を作成します。

1. 生成されたドキュメントの変更を依頼するコメントを追加し、ユーザーと同じように **@copilot** を指定します。上記の例を使うか、コード内のドキュメントについて別の変更を依頼します。
2. **View Session** を選択して Copilot の作業を確認します。更新用の新しいセッションが始まります。
3. **Back to pull request** を選択すると PR に戻れます。

   ![Back to pull request を選択する画面](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して変更をレビューします。

満足するまで反復できます。準備ができたら、PR をドラフトからレビュー可能な状態に変更して `main` ブランチにマージします。

![PR をレビュー可能な状態に変更する画面](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローが承認待ちになっていることを示す表示を確認します。
7. 承認待ちのワークフローがある場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows を選択する画面](../../../_images/shared-approve-workflows.png)

8. プル リクエストのチェック セクションでワークフローが実行されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。
9. **省略可能:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動テストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot は関連ゲーム機能を実装しました。前と同じように、cloud agent にコメントを追加して更新を依頼し、反復できます。たとえば表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc ドキュメント コメントを追加したりできます (この作業はカスタム指示の更新前に割り当てたため、指示が反映されていません)。**Conversation** タブにコメントを追加すると、Copilot は新しいセッションで対応します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタム エージェントが実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で mission control から依頼したライト モードの両方が含まれるはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot が作業中の場合、プル リクエストに **[WIP]** が表示されます。作業が完了するまで待ちます。数分かかることがあります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 次の点に注意して実装を確認します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を維持するローカル ストレージの使用
   - ハイ コントラスト モードとライト モードの CSS またはスタイルの変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 更新内容に問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを示す表示を確認します。
8. 承認待ちのワークフローがある場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows を選択する画面](../../../_images/shared-approve-workflows.png)

9. プル リクエストのチェック セクションでワークフローが実行されます。問題がなければ、単一の Astro アプリのプロジェクト チェックが成功します。完了まで数分かかることがあります。
10. **省略可能:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。ターミナルを開き、Copilot が作成したブランチ名に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ブラウザーでハイ コントラストとライト モードの切り替えをテストします。ページを再読み込みしても設定が維持されることを確認します。

アクセシビリティ用カスタム エージェントが、ベスト プラクティスに沿って Copilot の作業を案内したことが分かります。アクセシビリティ上の問題や改善点を見つけた場合は、前の PR と同様にコメントで **@copilot** に更新を依頼します。

## 省略可能な演習 — 作業の委任を続ける

Cloud agent は、実際のバックログ項目を渡して別の作業に取り組めると便利です。リポジトリで Issue をいくつか作成し、Copilot に割り当ててみてください。次のような例があります。

- ゲーム詳細ページに支援者向けの関心表明フォームを作成します。
- ゲーム一覧ページにページネーションを実装します。
- データ アクセス ヘルパーに入力検証とエラー処理を追加します。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンで、次の操作を行いました。

- **このリポジトリに用意されたカスタム指示ファイルを確認し**、cloud agent の出力への影響を確認しました。
- **Issue を Copilot cloud agent に割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **カスタム エージェントを作成して使い**、ハイ コントラストとライト モードを追加しました。
- **Copilot agents ページを mission control として使い**、進行中のアクセシビリティ セッションを監視して案内しました。
- **cloud agent のプル リクエストをレビューして反復し**、変更を依頼してワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ここで終了することも、ほかのハーネスで別の環境から学んだ内容を試すこともできます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェント モードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、エージェント スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、cloud agent に戻る任意の `/delegate` を使い、ターミナルからレビュー済みの変更を2つ公開します。

自分のリポジトリでは、次の案を試せます。

- リファクタリングやテスト範囲の Issue を cloud agent に割り当てます。
- 別の分野向けのカスタム エージェントを作成します。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
