
WebSocket接続のためのハンドラを定義していきます。

まずは、新しいモジュールを定義し、冒頭でoptionを渡しながら**use Riverside**しましょう。

```elixir
defmodule YourApp.Handler do

  use Riverside, 
    authentication: {:basic, "example.org"}

  # other implementations...

end
```

