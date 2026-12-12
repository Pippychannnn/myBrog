---
title: "在庫1個を二重に売らない：DBのロック3方式の違い"
tags:
  - Database
  - SQL
  - PostgreSQL
  - 排他制御
published: true
private: false
coediting: false
tweet: false
---

<!--
TODO(体験談): きっかけは本人の説明どおり。下の疑問リストは仮置きなので、当時実際にわからなかったことに差し替える。
TODO(体験談): 当時のDB・実際に採用した方式があれば「はじめに」か「まとめ」に追記する。
TODO(実測): 「試してみた」は実行結果待ち。
-->

# はじめに

以前、古着販売のECサイトを開発していました。古着は一点ものなので、在庫は常に1個です。同じ商品を2人が同時に買おうとしたときの処理を気にしながら実装していて、DBで競合を防ぐ方法を学んだのは、このときが初めてでした。

当時を思い出しながら、方式の違いを整理します。

<!-- TODO(体験談): 実際にわからなかったことに差し替える -->
- 悲観ロック、条件付きUPDATE、楽観ロックは何が違うのか
- ECサイトの在庫では、どれを使えばよいのか
- 決済が終わるまで、ロックしたままでよいのか

SQL は PostgreSQL の既定の分離レベル（Read Committed）を前提にしています。

# 先に結論

違いは「いつ、どうやって競合を防ぐか」です。

| 方式 | 競合を防ぐタイミング | 後から来た人 | 向いている場面 |
|---|---|---|---|
| 悲観ロック | 読むとき | 待たされる | 読んだ値で複雑な判定をする |
| 条件付きUPDATE | 更新するとき（在庫数が条件） | 先の人の確定を待ち、更新0件になる | 在庫を減らすだけ |
| 楽観ロック | 更新するとき（versionが条件） | 更新0件になり、読み直す | 競合がまれな編集 |

お店にたとえると、悲観ロックは「手に取ってから考える」、条件付きUPDATEは「残っていれば取る」、楽観ロックは「値札の版が見たときのままなら買う」です。ただし実際のDBでは、悲観ロック中でも普通の `SELECT` で中身を見られます。

例には次のテーブルを使います。

```sql
CREATE TABLE products (
  id      INT PRIMARY KEY,
  stock   INT NOT NULL,
  version INT NOT NULL DEFAULT 0
);
INSERT INTO products (id, stock) VALUES (1, 1);
```

# ① 悲観ロック：読むときにロックする

「競合は起きるもの」と考えて、先にロックします。

```sql
BEGIN;
SELECT stock FROM products WHERE id = 1 FOR UPDATE;
-- stock が 1 以上なら次へ。0 なら ROLLBACK
UPDATE products SET stock = stock - 1 WHERE id = 1;
COMMIT;
```

ロックした行は、トランザクションが終わるまで、他の人が更新したり `FOR UPDATE` で読んだりできません（[PostgreSQL: 明示的ロック](https://www.postgresql.org/docs/current/explicit-locking.html)）。

:::note warn
普通の `SELECT` は止まりません。在庫を確認してから更新する処理には、すべて `FOR UPDATE` を付ける必要があります。
:::

# ② 条件付きUPDATE：確認と更新を1文にする

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 1 AND stock >= 1;
-- 更新件数が 1 なら購入成功、0 なら売り切れ
```

2人が同時に実行すると、後の人は先の人の `COMMIT` を待ちます。そのあと更新後の行で `WHERE` が評価し直されるため、0件になります（[PostgreSQL: トランザクションの分離](https://www.postgresql.org/docs/current/transaction-iso.html)）。ロックがないわけではなく、`UPDATE` が行ロックを取っています。

:::note info
Repeatable Read 以上の PostgreSQL では、0件ではなくエラーになるので、再試行が必要です。
:::

# ③ 楽観ロック：読んだ後に変わっていないか確かめる

「競合はめったに起きない」と考えて、読むときはロックしません。

```sql
SELECT stock, version FROM products WHERE id = 1;  -- version = 0 だった

UPDATE products
SET stock = stock - 1, version = version + 1
WHERE id = 1 AND version = 0;
-- 0件なら誰かが先に変更したので、読み直す
```

②と形は似ていますが、②は「今、在庫があるか」、③は「読んだときから変わっていないか」を確かめます。そのため③は、在庫が残っていても、他の人が先に更新していれば失敗します。なお、行を更新するすべての処理が `version` を増やす必要があります。

# 決済が終わるまでロックしてよいのか

外部の決済APIは時間がかかることがあります。その間トランザクションを開いたままにすると、同じ行を更新したい処理が待たされ続けます。

そこで「仮押さえ中」という状態を保存して、すぐに確定します。②の応用です。

```sql
ALTER TABLE products
  ADD COLUMN reserved_order_id INT,
  ADD COLUMN reserved_until TIMESTAMPTZ;

-- 仮押さえ（1件なら決済へ）
UPDATE products
SET reserved_order_id = 100,
    reserved_until = NOW() + INTERVAL '10 minutes'
WHERE id = 1 AND stock >= 1
  AND (reserved_until IS NULL OR reserved_until < NOW());

-- 決済成功後に確定
UPDATE products
SET stock = stock - 1, reserved_order_id = NULL, reserved_until = NULL
WHERE id = 1 AND reserved_order_id = 100;
```

決済中に期限が切れて別の注文に取られると、確定が0件になります。このとき支払いを取り消せる設計が必要です。

# まとめ

- 悲観ロックは読むときに防ぎ、楽観ロックは更新するときに競合を検出する
- 在庫を減らすだけなら、条件付きUPDATEが短く書ける
- 外部決済を挟むなら、ロックを持ち続けずに仮押さえする
