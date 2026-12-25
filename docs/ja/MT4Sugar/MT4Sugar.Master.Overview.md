# MT4Sugar — 全体概要

> 簡潔なcall、pip単位のSL／TP、リスクに応じたロット計算、trailing stop、watcher、waiterを提供する**high-level API**です。多くのstrategyで最初に確認するページです。

`MT4Sugar`は**Layer 3**です。[`MT4Service`](../MT4Service/MT4Service.Overview.md)の上位に位置し、rawな操作を使いやすい短いcallにまとめます。シンボル、ロット数、pip幅、価格を渡すと、正規化、enum変換、内部処理を行います。

```
MT4Sugar    (HIGH)   簡潔なcall、リスク計算、trailing stop、watcher  ← このページ
MT4Service  (MID)    MT4Accountを使いやすくwrapしたfacade
MT4Account  (LOW)    raw gRPC／protobuf
```

接続済みのserviceからinstanceを取得します。

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← high-level API

    # 簡潔なcall:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)`は、利用範囲を限定できる`async with`にも対応しています。

---

## 🚦 メソッドグループ

* **[1. 接続と既定値](./1.%20Connection_Defaults.md)** — `ensure_connected`、`ping`、`set_defaults`、`with_defaults`、`ensure_symbol`、`diag_snapshot`、`disconnect`
* **[2. 価格とレート](./2.%20Prices_Quotes.md)** — `last_quote`、`mid_price`、`quotes`、`spread_pips`、`ticks`、`bars`、`wait_price`
* **[3. シンボル計算と正規化](./3.%20Symbol_Math.md)** — `point`、`digits`、`pip_size`、`pips_to_price`、`price_to_pips`、`normalize_price`、`normalize_lot`、`tick_value`
* **[4. リスクに基づくロット計算](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`、`calc_cash_risk`、`breakeven_price`
* **[5. 注文発注](./5.%20Order_Entry.md)** — `buy_market`、`sell_market`、`buy_limit`、`sell_limit`、`buy_stop`、`sell_stop`、`place_order`
* **[6. 注文管理](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`、`modify_sl_tp_by_price`、`close`、`close_partial`、`close_by`、`close_by_tickets`、`close_all`、`cancel_pendings`
* **[7. trailing stopとbreak-even](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`、`unset_trailing_stop`、`auto_breakeven`、`close_by_breakeven`
* **[8. watcherとwaiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`、`watch_trades`、`watch_opened_orders`、`watch_profit`、`watch_tickets`、`unwatch`、`wait_filled`、`wait_closed`
* **[9. 注文情報とエクスポージャー](./9.%20Order_Info.md)** — `find_orders`、`orders_for_symbol`、`positions_value`、`exposure_summary`

---

## 🧩 共通ルール

* **pointではなくpipを使います。** SL／TPと距離は**pip**（`sl_pips`、`tp_pips`、`distance_pips`）で指定します。Sugarがシンボルのpip sizeを使って価格に換算します。
* 発注methodの**lotsはkeyword-only引数**です（`buy_market("EURUSD", lots=0.01)`）。
* **値は自動で正規化されます。** ロット数はvolume stepに、価格はシンボルのDigitsに合わせます。
* **default値：** `set_defaults(...)`で複数のcallに使うsymbol／magic／deviation／riskを設定できます。`with_defaults(...)`はscope内だけの上書きです。
* **error：** `MT4Error`のsubclass（`OrderRejected`、`ModifyRejected`など）が発生します。[リターンコード一覧](../All_Guides/RETURN_CODES_REFERENCE.md)を参照してください。

---

## 関連項目

* [MT4Service — 概要](../MT4Service/MT4Service.Overview.md)
* [MT4Account — 全体概要](../MT4Account/MT4Account.Master.Overview.md)
* [リターンコード一覧](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPCストリーム管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
