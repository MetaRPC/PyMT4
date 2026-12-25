# Protobuf Inspector - 互動式型別瀏覽工具

> **用於探索 MT4 gRPC API 中 protobuf 型別、欄位、enum 與資料結構的互動式開發工具**

---

## 🏛️ 此工具的功能

Protobuf Inspector 是一個**互動式命令列工具**，協助你了解 MT4 gRPC API 的結構：

- 互動式搜尋型別、欄位與 enum
- 檢查 protobuf 訊息結構
- 依欄位探索：找出哪些型別包含指定欄位
- 依欄位型別探索：依資料型別（double、string、enum 等）尋找欄位
- 瀏覽 enum 值：查看所有可能的 enum 值
- 追蹤 enum 用法：找出指定 enum 的使用位置
- 以篩選條件瀏覽型別
- 匯出 JSON：匯出型別結構以供撰寫文件
- 統計資訊：欄位型別、enum 數量與完整指標

此工具**離線運作**，會讀取產生的 `MetaRpcMT4` protobuf 描述元，因此不需要 MT4 連線。

---

## 🏁 開始使用

### 執行 Inspector

```bash
cd examples
python main.py inspect
```

接著會看到互動式提示：

```
===========================================================
MT4 PROTOBUF TYPES INSPECTOR
===========================================================

  Discovered 193 protobuf message types
  Discovered 18 enum types

  Type 'help' to see available commands
  Type 'list' to see all types
===========================================================

>
```

---

## 🧰 可用命令

| 命令 | 說明 | 範例 |
|---------|-------------|---------|
| `list` or `ls` | 顯示所有可用的 protobuf 型別 | `list` |
| `list --request` | 僅顯示 Request 型別 | `list --request` |
| `list --reply` | 僅顯示 Reply 型別 | `list --reply` |
| `<TypeName>` | 檢查指定型別的結構 | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | 搜尋名稱包含指定文字的型別 | `search Order` |
| `field <name>` | 找出包含指定欄位的所有型別 | `field ticket` |
| `findtype <type>` | 找出指定型別的所有欄位 | `findtype double` |
| `enum <name>` | 顯示所有 enum 值 | `enum OrderSendOperationType` |
| `whereenum <name>` | 找出 enum 的使用位置 | `whereenum OpenedOrderType` |
| `export <TypeName>` | 將型別結構匯出為 JSON | `export OrderSendData` |
| `stats` | 顯示詳細統計資訊 | `stats` |
| `help` or `?` | 顯示說明訊息 | `help` |
| `exit` / `quit` / `q` | 結束 Inspector | `exit` |

---

## 實用範例

### 範例 1：檢查型別的欄位

**命令：**
```
> OpenedOrderInfo
```

**輸出：**
```
TYPE: OpenedOrderInfo
===========================================================
FIELDS (19):
-----------------------------------------------------------
  #  1 comment                        : string
  #  2 commision                      : double
  #  3 expiration_time                : Timestamp
  #  4 lots                           : double
  #  5 magic_number                   : int32
  #  6 open_price                     : double
  #  7 profit                         : double
  #  8 stop_loss                      : double
  #  9 swap                           : double
  # 10 symbol                         : string
  # 11 take_profit                    : double
  # 12 ticket                         : int32
  # 13 position_index                 : int32
  # 14 order_type                     : OpenedOrderType
  # 15 sort_index                     : int32
  # 16 open_time                      : Timestamp
  # 17 account_login                  : int64
  # 18 expiration_time_utc            : Timestamp
  # 19 open_time_utc                  : Timestamp
```

---

### 範例 2：找出包含 "ticket" 欄位的型別

**命令：**
```
> field ticket
```

**輸出：**
```
EXACT MATCH: field 'ticket' found in:
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitOrderInfo
    3. OnTradeOrderInfo
    4. OpenedOrderInfo
    5. OrderSendData
    6. TradeHistoryItemData
    7. TradeUnrealizedExtremaData
```

---

### 範例 3：查看訂單操作 enum 值

MT4 針對不同情境使用不同的訂單操作 enum。下面是用來**送出**訂單的 enum：

**命令：**
```
> enum OrderSendOperationType
```

**輸出：**
```
ENUM: OrderSendOperationType
===========================================================
  OC_OP_BUY                                = 0
  OC_OP_SELL                               = 1
  OC_OP_BUYLIMIT                           = 2
  OC_OP_SELLLIMIT                          = 3
  OC_OP_BUYSTOP                            = 4
  OC_OP_SELLSTOP                           = 5
```

下面是**未平倉／歷史**訂單回報的 enum：

**命令：**
```
> enum OpenedOrderType
```

**輸出：**
```
ENUM: OpenedOrderType
===========================================================
  OO_OP_BUY                                = 0
  OO_OP_SELL                               = 1
  OO_OP_BUYLIMIT                           = 2
  OO_OP_SELLLIMIT                          = 3
  OO_OP_BUYSTOP                            = 4
  OO_OP_SELLSTOP                           = 5
  OO_OP_BALANCE                            = 6
  OO_OP_CREDIT                             = 7
```

**注意：** 串流事件中還會使用 `SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`）。請參閱 [ENUM 使用參考](ENUMS_USAGE_REFERENCE.md)。

---

### 範例 4：找出所有與 "Order" 相關的型別

**命令：**
```
> search Order
```

**輸出：**
```
FOUND 32 TYPES MATCHING 'Order':
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitData
    3. OnOpenedOrdersProfitOrderInfo
    ...
   11. OpenedOrderInfo
   12. OpenedOrdersData
   ...
   27. OrderSendData
   28. OrderSendReply
   29. OrderSendRequest
   30. OrdersHistoryData
   31. OrdersHistoryReply
   32. OrdersHistoryRequest
```

---

### 範例 5：顯示所有可用型別

**命令：**
```
> list
```

**輸出（依類別分組）：**
```
AVAILABLE PROTOBUF TYPES (193)
-----------------------------------------------------------

[Request] (55 types):
    1. AccountSummaryRequest
    2. ConnectExRequest
    ...
   38. OrderSendRequest
   39. OrdersHistoryRequest
   ...

[Reply] (59 types):
    ...

[Data] (53 types):
    ...

[Info] (12 types):
    ...

[Other] (14 types):
    ...
```

---

### 範例 6：找出 enum 的使用位置

**命令：**
```
> whereenum OpenedOrderType
```

**輸出：**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### 範例 7：將型別匯出為 JSON

**命令：**
```
> export OrderSendData
```

**輸出：**
```json
{
  "type_name": "OrderSendData",
  "full_name": "mt4_term_api.OrderSendData",
  "fields": [
    { "number": 1, "name": "ticket",        "type": "int32",     "label": "optional" },
    { "number": 2, "name": "volume",        "type": "double",    "label": "optional" },
    { "number": 3, "name": "price",         "type": "double",    "label": "optional" },
    { "number": 4, "name": "open_time",     "type": "Timestamp", "label": "optional" },
    { "number": 5, "name": "open_time_utc", "type": "Timestamp", "label": "optional" }
  ]
}
```

---

### 範例 8：顯示統計資訊

**命令：**
```
> stats
```

**輸出：**
```
PROTOBUF INSPECTOR STATISTICS
===========================================================

Message Types: 193 total
-----------------------------------------------------------
  Request         :  55 types
  Reply           :  59 types
  Data            :  53 types
  Info            :  12 types
  Other           :  14 types

Enum Types: 18 total
-----------------------------------------------------------
  Total enum values  : 99

  Top 5 largest enums:
    EnumOpenTerminalChartWithEaChatPeriod    :  22 values
    ENUM_QUOTE_HISTORY_TIMEFRAME             :   9 values
    OpenedOrderType                          :   8 values
    EnumOrderHistorySortType                 :   6 values
    OrderSendOperationType                   :   6 values

Field Types: 108 distinct types
-----------------------------------------------------------
  Top 10 most common field types:
    string               : 217 fields
    double               : 173 fields
    timestamp            :  73 fields
    int32                :  65 fields
    error                :  45 fields
    bool                 :  42 fields
    int64                :  38 fields
    uint64               :  16 fields
    uint32               :  13 fields
    ontradeorderinfo     :   5 fields

Total Fields: 816
===========================================================
```

---

## ℹ️ 涵蓋範圍

執行 Inspector 時，涵蓋內容如下：

- **訊息型別：** 193（全部 MetaRpcMT4 gRPC 訊息型別）
- **Enum：** 18（共 99 個 enum 值）
- **欄位：** 所有型別合計 816 個
- **欄位型別：** 108 種不同的 protobuf 型別

---

## 常用 Enum

| Enum 名稱 | 說明 | 值數量 |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send` 的操作（`OC_OP_*`） | 6 |
| `OpenedOrderType` | 未平倉／歷史訂單上的操作（`OO_OP_*`，含 BALANCE/CREDIT） | 8 |
| `SUB_ORDER_OPERATION_TYPE` | 串流事件內的操作（`SUB_OP_*`） | 6 |
| `OrderCloseDeleteMode` | 平市價單或刪掛單（`OCD_*`） | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` 的排序方式 | 4 |
| `EnumOrderHistorySortType` | `orders_history` 的排序方式 | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history` 的週期 | 9 |
| `EnumAccountTradeMode` | 帳戶類型：DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | 保證金計算模式 | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 商品交易權限（來自 `symbol_params_many`） | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 串流事件群組（OrderProfit / OrderUpdate） | 2 |

各方法使用哪些 enum，請參閱 [ENUM 使用參考](ENUMS_USAGE_REFERENCE.md)。

---

## 功能

| 功能 | 說明 |
|---------|-------------|
| **不區分大小寫的搜尋** | `search Order` = `search order` |
| **欄位部分比對** | `field profit` 會找出 `profit` 與 `take_profit` |
| **型別分類** | 顯示 `[Request]`、`[Reply]`、`[Data]`、`[Info]`、`[Other]` 標籤 |
| **依類別篩選** | `list --request`、`list --reply` |
| **依欄位型別搜尋** | `findtype double` 會找出所有 double 欄位 |
| **追蹤 enum 用法** | `whereenum <name>` 顯示 enum 的使用位置 |
| **匯出 JSON** | `export <TypeName>` 輸出結構化 JSON |
| **詳細統計** | `stats` 顯示完整指標 |
| **Protobuf 欄位編號** | 顯示每個欄位的 `#N` 編號 |
| **智慧錯誤訊息** | 找不到型別時提供其他建議 |

---

## 實作細節

Protobuf Inspector 使用 Python reflection 來：

1. 在啟動時註冊所有 protobuf 型別
2. 建立記憶體索引（欄位名稱 → 型別、欄位型別 → 欄位、enum → 使用位置）
3. 提供即時搜尋與查詢
4. 連同完整中繼資料匯出為 JSON

**原始檔：** `examples/0_common/16_protobuf_inspector.py`

**掃描的模組：**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2`（串流事件）
- `mt4_term_api_connection_pb2`（連線管理）

---

## 技術說明

- **不需要 MT4 連線** — 完全離線運作，只檢查型別定義。
- **即時搜尋** — 使用記憶體索引快速查找。
- **僅供開發使用** — 不面向正式環境。
- **Python reflection** — 使用 protobuf 的 `DESCRIPTOR` API 進行內省。
- **匯出 JSON** — 可與外部文件工具搭配使用。

---

## 何時使用此工具

**適合使用 Inspector 的情況：**

- 學習 MT4 gRPC API 結構
- 除錯「找不到欄位」錯誤
- 探索可用的 protobuf 型別
- 查詢 enum 值
- 找出 API 呼叫對應的正確 request/response 型別
- 撰寫程式碼前了解訊息結構

**不適用於：**

- 檢查執行階段資料（請改用除錯器）
- 正式環境程式碼（這是開發工具）
- 測試 API 連線能力（請改用模擬連線）

---

## 快速開始流程

```bash
# 1. 啟動 Inspector
cd examples
python main.py inspect

# 2. 瀏覽可用內容
> list

# 3. 搜尋所需內容
> search Order

# 4. 檢查型別
> OpenedOrderInfo

# 5. 查看 enum 值
> enum OrderSendOperationType

# 6. 找出包含指定欄位的型別
> field ticket

# 7. 依型別尋找欄位
> findtype double

# 8. 查看 enum 用法
> whereenum OpenedOrderType

# 9. 取得詳細統計
> stats

# 10. 匯出為 JSON
> export OrderSendData
```

---

## 疑難排解

**問：找不到型別**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**答：** 這是 MT5 風格的名稱，在 MT4 中不存在。請使用 `search` 搭配部分名稱（例如 `search Order`）找出正確的 MT4 型別。

---

**問：`*Request`、`*Reply`、`*Data`、`*Info` 型別有什麼差別？**

- `*Request` — API 方法的輸入（你送出的內容）
- `*Reply` — 完整回應封裝（包住 `data` 或 `error`）
- `*Data` — Reply 內的承載資料（例如 `OrderSendData`、`AccountSummaryData`）
- `*Info` — 承載資料內的結構化紀錄（例如 `OpenedOrderInfo`、`HistoryOrderInfo`）

---

**問：哪些欄位是 double，哪些是 int32？**

```
> findtype double    # 價格、數量、損益
> findtype int32     # ticket、magic number、索引
> findtype string    # 商品、註解
```

---

## 摘要

使用 MT4 gRPC API 時，可以先用 Protobuf Inspector 來：

1. **探索**可用型別及其結構
2. **了解**訊息欄位名稱與型別
3. **除錯**欄位名稱與型別問題
4. **核對** enum 值及其用法
5. 為團隊**匯出** JSON 文件

**記住：** 隨時輸入 `help` 查看命令參考。

---

## 下一步

- 執行 `python main.py inspect` 並開始探索。
- API 文件請參閱 [MT4Account API 參考](../MT4Account/MT4Account.Master.Overview.md)。
- enum 與方法的對應關係請參閱 [ENUM 使用參考](ENUMS_USAGE_REFERENCE.md)。
- 程式碼範例請參閱 [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md)。
