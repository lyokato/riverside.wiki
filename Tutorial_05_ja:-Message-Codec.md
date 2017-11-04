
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

これは`codec`が機能しているためです。

```elixir
config :my_app, MyApp.Handler
  codec: Riverside.Codec.JSON
  connection_timeout: 60_000
```

実は、configでcodecモジュールを選択することが出来ます。
デフォルトでは、Riverside.Codec.JSONが選択されます。

`Riverside.Codec.JSON`を指定すると、`binary`フレームは無視します。`text`フレームが送られてくると
JSONとしてパース処理を行い、成功した場合のみ`handle_message`を呼びます。

他に用意されているのは、`Riverside.Codec.MessagePack`です。
こちらはtextフレームは無視し、binaryフレームが送られてくるとmessagepackとしてパースを行い、
成功した場合のみ、handle_messageに結果を渡します。

変換を行いたくない場合は、`Riverside.Codec.RawText`, `Riverside.Codec.RawBinary`の利用を検討してください。

自分でカスタムコーデックを作るのも簡単です。