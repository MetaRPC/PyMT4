# MT4Service — 總覽

> **中階包裝層**：提供與 `MT4Account` 相同的操作，但使用更順手的 Python 簽章，並自動解包結果。

`MT4Service` 是 **Layer 2**。它包裝已連線的 [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md)，並且：

* 接受**字串 enum**（`timeframe="H1"`、`sort="open_desc"`），不必傳 protobuf 常數；
* 將 protobuf 容器**解包**為普通 Python 清單；
* 接受**直觀的關鍵字名稱**（`side`、`lots`、`sl`、`tp`、`magic`），並對應到底層 request；
* 補上**合理的預設值**（例如為 `quote_history` 設定歷史時間範圍）。

更高階的單行操作與依風險計算部位大小，由上一層 [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) 提供（可透過 `service.sugar` 使用）。

```
MT4Sugar    (HIGH)   單行操作、依風險計算部位大小、監控
MT4Service  (MID)    便利包裝層  ← 目前所在層
MT4Account  (LOW)    原始 gRPC / protobuf
```

---

## 🚦 方法分組

每組內容集中在單一頁面；請依連結查看。

* **[1. 帳戶資訊](./1.%20Account_Information.md)** — `account_summary`、`trade_stats`、`trade_unrealized_pl`、`equity_history`、`trade_stats_equity_history`
* **[2. 訂單與歷史紀錄](./2.%20Orders_History.md)** — `opened_orders`、`opened_orders_tickets`、`orders_history`
* **[3. 商品與報價](./3.%20Symbols_Quotes.md)** — `symbols`、`quote`、`quote_many`、`quote_history`、`symbol_params_many`、`tick_value_with_size`、`symbol_select`、`server_timezone`
* **[4. 交易操作](./4.%20Trading_Operations.md)** — `order_send`、`order_modify`、`order_close_delete`、`order_close_by` **+** `MT4ServiceTrade` 輔助方法（`buy_market`、`sell_market`、`buy_limit`/`stop`、`sell_limit`/`stop`、`close`、`close_partial`、`close_by`、`modify_sl_tp`、`set_trade_defaults`、`order_send_with_defaults`）
* **[5. 串流方法](./5.%20Streaming_Methods.md)** — `on_symbol_tick`、`on_trade`、`on_opened_orders_tickets`、`on_opened_orders_profit`、`on_connect_state`

---

## 🔌 連線與生命週期

`MT4Service` 包裝 `MT4Account`；可透過其中任一物件連線。

| 方法 | 說明 |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | 以經紀商伺服器名稱連線。 |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | 連線至終端機 host/port。 |
| `reconnect()` | 重新建立工作階段。 |
| `disconnect(delete=False)` | 釋放工作階段。 |
| `get_headers()` | 目前的 gRPC metadata 標頭。 |

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    s = await service.account_summary()
    print(s.account_balance, s.account_equity)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧩 `sugar` 屬性

`service.sugar` 會傳回已繫結至此 service、可立即使用的 [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)，也就是高階 API：

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ 交易輔助方法 — `MT4ServiceTrade`

便利的下單輔助方法位於小型配套類別 `MT4ServiceTrade`，該類別以 `MT4Service` 為基礎：

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="我的 bot")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

相關說明見 [4. 交易操作](./4.%20Trading_Operations.md)。

---

## 另請參閱

* [MT4Account — 總覽](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar 參考](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [傳回碼參考](../All_Guides/RETURN_CODES_REFERENCE.md)
