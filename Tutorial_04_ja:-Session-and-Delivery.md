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

とりあえず以下のデータがあることを覚えていてください

- user_id
- session_id
- peer