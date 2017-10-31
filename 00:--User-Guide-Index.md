## User Guide

Riversideは、ElixirでプレーンなWebSocketアプリケーションを作るためのシンプルなフレームワークです。

最も最低限の機能を持つエコーサーバーを書いてみましょう

```elixir
defmodule MyApp.Handler do

  use Riverside, otp_app: :my_app

  @impl true
  def handle_message(msg, session, state) do
    deliver_me(msg)
  end

end
```