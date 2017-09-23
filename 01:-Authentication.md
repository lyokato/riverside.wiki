## Getting Started

WebSocketによるサービスを提供するためのハンドラを定義していきます。

まずは、新しいモジュールを定義し、冒頭でoptionを渡しながらRiversideをuseします。

```elixir
defmodule YourApp.Handler do

  use Riverside, 
    authentication: {:basic, "example.org"},
    # other options...

end
```

## Authentication

認証オプションは現在３つサポートされています。 

- Authorizationヘッダを利用したBasic認証
- Authorizationヘッダを利用したBearer認証
- query stringのパラメータを使った認証

上の例ではBasic認証を利用していました。

---

### Basic認証

```elixir
use Riverside,
  authentication: {:basic, "example.org"},
  # other options

  def authenticate({:basic, username, password}, params) do

    case YourApp.Authenticator.authentiate(username, password) do
      {:ok, user_id}    -> {:ok, user_id, %{}}
      {:error, _reason} -> {:error, :invalid_request}
    end
  end

```

Riversideをuseするときに指定したoptionが、

```elixir
{:basic, realm}
```

という形式であれば、

Riversideは、リクエストヘッダに以下のようなBasic認証の情報が含まれていることを期待します。

```
Authorization: Basic YWRtaW46YWFh
```

含まれていなければ、認証エラーとしてレスポンスを返します。

含まれていた場合は、Handlerモジュールの**authenticate**関数が呼び出されます。

```elixir
def authenticate({:basic, username, password}, params) do
 #...
end
```

**authentcate**メソッドの第一引数には、 Basic認証のためのusernameとpasswordが含まれます。二つ目の引数はquery_stringのパラメータを表すMapです。

あとはこの情報を使って、あなたのサービスのデータベースと照合するなどして認証を行うだけです。

#### WebBrowserでの注意

Webブラウザ上のJavaScript APIなど、直接Authorizationヘッダを編集することが出来ない環境があります。

その場合は、以下のような形で接続先URLを指定することで、自動的にこのusername, passの値を利用して、Basic認証用のAuthorizationヘッダがHTTPリクエストに埋め込まれます。

```
wss://username:pass@example.org/ws
```

#### authenticate response 

認証に成功したら

```elixir
{:ok, user_id, state}
```

以下のようなタプルを返してください。

現在Riversideでは、Numericなuser_idを扱うことを前提としています。

3番目の引数には、自由な値を入れてください。

このstate値は、その後、このハンドラのコールバックメソッドが呼び出されるとき、かならず引き渡されます。
このセッションの間、保持しておきたい値のホルダとして利用するとよいでしょう。

以下は、クエリパラメータとして、channel_idを利用し、その後もそのchannel_idを保持してまわるためのサンプルコードです。

リクエストの例

```
wss://john:phrase@example.org/ws?channel_id=test_channel
```

```elixir
def authenticate({:basic, username, password}, params) do

  if Map.has_key?(params, :channel_id) do

    channel_id = Map.fetch!(params, :channel_id)
    
    case YourApp.Authenticator.authenticate(channel_id, username, password) do
      {:ok, user_id} -> {:ok, user_id, %{channel_id: channel_id}}
　　　　　　　　　　　　　_              -> {:error, :invalid_request}
    end
 
  else

    Logger.info "this request doesn't include 'channel_id' in query string."
    {:error, :invalid_request}

  end
end
```

以下のように、その後channel_idを使いまわすことが出来ます。

```elixir
def handle_message(msg, session, %{channel_id=channel_id}=state) do
  # ...
end
```

#### Error Handling

認証に失敗したときには、

```elixir
{:error, :invalid_request}
```

を返してください。

クライアントへのレスポンスは、以下のヘッダが追加され

```
WWW-Authenticate: Basic realm="example.org"
```

status codeは401として返されます。

認証時のデータベース照合時の接続エラーなど、サーバー側の問題で認証が失敗した場合は、

```elixir
{:error, :server_error}
```

を返してください。

クライアントにはstatus code 500として、Internal Server Errorを返します。

---

## Bearer Token

Authorizationヘッダを以下のようにして、 OAuthのAccessTokenや独自のJWTを使いケースがあります。

```
Authorization: Bearer <TOKEN>
```

認証オプションを指定するときに、以下のようにします。

```elixir
use Riverside, 
  authentication: {:bearer_token, "example.org"}
```

authenticate関数には、以下のように第一引数のクレデンシャル情報として {:bearer_token, token} が渡されますので、このtoken値を検証して認証を行ってください。

```elixir
def authenticate({:beaer_token, token}, params) do
  # 渡されたトークンを検証
end
```

tokenが失効しているなどの場合は、

```
{:error, :invalid_token}
```

を, tokenの中身のパラメータの不備などは

```
{:error, :invalid_request}
```

を返してください。

Basic認証の頁で説明したように、 クライアントの環境によっては、Authorizationヘッダは利用できない場合もあります。

---

## Default

authenticationオプションを指定しない場合、Riversideはクレデンシャル情報を探しません。

以下のように:defaultが渡されます。

```elixir
def authenticate(:default, params) do
  # ..
end
```
ただし、常にクエリのパラメータは渡されますので、それを使って認証することは可能です。

```
wss://example.org/ws?token=<ACCESS_TOKEN>
```

```elixir
def authenticate(:default, params) do
  if Map.has_key?(params, :token) do
    token = Map.fetch!(params, :token)
    case YourApp.Authenticator.authenticate(token) do
      {:ok, user_id} -> {:ok, user_id, []}
       _             -> {:error, :invalid_request}
    end
  else
    Logger.info "'token' parameter not found in query string"
    {:error, :invalid_request}
  end
end
```

認証をしない、誰でも利用できるサーバーを提供したい場合は、ダミーのユーザーIDを当てておくとよいでしょう。

```elixir
def authenticate(:default, params) do
  dummy_id = Riverside.IO.Random.bigint()
  state = %{}
  {:ok, dymmy_id, state}
end
```


