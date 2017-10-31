## User Guide

Riversideは、ElixirでプレーンなWebSocketアプリケーションを作るためのシンプルなフレームワークです。

最も最低限の機能を持つエコーサーバーを書いてみましょう。

クライアントからのメッセージ処理を記述するハンドラクラスを用意します。
今回は**MyApp.Handler**という名前にしてみます。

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

お決まりのアプリケーションクラスを用意します。

```elixir

defmodule MyApp.Application do

  use Application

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

以下のようにRiverside.Spec.childrenを呼び出すことで、Supervisorに渡すspecを準備しています。
最初の引数に、用意したハンドラクラス(今回はMyApp.Handler)を指定し、そのあとはオプションとなるキーワードリストを渡します。

```elixir
Riverside.Spec.children(MyApp.Handler, path: "/", port: 3000)
```