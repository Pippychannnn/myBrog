---
title: "フォワード/リバースプロキシの違いと、IP制限だけで守る時の注意点"
tags:
  - Network
  - Proxy
  - HTTP
  - Security
published: false
private: false
coediting: false
tweet: false
---

<!--
タイトル案（差し替え可）
 A. フォワード/リバースプロキシの違いと、IP制限だけで守る時の注意点  ← 採用中
 B. リバースプロキシとフォワードプロキシの違いを「誰の代理か」で整理する
 C. プロキシでアクセス許可を保証できる？トークンとの使い分けを整理
-->

<!-- TODO(実体験): 「はじめに」の2文目以降は、本人のつまずき（どの用語・どの説明でわからなくなったか）に差し替える -->

# はじめに

あるリクエストに「アクセスしてよい」と保証する方法として、**トークンを発行する**か、**「このネットワークから来たリクエストです」とフォワードプロキシで保証する**かで迷いました。そこで、フォワードプロキシとリバースプロキシの違いを整理しました。

わからなかったことは次の3つです。

- フォワードプロキシとリバースプロキシは、何が違うの？
- 「このネットワークから来た」ことを、プロキシで保証できるの？
- トークンとネットワーク制限は、どう使い分けるの？

筆者は、ネットワークの専門家ではありません。調べた内容と、手元で試したことをまとめます。

# 先に結論

どちらも通信を中継するサーバーで、違いは**誰の代理で、どちら側に置くか**です。

```mermaid
flowchart LR
  subgraph F["フォワードプロキシ（クライアント側）"]
    C1[クライアント] --> FP[プロキシ] --> S1[外部サーバー]
  end
  subgraph R["リバースプロキシ（サーバー側）"]
    C2[クライアント] --> RP[プロキシ] --> S2[内部サーバー]
  end
```

会社の電話にたとえると、次のようになります。

| 用語 | たとえ |
|---|---|
| フォワードプロキシ | 社員が外部へ電話するとき、会社の代表番号から発信してくれる仕組み |
| リバースプロキシ | 外部からの電話を代表番号で受け、担当者につなぐ受付 |
| 送信元IPによる許可 | 「代表番号からの電話なら取り次ぐ」というルール |

:::note info
たとえは理解の入口です。実際のプロキシは電話の転送ではなく、HTTPリクエストを受け取って別の接続で送り直します。
:::

# ① 何が違うの？：クライアントが相手を知っているか

用語の定義は [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) にあります。プロキシはクライアントが選んで使う中継役、ゲートウェイ（リバースプロキシ）は、クライアントからは本物のサーバーに見える中継役です。MDNの[プロキシの解説](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Proxy_servers_and_tunneling)でも、同じ2種類に分けています。

| | フォワードプロキシ | リバースプロキシ |
|---|---|---|
| 置く場所 | クライアント側 | サーバー側 |
| 設定するのは | クライアント（プロキシを指定する） | サーバーの運用側 |
| 行き先を決めるのは | クライアント | プロキシ側の設定 |
| 相手のサーバーから見えるのは | プロキシのIP | プロキシ越しのクライアント（元のIPは別途ヘッダーで伝える） |
| 主な用途 | 社内から外への通信の制御、送信元IPの固定 | 負荷分散、TLS終端、認証の集約 |

「行き先を決めるのは誰か」がいちばん見分けやすい違いです。次の実験で、実際のリクエストの形で確かめました。

# ② 「このネットワークから」はプロキシで保証できる？

フォワードプロキシの使い方の1つに、**外へ出るときの送信元IPを固定する**ものがあります。サーバー側が「そのプロキシのIPからの接続だけ許可」とすれば、ネットワーク単位の許可になります。送信元IPの固定は、NATなど別の手段でも実現できます。

ただし、保証できるのは**「そのネットワーク（プロキシ）を通ってきた」ことまで**です。そのネットワークの中の誰が、何の権限で送ったのかは、IPからはわかりません。

もう1つ、リバースプロキシ越しの場合は注意点があります。元のクライアントIPは `X-Forwarded-For` ヘッダーで伝えますが、MDNは[セキュリティ上の注意](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Forwarded-For)として、次の2点を挙げています。

- サーバーにインターネットから直接つながる場合、ヘッダーのどの部分も信頼できない
- IPによるアクセス制御には、信頼できるプロキシが追加したIPだけを使う

## 実験：リクエストの形と、X-Forwarded-For の信頼できる位置

Python の標準ライブラリだけで、確認用サーバーと簡易プロキシを作りました。

<!-- TODO(実行結果): 下のコマンドを実行し、出力を貼る。環境（OS・Pythonのバージョン）と実施日も書く。出力を作らない -->

`server.py`（リクエストを表示し、`X-Forwarded-For` の左端と右端のどちらで判定した場合に許可になるかを出します）：

```python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

ALLOWED = {"10.0.0.5"}  # 「許可されたネットワーク」の代わり

class H(BaseHTTPRequestHandler):
    def do_GET(self):
        peer = self.client_address[0]
        xff = [x.strip() for x in self.headers.get("X-Forwarded-For", "").split(",") if x.strip()]
        body = (
            f"request line      : GET {self.path}\n"
            f"接続してきた相手   : {peer}\n"
            f"X-Forwarded-For   : {xff}\n"
            f"左端で判定した結果 : {'許可' if xff and xff[0] in ALLOWED else '拒否'}\n"
            f"右端で判定した結果 : {'許可' if xff and xff[-1] in ALLOWED else '拒否'}\n"
        )
        self.send_response(200); self.end_headers(); self.wfile.write(body.encode())

ThreadingHTTPServer(("127.0.0.1", 9000), H).serve_forever()
```

`proxy.py`（`reverse` なら固定の行き先へ中継し、`X-Forwarded-For` に接続元を追記します。`forward` ならURLで指定された先へ中継します）：

```python
import sys, http.client
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlsplit

MODE = sys.argv[1]

class P(BaseHTTPRequestHandler):
    def do_GET(self):
        print(f"[{MODE}] 受け取った request line: GET {self.path}", flush=True)
        headers = {}
        if MODE == "reverse":
            host, port, path = "127.0.0.1", 9000, self.path
            xff = self.headers.get("X-Forwarded-For")
            me = self.client_address[0]
            headers["X-Forwarded-For"] = f"{xff}, {me}" if xff else me
        else:
            u = urlsplit(self.path)
            host, port, path = u.hostname, u.port or 80, u.path or "/"
        c = http.client.HTTPConnection(host, port)
        c.request("GET", path, headers=headers)
        r = c.getresponse(); data = r.read()
        self.send_response(r.status); self.end_headers(); self.wfile.write(data)

port = 8080 if MODE == "reverse" else 8888
ThreadingHTTPServer(("127.0.0.1", port), P).serve_forever()
```

3つのターミナルで `python3 server.py`、`python3 proxy.py reverse`、`python3 proxy.py forward` を起動し、次を実行します。

```bash
# 1. フォワード経由／直接：サーバーが受け取る request line を比べる
curl -sv -x http://localhost:8888 http://localhost:9000/hello 2>&1 | grep '^> GET'
curl -sv http://localhost:9000/hello 2>&1 | grep '^> GET'

# 2. リバース経由で、許可されたIPを名乗る
curl -s -H 'X-Forwarded-For: 10.0.0.5' localhost:8080/hello

# 3. プロキシを通さず、サーバーへ直接つないで同じことをする
curl -s -H 'X-Forwarded-For: 10.0.0.5' localhost:9000/hello
```

確認したいのは、次の3点です。

- 1：フォワード経由では request line に完全なURLが入るか（直接なら `/hello` だけか）
- 2：左端で判定すると許可、右端で判定すると拒否になるか
- 3：直接つないだ場合は、右端でも許可になってしまうか

<!-- TODO(実行結果): 上の3点について、実際の出力を貼って結果を書く -->

# ③ トークンとネットワーク制限は、どう使い分ける？

<!-- TODO(実体験): 実際に迷っていた構成（リクエスト元・送り先・相手が社内か社外か）を、本人の言葉で書く。ここは筆者の状況を創作しない -->

②の整理から、守る対象が違うと理解しています。

| | トークン | ネットワーク（送信元IP） |
|---|---|---|
| 保証すること | 誰が、どんな権限で送ったか | どこを通ってきたか |
| 確認する場所 | アプリケーション層（ヘッダーなどの中身） | 接続元のIP |
| 弱点 | 漏れると、どこからでも使われる | 許可されたネットワーク内のすべてが通る。IPのヘッダーは偽装されうる |

どちらか1つに決めるより、**ネットワークで経路を絞り、そのうえでトークンで相手を確認する**組み合わせもよく使われる、と理解しています。リバースプロキシは、トークンの検証を1か所に集める場所としても使えます。

# まだわかっていないこと

- クラウド（AWS / GCP）で送信元IPを固定する、具体的な構成と料金
- トークンの検証をリバースプロキシで行う場合の、具体的な設定方法
- HTTPS通信をフォワードプロキシ越しにする場合の扱い（今回の実験はHTTPのみ）

# まとめ

- フォワードは**クライアント側**で外への通信を代行し、リバースは**サーバー側**で受け口になる。
- ネットワーク制限で保証できるのは「通ってきた経路」まで。「誰が」まではわからない。
- `X-Forwarded-For` は、自分の管理するプロキシが追加した部分だけ信頼する。
