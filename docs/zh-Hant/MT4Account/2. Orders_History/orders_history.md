# 訂單歷史

> 依時間範圍、分頁與排序方式取得已平倉（歷史）訂單，可用作交易日誌。

**API 資訊：**

* **低階 API：** `MT4Account.orders_history(...)` （定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.AccountHelper`
* **RPC：** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload：** `OrdersHistoryData`

## 💬 核心要點

* **功能。** 傳回指定時間範圍內的已平倉訂單，每項都包含開倉／平倉價格與時間，以及已實現利潤。
* **用途。** 產生報告、分析 P/L、統計勝率與驗證策略。
* **使用時機。** 交易時段結束後，或需要複盤實際交易情況時。

---

## 🎯 用途

* 指定日期範圍內的已平倉訂單
* 每筆訂單的開倉／平倉價格、開倉／平倉時間與已實現利潤
* 對大量歷史記錄進行分頁（`total_count`、`next_page_token`）
* 指定排序順序

---

## 方法簽章

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息（關鍵欄位）：**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // 時間範圍起點
  Timestamp input_to = 3;          // 時間範圍終點
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload 訊息：**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto 原始拼寫（一個 s）
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | 排序方式；預設值為 `HISTORY_SORT_BY_CLOSE_TIME_DESC`。 |
| `from_time` | datetime，可選 | 時間範圍起點（UTC）。 |
| `to_time` | datetime，可選 | 時間範圍終點（UTC）。 |
| `page_number` | int，可選 | 從 0 開始的頁碼索引。 |
| `items_per_page` | int，可選 | 每頁項目數。 |
| `deadline` | datetime，可選 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，可選 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `OrdersHistoryData`

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | 目前頁的已平倉訂單 |
| `total_count` | `int` | 符合查詢條件的訂單總數（所有頁合計） |
| `next_page_token` | `str` | 下一頁的 token/cursor（按 token 分頁時） |

每個 `HistoryOrderInfo` 資料項（在未結訂單結構上增加平倉欄位）：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `ticket` | `int` | 訂單 ticket |
| `symbol` | `str` | 商品 |
| `order_type` | `OpenedOrderType` (`int`) | 操作類型（`OO_OP_*`） |
| `lots` | `float` | 交易量 |
| `open_price` / `close_price` | `float` | 進場 / 出場價格 |
| `stop_loss` / `take_profit` | `float` | SL / TP 價格（未設定時為 0） |
| `profit` | `float` | 已實現利潤（不含 swap / commission） |
| `swap` / `commision` | `float` | 成本（注意 proto 拼寫為 `commision`） |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | 進場 / 出場時間 |
| `magic_number` | `int` | Expert/magic 編號 |
| `comment` | `str` | 訂單 comment |

---

## 🧱 相關 enum（來自 proto）

### `EnumOrderHistorySortType` — 輸入參數 `sort_mode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | 依開倉時間升序 |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | 依開倉時間降序 |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | 依平倉時間升序 |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | 依平倉時間降序（預設） |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | 依 ticket ID 升序 |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | 依 ticket ID 降序 |

> `order_type` 使用的 `OpenedOrderType`（`OO_OP_*`）enum 與 [opened_orders](opened_orders.md) 相同。

---

## 🧩 注意事項與提示

* **限定時間範圍。** 同時傳入 `from_time` 與 `to_time`；省略時會傳回所有歷史記錄的預設頁。
* **使用 `total_count` 控制分頁。** 該值是相符結果總數；當 `page_number * items_per_page < total_count` 時繼續遍歷各頁。
* **每筆交易的淨結果**為 `profit + swap + commision`（成本通常為負數）。
* **餘額/credit 記錄。** 與未結訂單一樣，結果中可能出現 `OO_OP_BALANCE` / `OO_OP_CREDIT`；統計交易資料時請跳過。
* **統計比率時優先使用 [trade_stats](../1. Account_Information/trade_stats.md)。** 它會計算 profit factor、勝率與回撤；需要原始訂單明細時再使用 `orders_history`。

---

## 🔗 使用範例

### 1）最近 30 天的已平倉交易表

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"最近 {days} 天內共有 {hist.total_count} 筆已平倉訂單")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} 手 "
              f"{o.open_price:.5f}->{o.close_price:.5f}  淨 P/L={net:+.2f}")
```

### 2）指定時間範圍內的已實現 P/L 與勝率

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} 筆交易 | 已實現 P/L {realized:+.2f} | 勝率 {wr:.1f}%")
    return realized
```

### 3）遍歷較長的歷史記錄

使用 `total_count` 與 `items_per_page` 遍歷每一頁。

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"已取得 {len(out)} / {res.total_count} 筆訂單")
    return out
```

---

## ⚠️ 常見問題

* **費用需單獨計入。** `profit` 不包含 `swap`/`commision`；要得到實際淨值，需要將它們加上。
* **要獲得有意義的結果，必須指定時間範圍。** 如果不傳 `from_time`/`to_time`，傳回的是預設頁，而不是「全部」歷史記錄。
* **分頁邊界。** 收集到 `total_count` 筆記錄（或某一頁為空）後應停止，以免陷入無限迴圈。
* **Proto 中的拼寫：** `commision`（只有一個 s）。

---

## 🧪 測試建議

* **指定時間範圍。** 在有歷史記錄的模擬帳戶上，`len(orders_info) <= total_count`，且時間戳應落在 `[from_time, to_time]` 範圍內。
* **完整交易流程。** 開倉後再平倉，然後查詢覆蓋目前時間的範圍；結果中應包含該 ticket，並帶有 `close_time` 與已實現的 `profit`。
* **分頁。** 當 `items_per_page` 小於 `total_count` 時，合併各頁結果應得到完整資料集，且沒有重複項。

---

## 📚 另請參閱

* [目前未結訂單](opened_orders.md)
* [目前未結訂單的 Ticket](opened_orders_tickets.md)
* [交易統計](../1. Account_Information/trade_stats.md)

* **傳回：** [訂單與歷史記錄概覽](Orders_History.Overview.md) · [MT4Account 總覽](../MT4Account.Master.Overview.md)
