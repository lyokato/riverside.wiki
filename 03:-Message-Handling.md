
クライアントから、WebSocketのBINARYフレーム、TEXTフレームを受け取ったときに何が出来るかを説明していきます。

ハンドラモジュールのコールバックのうち、今回注目するのは**handle_message**関数です

```elixir
defmodule YourApp.Handler do

  use Riverside

  # ... 

  def handle_message(message, session, state) do
    # 
    {:ok, session, state}
  end
end
```

## Codec

Riversideをuseするときのオプションで、以下のように**codec**モジュールを指定することが出来ます。

デフォルトでは, Riverside.Codec.JSONが利用されます。(なので以下の例は実は意味がありません)

```elixir
use Riverside, 
  codec: Riverside.Codec.JSON
```

Riverside.Codec.JSONは、TEXTフレームのみをサポートします。BINARYフレームがクライアントから送信された場合は無視します。

クライアントからのTEXTフレームを受け取ると、そのデータをJSONと見なし、Mapへデコードし, handle_messageへ渡します。

```elixir
def handle_message(msg, session, state) do
   
  content = msg["content"]
  
  {:ok, session, state}
end
```