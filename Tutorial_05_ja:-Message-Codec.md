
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

このような実装をしたうえでサーバーを起動します。


次に、以下のようなメッセージを投げるWebSocket Clientを用意します。

```javascript
{"content": "hello"}
```

というJSONをTEXTフレームとして送信すると

```javascript
{"content": "hello, world!"}
```

が返ってくるサーバーアプリケーションとなります。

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

ソースを見てみるのが一番はやいでしょう。

コーデックは以下の`Riverside.Codec`というbehaviourを実装する必要があります。

```elixir
defmodule Riverside.Codec do

  @type frame_type :: :text | :binary

  @callback frame_type :: frame_type

  @callback decode(binary) :: {:ok, any}
    | {:error, :invalid_message}

  @callback encode(any) :: {:ok, binary}
    | {:error, :invalid_message}

end
```

実のところ、Riverside.Codec.JSONの中身はこれだけです。

```elixir
defmodule Riverside.Codec.JSON do

  @behaviour Riverside.Codec

  require Logger

  @impl true
  def frame_type do
    :text
  end

  @impl true
  def encode(msg) do
    case Poison.encode(msg) do

      {:ok, value} ->
        {:ok, value}

      {:error, exception} ->
        Logger.debug "<Riverside.Codec.JSON> failed to encode: #{inspect exception}"
        {:error, :invalid_message}

    end
  end

  @impl true
  def decode(data) do
      case Poison.decode(data) do

        {:ok, value} ->
          {:ok, value}

        {:error, exception} ->
          Logger.debug "<Riverside.Codec.JSON> failed to decode: #{inspect exception}"
          {:error, :invalid_message}

      end
  end

end
```

ProtocolBufferを使いたい場合なども簡単にカスタムコーデックを作れます。