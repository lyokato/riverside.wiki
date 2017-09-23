## Getting Started

WebSocket接続のためのハンドラを定義していきます。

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

### Basic認証

以下のように認証情報を渡します。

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
{:bearer, realm}
```

という形式であれば、

**authentcate**メソッドの第一引数には、

```elixir
{:basic, username, password}
```

 が渡されます。 あとはこの情報を使って、あなたのサービスのデータベースなどを利用して認証を行うだけです。

成功したら

```elixir
{:ok, user_id, state}
```

以下のようなタプルを返してください。

現在Riversideでは、user_idは数値を扱うことを前提としています。

3番目の引数には、自由な値を入れてください。

このstate値は、その後、このハンドラのコールバックメソッドが呼び出されるとき、かならず引き渡されます。
このセッションの間、保持しておきたい値のホルダとして利用するとよいでしょう。

認証に失敗した場合は、

```elixir
{:error, :invalid_request}
```

を返してください。

クライアントへのレスポンスは、以下のヘッダが追加され

```elixir
WWW-Authenticate: Basic realm="example.org"
```

status codeは401として返されます。



## メッセージハンドラ

## 配送


