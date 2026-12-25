# 平倉／刪除訂單

> 全部或部分平掉市價單，或刪除掛單——一次呼叫即可處理兩種操作。

**API 資訊：**

* **低階 API：** `MT4Account.order_close_delete(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload：** `OrderCloseDeleteData`

## 💬 核心要點

* **功能。**全部或部分平掉已成交的市價單，或移除尚未成交的掛單——伺服器會依訂單類型選擇正確操作。
* **用途。**平倉離場、部分停利，或取消掛單。
* **適用時機。**停利／停損、分批平倉或清理訂單時使用。MT4Sugar 的 `close`／`close_all`／`cancel_pendings` 封裝了此方法。

---

## 🎯 用途

* 全部平掉市價單
* 部分平掉市價單（傳入 `lots`）
* 刪除掛單
* 透過 `mode` 得知實際執行的操作

---

## 方法簽章

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // 部分平倉手數；全部平倉時省略
  double closing_price = 3;   // 市價單平倉價格（可選）
  int32 slippage = 4;
}
```

**Payload 訊息：**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // 實際執行的操作
  string history_order_comment = 2;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `order_ticket` | `int` | 要平倉或刪除的 ticket。 |
| `lots` | float，可選 | 要平掉的手數（部分平倉）；全部平倉時省略。 |
| `closing_price` | float，可選 | 市價單的平倉價格。 |
| `slippage` | int，可選 | 最大滑價，單位為 points。 |
| `deadline` | datetime，可選 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，可選 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `OrderCloseDeleteData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | 市價單已平倉，或掛單已刪除 |
| `history_order_comment` | `str` | 結果對應的歷史／平倉 comment |

---

## 🧱 相關 enum（來自 proto）

### `OrderCloseDeleteMode` — 欄位 `mode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | 市價單已平倉 |
| `OCD_PENDING_ORDER` | 1 | 掛單已刪除 |

> 透過 `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` 存取。

---

## 🧩 注意事項與提示

* **一次呼叫處理兩種操作。**你不必選擇平倉或刪除——伺服器會依訂單類型執行，並在 `mode` 中回報。
* **部分平倉。**傳入小於訂單目前手數的 `lots`；剩餘部分會以另一個 ticket 繼續保持未結。
* **刪除掛單時會忽略 `lots`。**掛單會整筆移除。
* **平掉市價單時市場必須開市**——週末或休市會拋出 `ERR_MARKET_CLOSED`（132）。
* **批次出場。**要平掉多筆訂單時，請使用 MT4Sugar 的 `close_all`／`cancel_pendings`，不要手動迴圈呼叫此方法。

---

## 🔗 使用範例

### 1) 全部平掉一筆訂單

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "市價單已平倉" if res.mode == 0 else "掛單已刪除"
    print(f"#{ticket}：{kind}")
    return res
```

### 2) 部分平倉（分批出場）

平掉一半部位，其餘繼續持有。

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}：已平 {half} 手，其餘繼續持有")
```

### 3) 平掉某個商品的所有訂單

取得未結訂單，再逐筆處理符合的 ticket。

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"已平倉 #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} 失敗：{e}")
```

---

## ⚠️ 常見問題

* **市場休市。**休市時平掉市價單會拋出 `ERR_MARKET_CLOSED`（132）——通常仍可刪除掛單。
* **部分平倉限制。**`lots` 必須符合該商品的交易量步長，且不得大於訂單目前手數。
* **例外，不是傳回碼。**失敗時會拋出 `ApiExceptionMT4`；請用 `try/except` 處理。
* **訂單可能已平倉。**對已不存在的 ticket 再次平倉會拋出例外——清理迴圈應能處理這種情況。

---

## 🧪 測試建議

* **完整開平倉流程（市場開市）。**先呼叫 [order_send](order_send.md)，再呼叫 `order_close_delete` → `mode == OCD_MARKET_ORDER`；該 ticket 應從 [opened_orders](../2. Orders_History/opened_orders.md) 消失。
* **刪除掛單。**掛出一筆掛單並刪除 → `mode == OCD_PENDING_ORDER`。
* **部分平倉。**平掉 0.02 部位的一部分，並確認剩餘 0.01 仍保持未結。

---

## 📚 另請參閱

* [送出訂單](order_send.md)
* [修改訂單](order_modify.md)
* [對沖平倉](order_close_by.md)

* **回到：** [交易操作 — 總覽](Trading_Operations.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
