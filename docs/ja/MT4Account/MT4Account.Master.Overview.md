# MT4Account — 全体概要

> MetaTrader 4用low-level gRPC clientの全体像をつかむためのページです。各グループの概要やメソッド仕様へ、ここから移動できます。

`MT4Account`は**Layer 1**で、MT4 terminal gatewayにgRPC／protobuf callを直接送ります。その上に`MT4Service`（型付きfacade）と`MT4Sugar`（high-level helper）が構築されています。

**主要メソッドは5つのグループに分かれ、合計25個**あります。接続やstream用のhelperも利用できます。MT4では注文一覧が1つにまとまっており、positionとdealを別々には扱いません。また、Depth-of-Market、`order_check`、`order_calc_*`には対応していません（いずれもMT5専用です）。

---

## 🚦 まずはここから — 各セクションの概要

* **[1. 口座情報 — 概要](./1.%20Account_Information/Account_Information.Overview.md)**  
  口座情報とパフォーマンスをまとめて確認します。balance／equity／margin、取引統計、equity curve、含み損益の最大・最小値を取得できます。
* **[2. 注文と履歴 — 概要](./2.%20Orders_History/Orders_History.Overview.md)**  
  現在の未決済注文（成行注文と指値注文）、ticket一覧、決済済み注文の履歴を扱います。
* **[3. シンボルとレート — 概要](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  シンボル一覧、リアルタイムレート、OHLC bar履歴、シンボルごとのパラメーター、tick value、Market Watchへの追加／削除、server timezoneを取得・操作します。
* **[4. 取引操作 — 概要](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  成行注文や指値注文の送信、SL／TP／価格の変更、注文の決済・削除、反対注文による決済を行います。
* **[5. ストリーミングメソッド — 概要](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  tick、取引event、ticket一覧、未決済注文の損益を非同期ジェネレーターでリアルタイムに受け取ります。

---

## 🧭 メソッドグループ

| グループ | メソッド |
|-------|---------|
| 口座情報 | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| 注文と履歴 | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| シンボルとレート | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| 取引操作 | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| ストリーミングメソッド | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 使用例（Python async／await）

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(summary.account_balance, summary.account_equity)

    await account.channel.close()

asyncio.run(main())
```

> すべてのメソッドは`async`なので、`await`を付けて呼び出してください。errorはexception
>（`ApiExceptionMT4`／`ConnectExceptionMT4`）として通知されます。
> [リターンコード一覧](../All_Guides/RETURN_CODES_REFERENCE.md)を参照してください。

---

## 関連ドキュメント

* [ENUMの使い方](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPCストリーム管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Serviceの概要](../MT4Service/MT4Service.Overview.md) · [MT4Sugarリファレンス](../MT4Sugar/MT4Sugar.Master.Overview.md)
