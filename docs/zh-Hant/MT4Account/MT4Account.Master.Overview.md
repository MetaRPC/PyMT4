# MT4Account — 總覽

> 用一頁快速掌握：MetaTrader 4 的低階 gRPC 用戶端。可從此處跳到任一分組總覽或方法規格。

`MT4Account` 是 **第 1 層** — 直接對 MT4 終端機閘道發出 gRPC/protobuf 呼叫。`MT4Service`（型別化包裝層）與 `MT4Sugar`（高階輔助方法）都建立在它之上。

它在 5 個分組中提供 **25 個功能方法**（另有連線與串流輔助方法）。MT4 使用單一訂單清單 — 沒有持倉／成交拆分，也沒有 Depth-of-Market、`order_check` 或 `order_calc_*`（這些僅適用於 MT5）。

---

## 🚦 從這裡開始 — 分組總覽

* **[1. 帳戶資訊 — 總覽](./1.%20Account_Information/Account_Information.Overview.md)**  
  帳戶快照與績效：餘額／淨值／保證金、交易統計、淨值曲線，以及未實現損益的極值。
* **[2. 訂單與歷史紀錄 — 總覽](./2.%20Orders_History/Orders_History.Overview.md)**  
  目前未平倉訂單（市價單 + 掛單）、對應的 ticket 清單，以及已平倉訂單歷史。
* **[3. 商品與報價 — 總覽](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  商品清單、即時報價、OHLC 柱線歷史、各商品參數、tick 價值、Market Watch 選取與伺服器時區。
* **[4. 交易操作 — 總覽](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  送出市價單／掛單、修改 SL/TP／價格、平倉或刪除，以及對沖平倉。
* **[5. 串流方法 — 總覽](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  即時 async generator：tick、交易事件、ticket 清單與未平倉訂單盈虧。

---

## 🧭 方法分組

| 分組 | 方法 |
|-------|---------|
| 帳戶資訊 | `account_summary`、`trade_stats`、`trade_unrealized_pl`、`equity_history`、`trade_stats_equity_history` |
| 訂單與歷史紀錄 | `opened_orders`、`opened_orders_tickets`、`orders_history` |
| 商品與報價 | `symbols`、`quote`、`quote_many`、`quote_history`、`symbol_params_many`、`tick_value_with_size`、`symbol_select`、`server_timezone` |
| 交易操作 | `order_send`、`order_modify`、`order_close_delete`、`order_close_by` |
| 串流方法 | `on_symbol_tick`、`on_trade`、`on_opened_orders_tickets`、`on_opened_orders_profit`、`on_connect_state` |

---

## 🔌 使用方式（Python async/await）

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

> 每個方法都是 `async`，必須以 `await` 呼叫。錯誤會以例外形式出現
> （`ApiExceptionMT4` / `ConnectExceptionMT4`）— 請參閱
> [傳回碼參考](../All_Guides/RETURN_CODES_REFERENCE.md)。

---

## 另請參閱

* [ENUM 使用參考](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC 串流管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service 總覽](../MT4Service/MT4Service.Overview.md) · [MT4Sugar 參考](../MT4Sugar/MT4Sugar.Master.Overview.md)
