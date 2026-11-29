---
title: "Pub/SubとAPIは何が違う？同期呼び出しと比べて理解する"
tags:
  - GCP
  - PubSub
  - API
published: false
private: false
coediting: false
tweet: false
---

# はじめに

インターンで、**Pub/Sub → Dataflow → BigQuery** という経路でデータを流す仕組みを扱うことになりました。この記事では、このうち Pub/Sub に絞ります。

<!-- TODO(実体験): どの場面で何がわからなかったかを1〜2文で。社内の固有名詞・値は出さない -->
<!-- TODO(確認): 次の段落が自分の実際の疑問と合っているか確認し、違えば直す -->
REST API は触ったことがあったので、最初の疑問は「データを送るだけなら、API で BigQuery に直接入れるのではダメなの？」でした。この記事で調べるのは次の2つです。

- Pub/Sub は、API で直接送るのと何が違う？
- 受け取る側が ack（受け取り完了の返事）をしないと、どうなる？

専門家ではなく、調べた立場で書いています。誤りがあればコメントで教えてください。

# 先に結論

API の直接呼び出しは、受け取る側にデータを渡して返事を待ちます。Pub/Sub は間でメッセージを預かるので、受け取る側が一時的に止まっていても、保持期間内なら後から処理できます。

```mermaid
flowchart LR
    SRC["送る側"] -->|"発行"| T["Pub/Sub<br/>トピック"]
    T --> S["サブスクリプション"]
    S -->|"取得 / 配信"| R["受け取る側"]
```

たとえるなら、Pub/Sub は郵便の**私書箱**です。API は電話で直接伝える形、Pub/Sub は手紙を私書箱に届けておき、受取人が処理する形です。

| たとえ | 用語 |
| --- | --- |
| 投函口 | トピック（メッセージの送り先） |
| 私書箱 | サブスクリプション（メッセージを受け取る口） |
| 受取のサイン | ack |

:::note info
実際の Pub/Sub には、受け取る側が取りに行く pull のほかに、Pub/Sub 側から届ける push などの方式もあります。
:::

# ① API で直接送るのと何が違う？

違いは主に3つです。

| 比べる点 | API の直接呼び出し（同期） | Pub/Sub |
| --- | --- | --- |
| 相手が止まっていたら | 呼び出しが失敗し、送る側で再試行などが必要 | 発行できていれば、メッセージが残る |
| 相手の処理結果 | レスポンスで受け取れる | 自動では返ってこない |
| 送る側が知るもの | 受け取る側の URL や仕様 | トピック（とメッセージの形式の取り決め） |

Pub/Sub の発行で返ってくるのは「預かった」という確認で、受取側の処理結果は自動では返ってきません。そのため、その場で結果が必要な処理には、API の直接呼び出しのほうが向いています。結果が後でよければ、結果を別のトピックで返すなどの作り方もできます。

意外だったのは、Pub/Sub への発行も API 呼び出し（`topics.publish`）だということです。違うのは、呼び出す相手が受け取る側か、預かる側かです。

受け取る側は、後から増やせます。1つのトピックにサブスクリプションを2つ作ると、それぞれにメッセージが届きます。たとえば、分析用と通知用に分けられます。反対に、1つのサブスクリプションを複数の受信者で pull すると、各受信者はメッセージの一部を受け取ります（[サブスクリプションの種類](https://docs.cloud.google.com/pubsub/docs/subscriber)）。

ただし、後から作ったサブスクリプションには、作成前に発行されたメッセージは届きません（[Subscription overview](https://docs.cloud.google.com/pubsub/docs/subscription-overview)）。

ack していないメッセージの保持期間は、既定で7日、設定できる範囲は10分〜31日です。24時間を超えて保持すると追加料金がかかります。また、サブスクリプション自体も、既定では31日間利用がないと期限切れになります（[Subscription properties](https://docs.cloud.google.com/pubsub/docs/subscription-properties)）。

受け取る側が一時的に止まっていても再開後に処理できるので、後で分析に使うデータを流す方法として相性が良いです。

# ② ack しないと、どうなる？

受信者は、メッセージを処理してから ack を返します。ack deadline（返事の期限。既定は10秒、最大600秒）を過ぎると、Pub/Sub は再配信を試みます。

これを `gcloud` で確かめます。課金が発生する可能性があるので、少量で試して最後に削除します。

```bash
gcloud pubsub topics create demo-topic
gcloud pubsub subscriptions create demo-sub --topic=demo-topic --ack-deadline=10
gcloud pubsub topics publish demo-topic --message="hello"

# 1回目：ack せずに取得する
gcloud pubsub subscriptions pull demo-sub

# 10秒以上待つ。2回目：同じメッセージが出るかを見る
gcloud pubsub subscriptions pull demo-sub

# 3回目：取得して ack する
gcloud pubsub subscriptions pull demo-sub --auto-ack

# 10秒以上待つ。4回目：もう出ないかを見る
gcloud pubsub subscriptions pull demo-sub

# 後片付け
gcloud pubsub subscriptions delete demo-sub
gcloud pubsub topics delete demo-topic
```

<!-- TODO(実験): 本人が実行して、次を追記する。
     - 1〜4回目の実際の出力（プロジェクトIDなどは伏せる）
     - 実行日と gcloud のバージョン
     - 結果からわかったこと（予想と違った点があれば、そのまま書く） -->

配信は、既定では「少なくとも1回（at-least-once）」で、順序は保証されません。同じメッセージが複数回届くことがあるため、受け取る側は、2回処理しても結果が壊れない作り（冪等）にする必要があります（[Subscription overview](https://docs.cloud.google.com/pubsub/docs/subscription-overview)）。処理の前に ack すると、処理に失敗したときに再配信を期待できないので、ack は処理の後にします。

# まだわかっていないこと

- 処理に失敗し続けるメッセージの行き先（デッドレター）をどう設計するか
- この構成の料金がどれくらいになるのか

# まとめ

- 受け取る側が止まっていても後から処理できるように、Pub/Sub が間でメッセージを預かる
- ack が期限内に届かなければ再配信されうるので、重複する前提で作る
- その場で相手の処理結果が必要なら、API の直接呼び出しが向いている
