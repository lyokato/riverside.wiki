これまでに作成した`MyApp.Handler`では認証を行っていませんでした。
誰でも匿名ユーザーとしてWebSocketの接続を確立し、サービスを利用できる状態になっていました。

今回は認証機能を入れていきます。
やるべきことは２つです。

- configでの`:authentication`の設定
- ハンドラでの`authenticate/4`の実装

最初に、以下のようなconfigを用意したのを覚えているでしょうか？

```elixir
config :my_app, MyApp.Handler
  connection_timeout: 60_000
```

ここに、以下のように認証用の設定を足してみましょう。

```elixir
config :my_app, MyApp.Handler
  authentication: {:basic, "example.org"},
  connection_timeout: 60_000
```

上記は、"example.org"を`realm`としてBasic認証を行うための設定です。
realmの値はご自分のサービスに合わせて適切に変更してください。

ではハンドラを見ていきましょう。

```elixir
defmodule MyApp.Handler do

  def authenticate({:basic, username, password}, queries, headers, peer) do
    # ここに認証のための実装を入れていく
  end

  def handle_message(msg, session, state) do
    deliver_me(msg)
    {:ok, session, state}
  end

end
```

authenticate/4の最初の引数はクレデンシャル情報が入ります。

configでbasic認証を指定している場合は、`{:basic, username, password}`というタプルが渡されます。

Riversideが事前にAuthorizationヘッダを解析して、usernameとpasswordを取得して、このようなタプルとして渡してくれます。

Basic認証用のAuthorizationヘッダがリクエストに適切に設定されていなければ、そのHTTP Requestにはエラーが返されます。

最後の引数のpeerは、Riverside.PeerAddress.tの構造体で、以下のような情報が取得できます。
これらも事前にリクエストのHTTPヘッダから取得したものです。

- peer.addr
- peer.port
- peer.x_forwarded_for

第二引数には、クエリ文字列のパラメータがMap型で渡されます。

第三引数には、ヘッダ情報がMap型で渡されます。
