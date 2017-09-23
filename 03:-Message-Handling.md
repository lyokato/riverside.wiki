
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