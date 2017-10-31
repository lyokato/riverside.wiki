## Synopsis and Simplest Echo Server

Riversideは、ElixirでプレーンなWebSocketアプリケーションを作るためのシンプルなフレームワークです。

最も最低限の機能を持つエコーサーバーを書いてみましょう。

クライアントからのメッセージ処理を記述するハンドラクラスを用意します。
今回は`MyApp.Handler`という名前にしてみます。

```elixir
defmodule MyApp.Handler do

  use Riverside, otp_app: :my_app

  @impl true
  def handle_message(msg, session, state) do

    deliver_me(msg)

    {:ok, session, state}
  end

end
```

コードを見れば、内容は何となく想像できるのではないでしょうか？

お決まりのアプリケーションクラスを用意していきましょう。

```elixir

defmodule MyApp.Application do

  use Application
  require Logger

  def init do
    # do nothing
  end

  def start(_type, _args) do

    Logger.info "start application"

    import Supervisor.Spec, warn: false

    opts = [strategy: :one_for_one,
            name:     MyApp.Supervisor]

    Riverside.Spec.children(MyApp.Handler, path: "/", port: 3000)
    |> Supervisor.start_link(opts)
  end

end
```

以下のように`Riverside.Spec.children`を呼び出すことで、Supervisorに渡すspecを準備しています。
最初の引数に、用意したハンドラクラス(今回は`MyApp.Handler`)を指定し、そのあとはオプションとなるキーワードリストを渡します。

```elixir
Riverside.Spec.children(MyApp.Handler, path: "/", port: 3000)
```

上記のような設定でアプリケーションを起動すると、例えば以下のようなURLで、WebSocketのサービスが提供できるようになります。

```
ws://127.0.0.1:3000/
```

最後にもう一つやることがあります。 MyApp.Handlerの冒頭で以下のようにしていたことを思い出してください。

```elixir
use Riverside, otp_app: :my_app
```

これは、ElixirでWebアプリケーションを作成したことがある方にはお馴染みの,
Ecto.Repoと同様のconfigurationの設定です。

あなたのアプリケーションのconfigファイルに、以下のようなパートを追加しましょう。

```elixir
config :my_app, MyApp.Handler,
  connection_timeout: 60_000
```

これにより、MyApp.Handlerはconfigurationを読み込めるようになりました。
今回は`connection_timeout`だけを指定しておきます。

適当なWebSocket clientを作成して動作を確認してみるといいでしょう

```javascript
const WebSocket = require('ws');
const ws = new WebSocket('ws://localhost:3000/', {})
ws.on('open', () => {
  console.log("opened");
  ws.send(JSON.stringify({foo: "bar"}));
});
ws.on('message', (data) => {
  console.log(data);
});
```