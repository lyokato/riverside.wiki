### Transmission Limitter

```elixir
config :my_app, MyApp.Handler,
  transmission_limit: [duration: 2_000, capacity: 50]
  connection_timeout: 120_000,
```

このようにすると、2秒の間に、50個以上のTEXTフレーム or BINARYフレームを送信した
コネクションは強制的に切断されるようになっています。

(上記のdurationとcapacityの値はデフォルト値なので、このままで良ければわざわざ設定を記述する必要はありません)

この制限によって切断される場合、`:too_meny_messages`をreasonとして、terminateが呼ばれますので、
「大量送信してくるユーザーに対してアカウントロックをかけたい」など、何かしら対策を取りたい場合にはここを利用できます。

```elixir
def terminate(:too_many_messages, session, state) do
  report_attack(session.user_id)
  :ok
end
```

---

### Custom Router

一般的なPlug.Routerの実装を準備します。

```elixir
defmodule MyApp.Router do

  use Plug.Router

  plug :match
  plug :dispatch

  get "/hello" do
    conn
    |> put_resp_content_type("text/plain")
    |> send_resp(200, "World")
  end

  match _ do
    send_resp(conn, 404, "not found")
  end
end
```

Applicationモジュールで、Riverside用のspecを作る際に、
Routerを指定することが出来ます。

```elixir
  children = Riverside.Spec.children(MyApp.Handler,
                                      port: 3000,
                                      path: "/ws",
                                      router: MyApp.Router)
  Supervisor.start_link(children, opts)
```

以下はWebSocketのエンドポイントとして振る舞い
```
ws://example.org:3000/ws
```

以下はRouter定義が利用されます。
```
http://example.org:3000/hello
```

デフォルトでは`Riverside.Router`が使われます。
このRouterでは、常に200 OKだけを返す`/health`だけが定義されていて、
ロードバランサーからのヘルスチェック用のエンドポイントとして利用することが出来ます。

```
http://example.org:3000/health
```

---

### TCP REUSE PORT Option