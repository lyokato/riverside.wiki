## Getting Started

set **:authentication** option in your config, beforehand.

```elixir
config :riverside, MyApp.Handler,
  authentication: {:basic, "example.org"},
  # other options...
```

## Authentication

Currently, Riverside supports 3 kind of authentication.

- Basic Authorization
- Bearer Token Authorization
- Query String

---

### Basic Authentication

```elixir
config :riverside, MyApp.Handler,
  authentication: {:basic, "example.org"},
  # other options...
```

```elixir
def authenticate({:basic, username, password}, params, headers, peer) do

  case MyApp.Authenticator.authentiate(username, password) do
    {:ok, user_id}    -> {:ok, user_id, %{}}
    {:error, _reason} -> {:error, :invalid_request}
  end

end

```

If your **:authentication** option is like following,

```elixir
{:basic, realm}
```

Riverside expects that the HTTP request includes Authorization header for Basic authentication.

- header example

```
Authorization: Basic YWRtaW46YWFh
```

If it doesn't include it, returns error response with **WWW-Authenticate** header.

It it includes, it calls Handler's **authenticate/4** callback function.

```elixir
def authenticate({:basic, username, password}, params, headers, peer) do
 #...
end
```

**authenticate/4** callback function has 4 arguments.

First one depends on authentication type, this time our choice is :basic, so tuple like following is passed.

```elixir
{:basic, username, password}
```

Second argument is a Map value represents key-value pairs for query-string.

Third argument is a Map value represents key-value pairs for HTTP headers.

4th argument, **peer** represents PeerAddress type value.

This includes following fields,

- peer.address
- peer.port
- peer.x_forwarded_for

You may want to use this kind of data, when user failed authentication.


#### Pay Attention for Web Browser 

In some environments, for instance Web Browser's JavaScript WebSocket API,
We don't customize HTTP header, so we can't put credentials into **Authorization** header.

Try following style of URL for your client-side code.

```javascript
new WebSocket('wss://username:pass@example.org/ws');
```

Then Authorization header for **Basic authentication** will be automatically generated with this username and password

#### authenticate response 

If you want to handle the authentication as **success**,
Return tuple like following for **authentication** callback.

```elixir
{:ok, user_id, state}
```

以下のようなタプルを返してください。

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


