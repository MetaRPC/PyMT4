# 對沖平倉

> 使用同一商品的反向訂單平掉一筆訂單——一次操作即可抵銷對沖部位。

**API 資訊：**

* **低階 API：** `MT4Account.order_close_by(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload：** `OrderCloseByData`

## 💬 核心要點

* **功能。**使用同一商品、方向相反的訂單平掉一筆訂單，讓兩筆訂單相互抵銷。
* **用途。**以單一次操作解除對沖（同一商品的一筆買單與一筆賣單），而不必分別平掉每一腿。
* **適用時機。**同一商品同時持有方向相反的訂單，並希望將它們抵銷時。

---

## 🎯 用途

* 對兩筆方向相反的 ticket 執行對沖平倉
* 一次呼叫抵銷對沖部位
* 取得平倉後的價格／利潤

---

## 方法簽章

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload 訊息：**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `ticket_to_close` | `int` | 要平掉的 ticket。 |
| `opposite_ticket_closing_by` | `int` | 用來平掉它的反向 ticket。 |
| `deadline` | datetime，可選 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，可選 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `OrderCloseByData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `close_price` | `float` | 對沖平倉成交價格 |
| `profit` | `float` | 此操作實現的利潤 |
| `close_time` / `close_time_utc` | `datetime` | 平倉時間（伺服器／UTC） |

---

## 🧩 注意事項與提示

* **兩腿必須方向相反且屬於同一商品。**例如同一商品的一筆 BUY 與一筆 SELL；對沖平倉會將二者抵銷。
* **ticket 順序有意義。**`ticket_to_close` 是要平掉的訂單；`opposite_ticket_closing_by` 是用來抵銷它的反向訂單。
* **經紀商支援程度不同。**並非所有經紀商都允許對沖平倉（且帳戶必須允許對沖）；不支援時會拋出 `ApiExceptionMT4`。
* **替代方式：**若無法使用對沖平倉，可分別以 [order_close_delete](order_close_delete.md) 平掉每一腿。
* **市場必須開市**——休市會拋出 `ERR_MARKET_CLOSED`（132）。

---

## 🔗 使用範例

### 1) 用一筆訂單平掉另一筆

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"已用 #{opposite} 平掉 #{ticket}：利潤={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) 抵銷同一商品的對沖部位

找出同一商品的一筆買單與一筆賣單，並讓二者相互平倉。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} 對沖已抵銷：利潤={res.profit:+.2f}")
        return res
    print(f"{symbol} 沒有方向相反的訂單對")
```

---

## ⚠️ 常見問題

* **必須是真正的反向訂單對。**同一商品、方向相反——否則呼叫會被拒絕。
* **帳戶可能不允許對沖。**禁止對沖（或對沖平倉）的經紀商會拋出 `ApiExceptionMT4`；此時可改用 [order_close_delete](order_close_delete.md)。
* **市場休市。**休市期間呼叫會拋出 `ERR_MARKET_CLOSED`（132）。
* **例外，不是傳回碼。**請用 `try/except` 處理。

---

## 🧪 測試建議

* **正常流程（市場開市且允許對沖）。**在同一商品上分別開立 0.01 手 BUY 與 SELL，再呼叫 `order_close_by` → 兩筆訂單都應從 [opened_orders](../2. Orders_History/opened_orders.md) 消失。
* **不支援的情況。**在不允許對沖的經紀商帳戶上測試，確認呼叫會拋出例外，而不是靜默無操作。
* **結果欄位。**呼叫成功後應填入 `close_price` 與 `close_time`。

---

## 📚 另請參閱

* [送出訂單](order_send.md)
* [平倉／刪除訂單](order_close_delete.md)
* [修改訂單](order_modify.md)

* **回到：** [交易操作 — 總覽](Trading_Operations.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
