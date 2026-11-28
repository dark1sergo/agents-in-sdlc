---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

この数回の演習では、ユーザー体験の改善と機能追加を目的とする3つのタスクを Copilot cloud agent に依頼しました。Cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェント ページ][agents-page]もその1つです。この mission control では、オープンなプル リクエスト (PR) があるすべてのエージェント タスクを確認できます。作業内容を調べ、進行中のセッションに追加の指示を送ることもできます。

このレッスンでは、次の操作を行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに機能追加を依頼します。

## シナリオ

ハイ コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加することにしました。サイトのスタイルと切り替え機能を更新する作業が進んでいるため、同じ変更に含めるのが適切です。ハイ コントラストに加え、ライト モードも追加するようエージェントに指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインの両方でタスク一覧を確認します。割り当てたタスクとして、コードベースのドキュメント更新、ゲームを変更する API の生成、Web サイトへのハイ コントラスト モード追加などが表示されます。
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するための各手順などが含まれます。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実行方法によって異なります。

4. 右側に表示されるプル リクエスト (PR) ペインも確認します。PR と変更されたファイルを確認できます。

## Cloud agent に追加の指示を送る

ハイ コントラスト モードの作業中に、ライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードの追加に関連するセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission control に表示されるアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セッションがセットアップを終えて作業を始めるまで数分待ちます。開始すると、それを示すメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェントのセッションに追加の指示を送るダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に含めたことを確認します。

## Copilot に作業を続けさせる

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中のステップが終わると、新しい依頼を作業に取り込みます。

前と同じように完了には数分かかります。これまでに学んだことを振り返りながら待ちます。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して案内する中心となる、Copilot agents ページを確認しました。アクティブなタスクと完了済みタスクを追跡し、作業内容をレビューして、進行中のタスクを案内できます。

このレッスンでは、次の操作を行いました。

- mission control とエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに新しい機能を追加するよう依頼しました。

Copilot がアクセシビリティ機能を完成させたら、次は[作成されたプル リクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
