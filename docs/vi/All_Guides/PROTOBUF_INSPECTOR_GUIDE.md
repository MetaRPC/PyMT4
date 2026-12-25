# Protobuf Inspector - Công cụ khám phá kiểu dữ liệu tương tác

> **Tiện ích tương tác dành cho developer để khám phá các kiểu protobuf, field, enum và cấu trúc dữ liệu của MT4 gRPC API**

---

## 🏛️ Công cụ này làm gì

Protobuf Inspector là **công cụ dòng lệnh tương tác** giúp bạn khám phá cấu trúc của MT4 gRPC API:

- Tìm kiếm tương tác các kiểu, field và enum
- Kiểm tra cấu trúc message protobuf
- Khám phá theo field - tìm những type chứa một field cụ thể
- Tìm kiếm kiểu field - tìm field theo kiểu dữ liệu (double, string, enum, v.v.)
- Khám phá giá trị enum - xem mọi giá trị enum có thể có
- Theo dõi cách dùng enum — tìm nơi sử dụng một enum cụ thể
- Duyệt kiểu dữ liệu bằng bộ lọc
- Xuất JSON - xuất cấu trúc kiểu để đưa vào tài liệu
- Thống kê - kiểu field, số lượng enum và các chỉ số tổng hợp

Tiện ích hoạt động **offline** — đọc descriptor protobuf đã tạo của `MetaRpcMT4`, nên không cần kết nối MT4.

---

## 🏁 Bắt đầu

### Chạy Inspector

```bash
cd examples
python main.py inspect
```

Bạn sẽ thấy lời nhắc tương tác như sau:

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

## 🧰 Các lệnh có sẵn

| Lệnh | Mô tả | Ví dụ |
|---------|-------------|---------|
| `list` hoặc `ls` | Show all available protobuf types | `list` |
| `list --request` | Chỉ hiển thị type Request | `list --request` |
| `list --reply` | Chỉ hiển thị type Reply | `list --reply` |
| `<TypeName>` | Inspect a specific type structure | `OpenedOrderInfo` |
| `search <text>` hoặc `find <text>` | Tìm các kiểu có chứa nội dung chỉ định | `search Order` |
| `field <name>` | Tìm tất cả type có field cụ thể | `field ticket` |
| `findtype <type>` | Tìm tất cả field thuộc type cụ thể | `findtype double` |
| `enum <name>` | Show all enum values | `enum OrderSendOperationType` |
| `whereenum <name>` | Tìm nơi một enum được sử dụng | `whereenum OpenedOrderType` |
| `export <TypeName>` | Xuất cấu trúc kiểu dữ liệu ra JSON | `export OrderSendData` |
| `stats` | Hiển thị thống kê chi tiết | `stats` |
| `help` hoặc `?` | Show help message | `help` |
| `exit` / `quit` / `q` | Thoát inspector | `exit` |

---

## Ví dụ thực tế

### Example 1: Inspect a type's fields

**Lệnh:**
```
> OpenedOrderInfo
```

**Kết quả:**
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

### Ví dụ 2: Tìm type có field "ticket"

**Lệnh:**
```
> field ticket
```

**Kết quả:**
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

### Example 3: See order operation enum values

MT4 có các enum thao tác lệnh riêng cho từng ngữ cảnh. Enum dùng để
**send** an order:

**Lệnh:**
```
> enum OrderSendOperationType
```

**Kết quả:**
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

Enum được trả về cho lệnh **đang mở / trong lịch sử**:

**Lệnh:**
```
> enum OpenedOrderType
```

**Kết quả:**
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

**Lưu ý:** Còn có `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) được dùng trong các sự kiện streaming.
Xem [Tham khảo cách dùng ENUM](ENUMS_USAGE_REFERENCE.md).

---

### Ví dụ 4: Tìm tất cả kiểu liên quan đến "Order"

**Lệnh:**
```
> search Order
```

**Kết quả:**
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

### Ví dụ 5: Hiển thị các type hiện có

**Lệnh:**
```
> list
```

**Kết quả (được nhóm theo danh mục):**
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

### Ví dụ 6: Tìm nơi một enum được sử dụng

**Lệnh:**
```
> whereenum OpenedOrderType
```

**Kết quả:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### Ví dụ 7: Xuất một kiểu dữ liệu ra JSON

**Lệnh:**
```
> export OrderSendData
```

**Kết quả:**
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

### Example 8: Show statistics

**Lệnh:**
```
> stats
```

**Kết quả:**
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

## ℹ️ Coverage

Khi chạy inspector, công cụ bao quát:

- **Message type:** 193 (toàn bộ message type gRPC của MetaRpcMT4)
- **Enums:** 18 (99 enum values total)
- **Field:** 816 trên tất cả type
- **Kiểu field:** 108 protobuf type khác nhau

---

## Các enum thường dùng

| Enum Name | Description | Values |
|-----------|-------------|--------|
| `OrderSendOperationType` | Thao tác của `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | Thao tác trên lệnh đang mở / lịch sử (`OO_OP_*`, gồm BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | Thao tác bên trong sự kiện streaming (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | Đóng market hoặc xóa pending (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | Chế độ sắp xếp cho `opened_orders` | 4 |
| `EnumOrderHistorySortType` | Chế độ sắp xếp cho `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | Timeframe cho `quote_history` | 9 |
| `EnumAccountTradeMode` | Loại account: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | Chế độ tính margin | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | Quyền giao dịch của symbol (từ `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Nhóm sự kiện streaming (OrderProfit / OrderUpdate) | 2 |

Xem [Tham khảo cách dùng ENUM](ENUMS_USAGE_REFERENCE.md) để biết method nào dùng enum nào.

---

## Tính năng

| Tính năng | Mô tả |
|---------|-------------|
| **Tìm kiếm không phân biệt chữ hoa/thường** | `search Order` = `search order` |
| **Khớp field một phần** | `field profit` tìm thấy `profit` và `take_profit` |
| **Phân loại type** | Hiển thị các tag `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **Category filtering** | `list --request`, `list --reply` |
| **Tìm kiếm theo type của field** | `findtype double` tìm tất cả field có kiểu double |
| **Theo dõi cách dùng enum** | `whereenum <name>` hiển thị nơi enum được sử dụng |
| **Xuất JSON** | `export <TypeName>` xuất JSON có cấu trúc |
| **Thống kê chi tiết** | `stats` hiển thị các số liệu thống kê đầy đủ |
| **Số thứ tự field trong protobuf** | Hiển thị số `#N` cho từng field |
| **Thông báo lỗi thông minh** | Gợi ý lựa chọn thay thế khi không tìm thấy type |

---

## Chi tiết triển khai

Protobuf Inspector dùng reflection của Python để:

1. Đăng ký mọi protobuf type khi khởi động
2. Xây dựng index trong bộ nhớ (tên field → type, kiểu field → field, enum → nơi dùng)
3. Cung cấp khả năng tìm kiếm và tra cứu tức thì
4. Xuất JSON kèm metadata đầy đủ

**Tệp nguồn:** `examples/0_common/16_protobuf_inspector.py`

**Các module đã quét:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (streaming events)
- `mt4_term_api_connection_pb2` (quản lý kết nối)

---

## Ghi chú kỹ thuật

- **Không cần kết nối MT4** — hoạt động hoàn toàn offline và chỉ kiểm tra định nghĩa type.
- **Tìm kiếm tức thì** — index trong bộ nhớ cho việc tra cứu nhanh.
- **Chỉ dùng khi phát triển** — không dành cho môi trường production.
- **Reflection Python** — dùng API protobuf `DESCRIPTOR` để introspect.
- **Xuất JSON** — tương thích với các công cụ tài liệu bên ngoài.

---

## Khi nào nên dùng công cụ này

**Hãy dùng inspector khi cần:**

- Tìm hiểu cấu trúc API MT4 gRPC
- Gỡ lỗi "field not found"
- Khám phá các protobuf type hiện có
- Tra cứu giá trị enum
- Tìm đúng request/response type cho một API call
- Hiểu cấu trúc message trước khi viết code

**Không nên dùng cho:**

- Kiểm tra dữ liệu runtime (hãy dùng debugger thay thế)
- Viết code production (đây là công cụ phát triển)
- Kiểm thử kết nối API (hãy dùng kết nối demo thay thế)

---

## Quy trình bắt đầu nhanh

```bash
# 1. Khởi chạy inspector
cd examples
python main.py inspect

# 2. Xem các mục hiện có
> list

# 3. Tìm nội dung cần thiết
> search Order

# 4. Kiểm tra một type
> OpenedOrderInfo

# 5. Xem các giá trị enum
> enum OrderSendOperationType

# 6. Find which types hold a field
> field ticket

# 7. Tìm field theo type
> findtype double

# 8. Kiểm tra nơi dùng enum
> whereenum OpenedOrderType

# 9. Xem thống kê chi tiết
> stats

# 10. Xuất sang JSON
> export OrderSendData
```

---

## Khắc phục sự cố

**Hỏi: Không tìm thấy type**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**A:** Đó là tên theo kiểu MT5 và không tồn tại trong MT4. Dùng `search` với một phần
tên (ví dụ `search Order`) để tìm kiểu MT4 phù hợp.

---

**Q: Các kiểu `*Request`, `*Reply`, `*Data`, `*Info` khác nhau thế nào?**

- `*Request` — dữ liệu đầu vào của phương thức API (thứ bạn gửi)
- `*Reply` — envelope response đầy đủ (bọc `data` hoặc `error`)
- `*Data` — payload bên trong reply (ví dụ `OrderSendData`, `AccountSummaryData`)
- `*Info` — bản ghi có cấu trúc bên trong payload (ví dụ `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**Q: Field nào là double và field nào là int32?**

```
> findtype double    # prices, volumes, profits
> findtype int32     # tickets, magic numbers, indices
> findtype string    # symbols, comments
```

---

## Tóm tắt

Protobuf Inspector là điểm bắt đầu hữu ích khi làm việc với MT4 gRPC API. Hãy dùng nó để:

1. **Khám phá** các type hiện có và cấu trúc của chúng
2. **Tìm hiểu** tên và kiểu của field trong message
3. **Gỡ lỗi** vấn đề về tên field và type
4. **Xác minh** giá trị và cách dùng enum
5. **Xuất** tài liệu JSON cho nhóm của bạn

**Ghi nhớ:** nhập `help` bất cứ lúc nào để xem danh sách lệnh.

---

## Bước tiếp theo

- Chạy `python main.py inspect` và khám phá.
- Xem [Tham khảo API MT4Account](../MT4Account/MT4Account.Master.Overview.md) để đọc tài liệu API.
- Xem [Tham khảo cách dùng ENUM](ENUMS_USAGE_REFERENCE.md) để biết ánh xạ enum-to-method.
- Xem [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md) để xem ví dụ code.
