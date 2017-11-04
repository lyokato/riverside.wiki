Handlerモジュールに各コールバックに渡されるsessionというデータは何でしょうか。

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

一番重要なのは次の２つです。

- user_id
- session_id

`user_id`は`authenticate/4`が返した値です。

`authenticate/4`が成功を返すと、Riversideはランダムなsession_idを発行し、その接続に紐付けます。
