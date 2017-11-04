
handle_messageの第一引数に注目します。

```elixir
defmodule MyApp.Handler do

  use Riverside, otp_app: :my_app

  @impl true
  def handle_message(incoming_message, session, state) do

    content = incomming_message["content"] <> ", world!"
     
    outgoing_message = %{"content" => content}

    deliver_me(outgoing_message)

    {:ok, session, state}
  end

end
```

```javascript
{"content": "hello"}
```

というJSONをTEXTフレームとして送信すると

```javascript
{"content": "hello, world!"}
```

が返ってくるサーバーです。

つまりhandle_message内にはJSONから変換されたMapが渡され、
deliverしたMapがJSONに変換されてから配送されていることがわかります。