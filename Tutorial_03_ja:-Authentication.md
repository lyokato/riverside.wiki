これまでに作成した`MyApp.Handler`では認証を行っていませんでした。
誰でも匿名ユーザーとしてWebSocketの接続を確立し、サービスを利用できる状態になっていました。

今回は認証機能を入れていきます。
やるべきことは２つです。

- configでの`:authentication`の設定
- ハンドラでの`authenticate/4`の実装

### Basic認証の実装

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

  use Riverside, otp_app: :my_app

  def authenticate({:basic, username, password}, queries, headers, peer) do
    # ここに認証のための実装を入れていく
  end

  def handle_message(msg, session, state) do
    deliver_me(msg)
    {:ok, session, state}
  end

end
```

#### authenticate/4の引数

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


#### ユーザー情報のチェック

では実際に、認証機能を実装してみましょう。

本来ならユーザー情報のデータベースをRDBMSなどに持つべきですが、
今回はサンプルですので簡易化してしまいます。
モジュール属性として簡単なMapをその場に定義してしまい、
"foo"と"bar"の二人のユーザーについての情報を記述します。

```elixir
defmodule MyApp.Handler do

  @user_table %{
    "foo" => %{user_id: 100, password: "foo_pass"},
    "bar" => %{user_id: 200, password: "bar_pass"}
  }

  def authenticate({:basic, username, password}, queries, headers, peer) do
    
    case Map.get(@user_table, username) do

      nil -> 
        # user not found
        {:error, :invalid_request}

      rec ->
        # found user, then, check password.
        if rec.password == password do
          {:ok, rec.user_id, %{}}
        else
          # password mismatch
          {:error, :invalid_request}
        end
    end

  end

  def handle_message(msg, session, state) do
    deliver_me(msg)
    {:ok, session, state}
  end

end
```

authenticateの要求する戻り値は以下のようになります。

```
{:ok, user_id, state} | {:error, :invalid_request | :invalid_token | :server_error }
```

エラーは、400を返したい場合, 401を返したい場合、500を返したい場合でatomを変えます。

前回説明したstateは、ここで定義しての３つめの戻り値として渡しています。

ここで成功を返したあと、Protocol Upgradeが実行され、その直後に`init/2`が呼ばれます。

### その他の認証方式

Riversideでは`:basic`の他に、`:bearer_token`、`:default`が用意されています。

OAuthのアクセストークンや、独自のJWTを用いて、
`Authorization`ヘッダで`Bearer`を使った認証をしたい場合は、以下のようにconfigureします。

```elixir
config :my_app, MyApp.Handler
  authentication: {:bearer_token, "example.org"},
  connection_timeout: 60_000
```

authenticate/4では、以下のような第一引数が渡されるようになります。

```elixir
  def authenticate({:bearer_token, token}, queries, headers, peer) do
    # tokenについて認証をする
  end
```

もし、Basic認証やBearerトークンのような認証を行いたくない場合は`:default`を使います。
configに何も指定しなければ`:default`になります。

その場合、以下のように、クエリパラメータやHTTPヘッダの情報を使って自由に認証を行って下さい。

```elixir
  def authenticate(:default, queries, headers, peer) do
    token = Map.get(queries, :token)

    case my_app_auth_func(token) do
    # ...
    end

  end
```

あなたがauthenticate実装を行わなかった場合、デフォルトのauthenticate/4実装が利用されますが、
それは実は以下のような実装になっています。

```elixir
def authenticate(_cred, _queries, _headers, _peer) do
  {:ok, Riverside.IO.Random.bigint(), %{}}
end
```

## クライアント実装の注意

Webブラウザ上でのJavaScript環境でWebSocketを利用する場合、HTTPヘッダを自由に挿入することは出来ません。
そのため、上記のBearerTokenの方式は使えないのですが、以下のようにすることでBasic認証の方は利用することが出来ます。

```javascript
new WebSocket("wss://my_username:my_password@example.org/")
```

このようなフォーマットのURLを渡すことで、自動的にAuthorizationヘッダにBasic認証のパラメータがセットされます。
