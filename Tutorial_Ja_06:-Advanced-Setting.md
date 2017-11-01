### Transmission Limitter

```elixir
config :my_app, MyApp.Handler,
  transmission_limit: [duration: 2_000, capacity: 50]
  connection_timeout: 120_000,
```

このようにすると、2秒の間に、50個以上のTEXTフレーム or BINARYフレームを送信した
コネクションは強制的に切断されるようになっています。

(上記のduration, capacityはデフォルト値なので、このままで良ければ記述する必要はありません)

この制限による切断される場合、`:too_meny_messages`をreasonとして、terminateが呼ばれますので、
「こういったユーザーに対してアカウントロックをかけたい」など、何かしら対策を取りたい場合にはここを利用できます。

```elixir
def terminate(:too_many_messages, session, state) do
  report_attack(session.user_id)
  :ok
end
```