# Tài liệu tham khảo cách dùng ENUM — MT4Account (Python)

> Bảng tra cứu ENUM được dùng trong mọi phương thức cấp thấp của MT4Account.
> Tên phương thức, tên enum và số lượng giá trị dưới đây được lấy trực tiếp từ
> `MetaRpcMT4` định nghĩa protobuf.

---

## ✅ Thống kê tổng quan

| Nhóm phương thức | Có ENUM | Tổng số | Tỷ lệ |
|--------------|------------|-------|------------|
| **Thông tin tài khoản** | 1 | 1 | 100% |
| **Lệnh và lịch sử** | 2 | 3 | 67% |
| **Symbol và báo giá** | 2 | 6 | 33% |
| **Thao tác giao dịch** | 2 | 4 | 50% |
| **Phương thức streaming** | 2 | 4 | 50% |
| **TOTAL** | **9** | **18** | **50%** |

> MT4 chỉ có một danh sách lệnh (không tách thành vị thế/giao dịch như MT5) và
> không có Depth-of-Market, phương thức `order_check` hay `order_calc_*` — các tính năng này chỉ có trong MT5.

---

## 👤 1. Thông tin tài khoản (1 phương thức)

### 1/1 phương thức dùng ENUM (100%)

| Phương thức | Số ENUM | Mô tả | ENUM đầu vào | ENUM đầu ra |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[In: 0, Out: 2]**<br>Total: 2 ENUMs | Lấy toàn bộ dữ liệu tài khoản chỉ bằng một lần gọi (KHUYẾN NGHỊ) | - | `EnumAccountTradeMode` (3 values) - Loại tài khoản: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 values) - Chế độ tính margin |

---

## 📋 2. Lệnh và lịch sử (3 phương thức)

### 2/3 phương thức dùng ENUM (67%)

| Phương thức | Số ENUM | Mô tả | ENUM đầu vào | ENUM đầu ra |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[In: 1, Out: 1]**<br>Total: 2 ENUMs | Lấy tất cả lệnh đang mở (lệnh thị trường và lệnh chờ) | `EnumOpenedOrderSortType` (4 values) - Chế độ sắp xếp | `OpenedOrderType` (8 values) - Loại thao tác lệnh: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Chỉ lấy số ticket (dữ liệu gọn nhẹ) | - | - |
| **orders_history** | **[In: 1, Out: 1]**<br>Total: 2 ENUMs | Lấy lịch sử lệnh đã đóng theo từng trang | `EnumOrderHistorySortType` (6 values) - Chế độ sắp xếp | `OpenedOrderType` (8 values) - Order operation type |

---

## 📊 3. Symbol và báo giá (6 phương thức)

### 2/6 phương thức dùng ENUM (33%)

| Phương thức | Số ENUM | Mô tả | ENUM đầu vào | ENUM đầu ra |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Liệt kê tất cả symbol khả dụng trên tài khoản | - | - |
| **quote** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Lấy báo giá của một symbol (Bid/Ask) | - | - |
| **quote_many** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Lấy báo giá của nhiều symbol cùng lúc | - | - |
| **quote_history** | **[In: 1, Out: 0]**<br>Total: 1 ENUM (9 values) | Lấy lịch sử nến OHLC của một symbol | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 values) - Khung thời gian: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[In: 0, Out: 3]**<br>Total: 3 ENUMs | Lấy thông số chi tiết của nhiều symbol | - | **3 ENUM trong SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 giá trị) — Chế độ tính margin<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 giá trị) — Quyền giao dịch<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 giá trị) — Chế độ khớp lệnh |
| **tick_value_with_size** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Lấy giá trị tick / kích thước tick / kích thước hợp đồng | - | - |

---

## 💰 4. Thao tác giao dịch (4 phương thức)

### 2/4 phương thức dùng ENUM (50%)

| Phương thức | Số ENUM | Mô tả | ENUM đầu vào | ENUM đầu ra |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[In: 1, Out: 0]**<br>Total: 1 ENUM (6 values) | Gửi lệnh thị trường hoặc lệnh chờ | `OrderSendOperationType` (6 values) - Operation: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Sửa SL/TP/giá của lệnh hiện có | - | - |
| **order_close_delete** | **[In: 0, Out: 1]**<br>Total: 1 ENUM (2 values) | Đóng lệnh thị trường hoặc xóa lệnh chờ | - | `OrderCloseDeleteMode` (2 values): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Đóng lệnh bằng lệnh ngược chiều | - | - |

---

## 📡 5. Phương thức streaming (4 phương thức)

### 2/4 phương thức dùng ENUM (50%)

| Phương thức | Số ENUM | Mô tả | ENUM đầu vào | ENUM đầu ra |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Nhận dữ liệu tick (cập nhật Bid/Ask) | - | - |
| **on_trade** | **[In: 0, Out: 2]**<br>Total: 2 ENUMs | Nhận sự kiện giao dịch (lệnh mới/được cập nhật) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 values) - Nhóm sự kiện: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 values) - Thao tác lệnh trong dữ liệu sự kiện |
| **on_opened_orders_tickets** | **[In: 0, Out: 0]**<br>Total: 0 ENUMs | Nhận cập nhật danh sách ticket | - | - |
| **on_opened_orders_profit** | **[In: 0, Out: 2]**<br>Total: 2 ENUMs | Nhận cập nhật P/L của lệnh đang mở | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 values) - Event group<br>`SUB_ORDER_OPERATION_TYPE` (6 values) - Thao tác lệnh trong dữ liệu |

---

## 🗂 Tổng quan các kiểu ENUM

| ENUM | Số giá trị | Module | Được dùng bởi |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (in) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (in) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (out) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (out) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (in) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (out) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (in) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |

---

## Lưu ý quan trọng

### Truy cập ENUM trong Python

Trong Python, truy cập ENUM qua các module protobuf `mt4_term_api_*`:

**Đúng:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Using an ENUM value
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**Sai:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### Trường hợp đặc biệt

**1. Enum thao tác lệnh có ba kiểu riêng.**
`OrderSendOperationType` (`OC_OP_*`, dùng để *gửi* lệnh), `OpenedOrderType`
(`OO_OP_*`, kiểu được trả về cho lệnh đang mở/lịch sử) và
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, dùng trong sự kiện streaming) mô tả
cùng sáu thao tác nhưng là các kiểu enum khác nhau — không được nhầm tên giá trị của chúng.
`OpenedOrderType` có thêm hai giá trị không dùng để giao dịch, `OO_OP_BALANCE` và
`OO_OP_CREDIT`, dùng cho bản ghi lịch sử balance/credit.

**2. Mã trả về không phải ENUM.**
Mã trả về/lỗi của thao tác giao dịch là số nguyên thông thường, không phải enum có kiểu. Xem
[Tham khảo Return Codes](RETURN_CODES_REFERENCE.md).

---

## Xem thêm

- [MT4Account — Tham khảo API](../MT4Account/MT4Account.Master.Overview.md)
- [Tham khảo Return Codes](RETURN_CODES_REFERENCE.md)
- [Bắt đầu](GETTING_STARTED.md)
