# MT4Sugar — 總覽

> **高階 API**：單行操作、以 pip 設定 SL/TP、依風險計算部位大小、移動停損、watcher 與 waiter。大多數策略都適合從這裡開始。

`MT4Sugar` 是 **第 3 層**。它建立在 [`MT4Service`](../MT4Service/MT4Service.Overview.md) 之上，把底層操作轉成好用的單行操作——你傳入商品、手數、pip 與價格，它會處理正規化、enum 對應與底層細節。

```
MT4Sugar    (HIGH)   單行操作、依風險計算部位大小、移動停損、watcher  ← 目前所在層
MT4Service  (MID)    MT4Account 的友善包裝層
MT4Account  (LOW)    原始 gRPC / protobuf
```

從已連線的 service 取得實例：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← 高階 API

    # 單行操作：
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` 也支援以 `async with` 管理作用域內的使用。

---

## 🚦 方法分組

* **[1. 連線與預設值](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. 價格與報價](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. 商品計算與正規化](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. 依風險計算部位大小](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. 下單](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. 訂單管理](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. 移動停損與損益兩平](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Watcher 與 Waiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. 訂單資訊與曝險](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 慣例

* **使用 pip，而不是 point。** SL/TP 與距離都以 **pip** 表示（`sl_pips`、`tp_pips`、`distance_pips`）；Sugar 會依商品的 pip 大小換算成價格。
* **下單方法中的 `lots` 只能以關鍵字傳入**（`buy_market("EURUSD", lots=0.01)`）。
* **自動正規化。** 手數會對齊交易量步長，價格會對齊商品的小數位數。
* **預設值。** `set_defaults(...)` 可設定後續呼叫共用的預設商品／magic／deviation／risk；`with_defaults(...)` 用於作用域內的暫時覆寫。
* **錯誤**會拋出 `MT4Error` 子類別（`OrderRejected`、`ModifyRejected` 等）——請參閱[傳回碼參考](../All_Guides/RETURN_CODES_REFERENCE.md)。

---

## 另請參閱

* [MT4Service — 總覽](../MT4Service/MT4Service.Overview.md)
* [MT4Account — 總覽](../MT4Account/MT4Account.Master.Overview.md)
* [傳回碼參考](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC Stream 管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
