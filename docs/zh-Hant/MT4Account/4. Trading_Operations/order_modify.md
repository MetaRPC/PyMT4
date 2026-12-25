# 修改訂單

> 修改現有訂單的 SL、TP、掛單價格或到期時間。

**API 資訊：**

* **低階 API：** `MT4Account.order_modify(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload：** `OrderModifyData`

## 💬 核心要點

* **功能。**更新既有訂單的 SL／TP；若為掛單，也可修改進場價格與到期時間。
* **用途。**不必平倉即可管理進行中的訂單——移動停損、保本、重新定價掛單。
* **適用時機。**調整保護價或掛單價格時使用。MT4Sugar 的 `modify_sl_tp_by_price`／`modify_sl_tp_by_pips` 封裝了此方法。

---

## 🎯 用途

* 修改進行中訂單的 SL／TP
* 重新定價掛單
* 更新掛單到期時間

---

## 方法簽章

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // 掛單價格
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // （另有 new_expiration_utc）
}
```

**Payload 訊息：**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `order_ticket` | `int` | 要修改的 ticket。 |
| `new_price` | float，可選 | 新的掛單價格（已成交的市價單會忽略此欄）。 |
| `new_stop_loss` | float，可選 | 新的 SL 價格。 |
| `new_take_profit` | float，可選 | 新的 TP 價格。 |
| `new_expiration` | datetime，可選 | 新的到期時間（掛單）。 |
| `deadline` | datetime，可選 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，可選 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `OrderModifyData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | 變更已套用時為 True |

> 呼叫失敗時會拋出 `ApiExceptionMT4`——例如 SL／TP 距離過近時的 `ERR_INVALID_STOPS`（130），或沒有任何變更、或訂單過於接近市價時的 `ERR_NO_RESULT`／`ERR_TRADE_MODIFY_DENIED`（145）。

---

## 🧩 注意事項與提示

* **傳入價格，不是 pip。**`new_stop_loss`／`new_take_profit` 是絕對價格——請自行從 pip 換算（或使用 MT4Sugar 的 `modify_sl_tp_by_pips`）。
* **只傳入要變更的欄位。**僅填寫要更新的參數，其餘保持 `None`。
* **遵守 stops 級別。**新的 SL／TP 與價格之間至少要相隔 `TradeStopsLevel` 個 points（[symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)）。
* **區分掛單與市價單。**`new_price`／`new_expiration` 只適用於掛單；已成交的市價單應修改 SL／TP。
* **部分經紀商會把無變更呼叫視為錯誤。**重新提交相同值可能拋出例外，而不是靜默成功——只有在內容確實變更時才呼叫。

---

## 🔗 使用範例

### 1) 為訂單設定 SL 與 TP

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("已修改" if res.order_was_modified else "沒有變更")
    return res.order_was_modified
```

### 2) 追蹤停損（只移動 SL）

多單價格上漲時上調停損——此範例執行一次移動。

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # 用於 BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) 重新定價掛單

將尚未成交的 BUY LIMIT 移到新價位。

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ 常見問題

* **絕對價格。**SL／TP／price 都是價格，不是距離——呼叫前應先計算好。
* **停損距離過近。**違反 `TradeStopsLevel` 會拋出 `ERR_INVALID_STOPS`（130）。
* **無變更的呼叫。**重複提交相同值可能拋出例外（`ERR_TRADE_MODIFY_DENIED` 145／no result）——請先檢查是否有變更。
* **例外，不是傳回碼。**失敗時會拋出 `ApiExceptionMT4`；請用 `try/except` 處理。

---

## 🧪 測試建議

* **正常流程（市場開市）。**修改未結訂單的 SL／TP 後應傳回 `order_was_modified == True`，且新值應出現在 [opened_orders](../2. Orders_History/opened_orders.md) 中。
* **SL 距離過近。**將停損設在 `TradeStopsLevel` 範圍內，應拋出 `ERR_INVALID_STOPS`（130）。
* **無變更。**再次套用相同的 SL／TP 可能傳回 False 或拋出例外——請確認你的程式碼能處理兩種情況。

---

## 📚 另請參閱

* [送出訂單](order_send.md)
* [平倉／刪除訂單](order_close_delete.md)
* [未結訂單](../2. Orders_History/opened_orders.md)

* **回到：** [交易操作 — 總覽](Trading_Operations.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
