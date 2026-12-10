---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan で進め方を決め、Autopilot で Issue に基づくフィルター機能を実装し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

まず、プロジェクトに小さな機能を追加しました。より大きな変更には、さらにしっかりとしたプロセスが必要です。GitHub Copilot CLI は、組織の既存のフローに沿って、適切な方法で適切なものを作るために役立ちます。このレッスンから数回にわたり、一般的なエージェント主導の開発プロセスを実践します。Issue に基づいて機能を作成し、コードの妥当性と機能の動作を確認して、プロジェクトへのマージを目指します。

> [!NOTE]
> 機能開発を続ける間、同じ会話とブランチを使います。実際には、扱うファイルの種類ごとにブランチや PR を分けることもありますが、ここでは主な概念に集中できるよう簡略化しています。

このレッスンでは、次の操作を行います。

- GitHub Issue から Copilot との新しい会話を始めます。
- Plan モードで要件を決めます。
- Autopilot モードで機能を実装します。
- コードをレビューします。
- ポート転送したブラウザーで機能を手動で検証します。

機能開発を続ける中で、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証を追加して QA エージェントを作成し、最後に機能の PR を開きます。

## シナリオ

Tailspin Toys のカタログは拡大しており、訪問者がカテゴリや発行元でゲームを絞り込めるようにする必要があります。バックログにある Issue では機能が説明されていますが、カテゴリを組み合わせる方法など、コーディング前に合意が必要な点もあります。Plan モードで決定し、Autopilot に範囲を限定した実装を依頼します。

## 背景

AI コーディングエージェントを開発フローに取り入れても、基本は変わりません。むしろ、より重要になります。多くの開発者は、次のような流れで作業しています。

1. 実装内容を説明する Issue から始めます。
2. 作成するものの計画を立てます。
3. コードを作成してレビューします。
4. テストを実行してコードを検証します。
5. 新しい機能を手動で検証します。
6. プルリクエスト (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> 具体的な内容はチームや組織によって異なりますが、ここで示した流れを調整したものが一般的です。

標準的な手順に沿うことで、AI が生成したコードが要件を満たし、手作業で作成したコードと同じレビューを受けるようにできます。

## 会話モード

**会話モード**は、エージェントにどの程度の自律性を与えるかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押すと、モードを切り替えられます。

- **Interactive**: エージェントが変更を提案し、続行する前に入力を待ちます。あなたとエージェントが一緒に作業します。
- **Plan**: エージェントは計画を作成し、プロジェクトファイルの編集は行いません。
- **Autopilot**: エージェントが自律的にコードを書き、テストを実行し、タスクが完了するまで改善します。

最初に Plan モードで計画を確認し、その後 Autopilot で実装します。

## Issue から始める

フィルター機能の作業を始める前に、Codespace に戻り、リポジトリとターミナルの準備ができていることを確認します。

1. Codespace に戻ります。停止している場合は、再起動してから続けます。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルター機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を2回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーを使って **Allow users to filter games by category and publisher** というタイトルの Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7` (または同様の番号) が表示されます。`#` を使うと、GitHub 上の Issue やプルリクエスト (PR) をコンテキストに追加できます。

## フィルター機能を計画する

計画を立てることで、機能の実装やタスクの実行を Copilot に任せる前に、アプローチを決められます。複雑な作業では、計画を立てる時間を取ると効果的です。Plan モードに切り替えて、Copilot に計画を作成してもらいましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプトの下に **Plan** と表示されていることを確認します。
2. 前の手順で追加した Issue の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調べて、適切なアプローチを考え、計画を作成します。

3. フィルター機能の動作について質問された場合は、希望に応じて回答します。ここでは、どの選択肢を選んでもかまいません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 計画を上から下まで確認します。
6. 決めた内容と異なる部分があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画の作成と確認が済みました。Autopilot モードで Copilot に実装してもらいましょう。

Autopilot を使うと、問題が完了したと Copilot が判断するまで、繰り返し作業を進めます。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みのバージョンに表示される同様の項目を選択します。
2. プロンプトの下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に沿って作業し、コードを作成してテストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに始まる場合があります。最初に計画をよく確認してください。依存関係が不足している、またはポートが競合していると Copilot が報告した場合は、チェック完了と判断する前にセットアップの問題を解決してください。

## 実装をレビューして検証する

コードが生成されたら、ほかのコードと同様にマージ前にレビューします。コードを確認し、サイトを実行して問題がないか検証しましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示に **Plan** や **Autopilot** がないことを確認します。
2. `/diff` を入力し、フィルター機能の実装とテストを確認します。
3. Issue と、計画で決めた内容を照らし合わせます。
4. コードのレビューが終わったら、<kbd>Esc</kbd> を押して差分画面を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に解決を依頼します。

## 新しい機能を試す

コードに問題がないことを確認できました。今度は実際に動かしてみましょう。前と同じようにアプリを起動し、Codespaces のポート転送を使ってサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が利用可能になったら、**Open in Browser** を選択します。
3. 計画で決めたカテゴリ、発行元、組み合わせのフィルターを試します。
4. リセットと結果がない場合の動作が、Issue と決定した内容に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーを停止するよう依頼します。

## まとめと次のステップ

複数の会話モードを使って、機能を作成してレビューしました。このレッスンでは、次の操作を行いました。

- GitHub Issue から Copilot との新しい会話を開始しました。
- Plan モードで要件を決めました。
- Autopilot モードで機能を実装しました。
- コードをレビューしました。
- ポート転送したブラウザーで機能を手動で検証しました。

次は、[カスタム指示][next-lesson]を使って、コーディング慣習に沿ってコードを生成する方法を確認します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
