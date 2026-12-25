# 未結訂單

> 依你選擇的排序順序，取得目前所有未結訂單（市價單**和**掛單）的完整詳情。

**API 資訊：**

* **低階 API：** `MT4Account.opened_orders(...)` （定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.AccountHelper`
* **RPC：** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload：** `OpenedOrdersData`

## 💬 核心要點

* **功能。** 傳回帳戶中所有有效訂單的完整列表，包括市價單與等待成交的掛單；每項均包含價格、SL/TP、利潤、magic 與時間。
* **用途。** 檢查、管理或平掉目前敞口。
* **使用時機。** 需要訂單詳情時使用。如果只需要 ticket 編號，請改用較輕量的 [opened_orders_tickets](opened_orders_tickets.md)。

---

## 🎯 用途

* 一次取得所有未結市價單與掛單
* 每筆訂單的完整詳情（價格、SL/TP、利潤、swap、magic）
* 指定排序順序
* 在程式碼中依商品 / magic / 方向篩選

---

## 方法簽章

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**請求訊息：**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload 訊息：**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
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
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | 排序方式；預設值為 `SORT_BY_OPEN_TIME_ASC`。 |
| `deadline` | datetime，可選 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，可選 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `OpenedOrdersData`

`order_infos` —— `OpenedOrderInfo` 列表：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `ticket` | `int` | 訂單 ticket |
| `symbol` | `str` | 商品 |
| `order_type` | `OpenedOrderType` (`int`) | 操作類型（`OO_OP_*`） |
| `lots` | `float` | 交易量 |
| `open_price` | `float` | 開倉 / 掛單價格 |
| `stop_loss` / `take_profit` | `float` | SL / TP 價格（未設定時為 0） |
| `profit` | `float` | 目前浮動利潤 |
| `swap` / `commision` | `float` | swap / commission（注意 proto 拼寫為 `commision`） |
| `magic_number` | `int` | Expert/magic 編號 |
| `comment` | `str` | 訂單 comment |
| `open_time` / `_utc` | `datetime` | 開立時間（伺服器時間 / UTC） |
| `expiration_time` / `_utc` | `datetime` | 掛單到期時間 |

---

## 🧱 相關 enum（來自 proto）

### `EnumOpenedOrderSortType` — 輸入參數 `sort_mode`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | 依開立時間升序 |
| `SORT_BY_OPEN_TIME_DESC` | 1 | 依開立時間降序 |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | 依 ticket ID 升序 |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | 依 ticket ID 降序 |

### `OpenedOrderType` — 欄位 `order_type`

| 常數 | 值 | 含義 |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | 市價買入 |
| `OO_OP_SELL` | 1 | 市價賣出 |
| `OO_OP_BUYLIMIT` | 2 | Buy Limit（掛單） |
| `OO_OP_SELLLIMIT` | 3 | Sell Limit（掛單） |
| `OO_OP_BUYSTOP` | 4 | Buy Stop（掛單） |
| `OO_OP_SELLSTOP` | 5 | Sell Stop（掛單） |
| `OO_OP_BALANCE` | 6 | 餘額記錄（不可交易） |
| `OO_OP_CREDIT` | 7 | credit 記錄（不可交易） |

> 在 Python 中透過以下方式存取 enum 值： `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 注意事項與提示

* **市價單與掛單在同一列表中。** 透過 `order_type` 區分：`OO_OP_BUY` / `OO_OP_SELL` 是已成交的市價單；`*LIMIT` / `*STOP` 類型表示等待成交的掛單。
* **買入與賣出方向。** 買入方向包括 `OO_OP_BUY`、`OO_OP_BUYLIMIT`、`OO_OP_BUYSTOP`；奇數值（1、3、5）表示賣出方向。
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** 是帳務記錄，不是可交易訂單；彙總敞口時應跳過。
* **`profit` 是浮動利潤**，不含 `swap` / `commision`；計算實際持倉成本時應將它們計入。
* **Proto 拼寫：** 佣金欄位為 `commision`（只有一個 s），請按此名稱使用。
* **輕量替代方案：** [opened_orders_tickets](opened_orders_tickets.md) 只傳回 ticket 編號，適合快速輪詢。

---

## 🔗 使用範例

### 1）未結訂單表

列印目前所有未結訂單的清晰快照。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'商品':<8} {'Type':<10} {'Lots':>6} {'Price':>10} {'Profit':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"浮動利潤合計：{sum(o.profit for o in data.order_infos):+.2f}")
```

### 2）僅檢視本交易機器人的訂單

依 `magic_number` 篩選指定策略開立的訂單。

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}：{len(mine)} 個訂單，淨 P/L {floating:+.2f}")
    return mine
```

### 3）依商品彙總淨敞口

依商品彙總帶方向的手數，查看實際方向性敞口（僅統計市價單）。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "long" if lots > 0 else "short" if lots < 0 else "flat"
        print(f"{sym:<8} {lots:+.2f} 手（{'多' if lots > 0 else '空' if lots < 0 else '無'}）")
    return dict(net)
```

---

## ⚠️ 常見問題

* **掛單尚無利潤。** `*LIMIT` / `*STOP` 訂單還未成交，因此 `profit` 為 0；不要將其計入敞口。
* **跳過餘額/credit 記錄。** 這裡可能會出現 `OO_OP_BALANCE` / `OO_OP_CREDIT`，但它們不是交易；計算手數或敞口時應排除。
* **SL/TP 為 0 表示「未設定」**，而不是價格為零。
* **快照。** 列表反映呼叫時刻的狀態；如需即時回應變化，請使用 [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)。

---

## 🧪 測試建議

* **沒有未結訂單時。** `order_infos` 為空；表格應正常顯示零合計。
* **存在未結市價單時。** 新 ticket 會出現，且 `order_type == OO_OP_BUY` / `OO_OP_SELL`，`open_price` 數值合理。
* **Magic 篩選。** 開立兩個 magic 不同的訂單，確認 `my_orders()` 只傳回相符的訂單。

---

## 📚 另請參閱

* [未結訂單 Ticket 列表](opened_orders_tickets.md)
* [訂單歷史](orders_history.md)
* [送出訂單](../4. Trading_Operations/order_send.md)

* **傳回：** [訂單與歷史記錄 — 概覽](Orders_History.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
