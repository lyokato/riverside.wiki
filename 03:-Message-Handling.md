
クライアントから、WebSocketのBINARYフレーム、TEXTフレームを受け取ったときに何が出来るかを説明していきます。

ハンドラモジュールのコールバックのうち、今回注目するのは**handle_message**関数です

```elixir
defmodule YourApp.Handler do

  use Riverside

  # ... 

  def handle_message(message, session, state) do
    # echo
    deliver_me(message)
    {:ok, session, state}
  end
end
```

## Codec

config設定の際に、以下のように**codec**モジュールを指定することが出来ます。

```elixir
config :my_app, MyApp.Handler, 
  codec: Riverside.Codec.JSON
```

codecを指定しなかった場合、デフォルトでRiverside.Codec.JSONが利用されます。(なので上の例は実は意味がありません)

Riverside.Codec.JSONは、TEXTフレームのみをサポートします。BINARYフレームがクライアントから送信された場合は無視します。

クライアントからのTEXTフレームを受け取ると、そのデータをJSONとみなしてデコードし, handle_messageへ渡します。

例えばクライアントから以下のようなJSONが送られた場合

- JavaScript Example

```javascript
ws.send(JSON.stringify({content: "Hello, World"}));
```

次のようにMapとして扱うことが出来ます。

```elixir
def handle_message(msg, session, state) do
   
  content = msg["content"]
  
  {:ok, session, state}
end
```

バイナリがお好みであれば、 Riverside.Codec.MessagePackも用意してあります。

```elixir
config :my_app, MyApp.Handler, 
  codec: Riverside.Codec.MessagePack
```

BINARYフレームとして送られてきたデータをMessagePackでデコードしたのちに、handle_frameに渡します。

### Customize Codec

コーデックは簡単に自作することが可能です。

例えばProtocol Bufferで独自に定義したフォーマットのためのCodecを作ってみましょう。

[後で]


## メッセージの配送

エコーサーバーは以下のように書くことが出来ます。

```elixir
def handle_message(msg, session, state) do
   
  deliver_me(msg)
  
  {:ok, session, state}
end
```

deliver_meを呼び出すと、送信者自身の接続に、指定されたメッセージが配送されます。