---
title: "PRごとの検証環境で、BEの変更を画面で確認するには"
tags:
  - GitHub
  - GitHubActions
  - CICD
published: false
private: false
coediting: false
tweet: false
---

<!--
タイトル案（差し替え可）
 A. PRごとの検証環境で、BEの変更を画面で確認するには  ← 採用中
 B. ラベルやコメントで動くPR検証環境の起動条件を整理【GitHub Actions】
 C. BEの変更をマージ前に画面で見たい：PRごとの検証環境の確認点
-->

# はじめに

バックエンド（BE）の実装をブランチを切って進めるなかで、コンソールで試すだけでなく、**実際の画面に反映して、フロントエンド（FE）とセットで動作を確認したい**と思いました。そこで知ったのが、プルリクエスト（PR）の内容を動かして確認する「PRごとの検証環境」です。

わからなかったことは次の3つです。

- PRごとの検証環境があると、何ができるの？
- GitHub上で、何をきっかけに動くの？
- 画面に自分の変更が反映されたことは、どう確認するの？

<!-- TODO(実体験): 公開前に、下の note を実際に試した範囲に合わせて書き換える -->
:::note warn
この下書きの時点では、検証環境をまだ自分で動かしていません。GitHub Actions の仕様は公式ドキュメントで確認した内容です。検証環境の作りや起動方法はプロジェクトごとに違うので、実際の手順は利用するリポジトリのワークフローや手順書を確認してください。
:::

# 先に結論

PRごとの検証環境は、**マージ前のPRの変更を、ブラウザなどから触れる場所にデプロイする仕組み**です。GitHub Actions で作る場合は、PRのラベルやコメントを起動のきっかけにできます。ただし、いつ再デプロイされるかは、ワークフローの書き方で決まります。

```mermaid
flowchart LR
    A["ブランチで<br/>BEを実装"] --> B["PRを作成"]
    B --> C["ラベル付与や<br/>コメント"]
    C --> D["GitHub Actions が<br/>デプロイ"]
    D --> E["画面で<br/>FEとセットで確認"]
```

たとえるなら、お店に並べる前の服を着てみる**試着室**です。

| たとえ | この記事の用語 |
| --- | --- |
| 試す服 | PRの変更 |
| 試着室 | 検証環境 |
| 呼び出しボタン | ラベルやコメント |

試着室と違い、PRごとに部屋が分かれているとは限りません。1つの環境を複数のPRで使い回す作りもありえます。

# ① PRごとの検証環境があると、何ができるの？

コンソールでBEを試すと、確認できるのは主にBE単体の動きです。画面から操作できると、FEが送るリクエストと、BEが返す値の受け取られ方まで、まとめて確認できます。

ここで気をつけたいのは、「PR用の環境」といっても、**何がPRの内容に置き換わるのか**で確認の仕方が変わることです。自分は次の3つに分けて整理しました（正式な分類ではありません）。

| 作り | 使う前に確認すること |
| --- | --- |
| FEとBEの両方をPRごとに用意する | FEはどのブランチの内容か |
| BEだけをPRごとに用意する | 画面の接続先を、そのBEにどう切り替えるか |
| 共有の環境にPRの内容をデプロイする | ほかの人が使っていないか、上書きしてよいか |

どの作りでも、データベースや外部サービスが本番や他の環境と分かれているかは、操作する前に確認したい点です。

# ② GitHub上で、何をきっかけに動くの？

GitHub Actions では、ワークフロー（自動処理を定義したYAMLファイル）の `on:` に起動のきっかけを書きます。ラベルとコメントでは、使うイベントが違います。

## ラベルで起動する場合（`pull_request`）

`pull_request` は、種類（`types`）を指定しないと、PRの作成（`opened`）、ブランチへの更新（`synchronize`）、再オープン（`reopened`）で動きます。ラベル付与の `labeled` は含まれないため、指定が必要です（[Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)）。

つまり `types: [labeled]` だけだと、**ラベルを付けた後に push しても、このきっかけでは再実行されません**。push のたびに反映したいなら `synchronize` も指定します。

ほかに、次の条件もあります。

- PRにマージコンフリクトがあると、`pull_request` のワークフローは実行されない（[同ページ](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)）
- ワークフローが `GITHUB_TOKEN`（Actionsが使う認証トークン）でラベルを付けても、そのラベル付与をきっかけにした別のワークフローは動かない（[Triggering a workflow](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)）

## コメントで起動する場合（`issue_comment`）

名前に `issue` とありますが、PRへのコメントでもこのイベントを使います。Issueへのコメントでも動くので、`github.event.issue.pull_request` で絞り込みます（[issue_comment](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#issue_comment)）。

`pull_request` と大きく違うのは次の2点です。

- ワークフローファイルが**デフォルトブランチにある場合だけ**起動する
- `GITHUB_SHA` は、デフォルトブランチの最新コミットを指す

:::note warn
コメント起動では、`GITHUB_SHA` はPRのコミットではありません。PRの内容をデプロイするには、ワークフロー側で対象のコミットを指定する必要があると理解しています。また、PRのコードをシークレットが使える状態で実行することになりうるので、誰のコメントで起動を許すかの制限も必要です。
:::

## 起動の条件を手元で確かめる

デプロイはせず、起動のきっかけとコミットIDを表示するだけのワークフローです。業務のリポジトリではなく、**個人の検証用リポジトリ**で試します。コメント起動を試すため、このファイル（`.github/workflows/trigger-check.yml`）はデフォルトブランチに置きます。その後に別ブランチでPRを作り、`preview` ラベルを付けます。

```yaml
name: trigger-check

on:
  pull_request:
    types: [labeled, synchronize]
  issue_comment:
    types: [created]

permissions: {}

jobs:
  on-pr:
    if: >-
      github.event_name == 'pull_request' &&
      contains(github.event.pull_request.labels.*.name, 'preview')
    runs-on: ubuntu-latest
    steps:
      - env:
          ACTION: ${{ github.event.action }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          echo "action=$ACTION"
          echo "GITHUB_REF=$GITHUB_REF"
          echo "GITHUB_SHA=$GITHUB_SHA"
          echo "HEAD_SHA=$HEAD_SHA"

  on-comment:
    if: >-
      github.event_name == 'issue_comment' &&
      github.event.issue.pull_request &&
      github.event.comment.body == '/preview'
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "GITHUB_REF=$GITHUB_REF"
          echo "GITHUB_SHA=$GITHUB_SHA"
```

<!-- TODO(実験): 上のワークフローを実行し、ログの出力・実行日を貼る。出力が揃うまで published: false のまま。
     確認すること
       1. preview ラベルを付けると on-pr が動くか。GITHUB_SHA と HEAD_SHA は違う値か
       2. そのまま push すると action=synchronize で再び動くか
       3. PRに /preview とコメントすると on-comment が動くか。GITHUB_SHA はデフォルトブランチの最新コミットと一致するか
     試した後は、この節の書き出しを結果に合わせて直す -->

# ③ 画面に自分の変更が反映されたことは、どう確認するの？

画面を開く前後で、次の順に確認するのがよいと考えました。

1. **ワークフローが実際に実行されたか**：PRの **Checks** タブで確認できます（[About status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks)）。スキップされたジョブも「Success」と報告されるので、緑の表示だけで判断せず、デプロイのジョブとログを見ます
2. **どのコミットがデプロイされたか**：`pull_request` の `GITHUB_SHA` はマージコミットです。ブランチの最新コミットのIDは `github.event.pull_request.head.sha` で取れます。ログに出ているIDがどちらなのかを区別します
3. **画面がそのBEを呼んでいるか**：ブラウザの開発者ツールの Network タブで、リクエスト先のURLを見ます
4. **変更した動きが出ているか**：自分が変えたAPIを呼ぶ操作を行い、レスポンスと画面の表示を確認します

検証環境のURLがどこに表示されるかは、仕組みによって違います。ワークフローのログや定義、チームの手順書を確認します。

<!-- TODO(実体験): 実際に検証環境で確認できたら、行った手順・詰まった点を一般化して追記する。社内の名称・URL・ラベル名・ワークフロー定義・画面は載せない -->

# まだわかっていないこと

- 環境をいつ削除・停止するのか（PRを閉じたとき、時間経過、手動など）
- DBのスキーマ変更を含むPRを、検証環境でどう扱うのか

# まとめ

- PRごとの検証環境を使うと、マージ前のBEの変更を、画面からFEとセットで確認できる
- ラベル起動とコメント起動では、使うイベントも、`GITHUB_SHA` が指すコミットも違う
- 画面を見る前に、ジョブの実行、デプロイされたコミット、画面の接続先を確認する
