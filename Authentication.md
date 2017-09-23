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

```elixir

```

## Authentication

認証オプションは現在３つサポートされています。 上の例ではBasic認証を利用していました。

### Basic認証
```
use Riverside,
  authentication: {:basic, "example.org"},
  # other options

  def authenticate({:basic, username, password}, params) do

    case YourApp.Authenticator.authentiate(username, password) do
      {:ok, user_id}    -> {:ok, user_id, %{}}
      {:error, _reason} -> {:error, :invalid_request}
    end
  end
  def authenticate(_cred, _params) do
    {:error, :invalid_request}
  end
```

## メッセージハンドラ

## 配送


