
```elixir
defmodule YourApp.Handler do

  use Riverside

  # ... 

  def handle_message(message, session, state) do

    {:ok, session, state}
  end
end
```