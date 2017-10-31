前回のEcho Serverのチュートリアルで作成したハンドラクラスをもう一度みてみましょう。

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

`handle_message/3`だけを実装しています。

Riversideが用意しているコールバック関数はあと３つあります。

- authenticate/4
- init/2
- terminate/3