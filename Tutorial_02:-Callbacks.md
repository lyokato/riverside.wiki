前回のEcho Serverのチュートリアルで作成したハンドラモジュールをもう一度みてみましょう。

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

Riversideが用意しているコールバック関数は他にも以下のようなものがあります。

- authenticate/4
- init/2
- handle_info/3
- terminate/3

OTPに慣れていればauthenticate以外は想像がつくのではないでしょうか。

接続時のset upや切断時のclean upがしたければ
`init/2`や`terminate/3`を利用するとよいでしょう。

```elixir
defmodule MyApp.Handler do

  use Riverside, otp_app: :my_app

  @impl true
  def handle_message(msg, session, state) do

    deliver_me(msg)

    {:ok, session, state}
  end

  @impl true
  def init(session, state) do

    do_some_setup(state)

    {:ok, session, state}
  end

  @impl true
  def terminate(_reason, _session, state) do

    do_some_cleanup(state)

    :ok
  end

end
```

まだ説明が足りていないところがあります。各引数のsessionやstateについてです。

OTPに慣れていればstateは任意の型のデータであることが想像できるでしょうが、
このデータはどこで初期化されるのでしょうか。

これらについては、残りのcallback関数である`authenticate/4`について詳しく説明しなければなりません。