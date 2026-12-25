# Hướng dẫn User Code Sandbox

## Đây là gì?

Đây là **sandbox của bạn** để viết mã giao dịch MT4 bằng Python. Kết nối đã được cấu hình sẵn — bạn chỉ cần thêm logic giao dịch của mình!

## 🏁 Bắt đầu nhanh

1. **Đã được tích hợp vào main.py**
   - Mở `examples/main.py`.
   - Mục **17** ("Your sandbox") đã sẵn sàng sử dụng

2. **Mở `examples/5_usercode/17_usercode.py`**
   - Viết mã của bạn hoặc bỏ comment các ví dụ bên trong `run_user_code(account, service, sugar)`

3. **Chạy:**
   ```bash
   cd examples
   python main.py usercode
   ```

Vậy là xong! Mã của bạn chạy trên kết nối MT4 đang hoạt động đã được thiết lập sẵn.

## Cách sử dụng

Sandbox cung cấp sẵn cho bạn ba object bên trong `run_user_code(account, service, sugar)`:

- `account` - client gRPC low-level (`MT4Account`)
- `service` - facade có kiểu (`MT4Service`)
- `sugar` - các helper high-level (`MT4Sugar`)

### Cách 1: Bỏ comment một ví dụ

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

Chỉ cần xóa `#` để kích hoạt.

### Cách 2: Viết mã của riêng bạn

```python
# =================================================================
# VIẾT MÃ CỦA BẠN Ở ĐÂY
# =================================================================

# Viết chiến lược giao dịch của bạn ở đây...

# =================================================================
```

## Các lệnh có thể dùng

```bash
# Từ thư mục examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## Những gì đã được cấu hình sẵn

+ **Kết nối** - Terminal MT4 đã kết nối qua gRPC.
+ **Cấu hình** - Được tải từ `examples/0_common/settings.json`.
+ **account** - client gRPC low-level (`MT4Account`)
+ **service** - facade có kiểu (`MT4Service`)
+ **sugar** - Sugar API high-level (`MT4Sugar`)
+ **async/await** - Tất cả phương thức đều bất đồng bộ.

## 🧩 Có thể kết hợp các lớp API không?

**Đúng vậy!** Cả ba đối tượng đều dùng cùng một kết nối:

```python
# Cấp thấp (protobuf gRPC trực tiếp)
summary = await account.account_summary()
balance_pb = summary.account_balance

# Cấp trung (MT4Service) — cùng object protobuf, qua facade
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# Cấp cao (MT4Sugar) — các helper tiện dụng
q = await sugar.last_quote("EURUSD")
```

- `account` - toàn quyền kiểm soát (gRPC protobuf)
- `service` - facade có kiểu bọc trên MT4Account
- `sugar` — dùng cho các thao tác một dòng đơn giản nhất

## Tham khảo nhanh

### Lấy thông tin tài khoản

```python
# Trạng thái tài khoản lấy từ account_summary() (object protobuf)
summary = await service.account_summary()
print(f"Balance: {summary.account_balance:.2f} {summary.account_currency}")
print(f"Equity:  {summary.account_equity:.2f}")
print(f"Free margin: {summary.account_margin_free:.2f}")
```

### Lấy giá hiện tại

```python
# API Sugar
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# API Service
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### Mở lệnh thị trường

```python
# Sugar API (lots chỉ được truyền dưới dạng keyword)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Đã mở lệnh: #{ticket}")
except Exception as e:
    print(f"Gửi lệnh thất bại: {e}")

# Đặt SL/TP theo pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Khối lượng lot theo rủi ro (2% với SL 50 pip)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Đặt lệnh chờ

```python
# BUY LIMIT với giá cụ thể và SL/TP tính theo pip
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# BUY STOP với giá cụ thể
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit với giá SL/TP tuyệt đối
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### Liệt kê order đang mở

```python
# Sugar API - trả về danh sách dict
orders = await sugar.find_orders(symbol="EURUSD")
print(f"Open orders: {len(orders)}")
for o in orders:
    print(o)

# Service API - protobuf low-level
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, profit: {o.profit:.2f}")
```

### Đóng order

```python
# Đóng order cụ thể (market) hoặc xóa pending order
await sugar.close(ticket)

# Đóng tất cả order của một symbol
await sugar.close_all(symbol="EURUSD")

# Đóng tất cả order (mọi symbol)
await sugar.close_all()

# Chỉ hủy pending order
await sugar.cancel_pendings(symbol="EURUSD")
```

### Modify order

```python
# Sửa SL/TP bằng giá tuyệt đối
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# Sửa SL/TP theo pip tính từ giá vào lệnh
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Calculate lot size

```python
# Khối lượng lot theo rủi ro
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"Lots for 2% risk with 20-pip SL: {lots:.2f}")

# Sau đó sử dụng khối lượng này
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ Error-handling

PyMT4 trả lỗi dưới dạng **exception của Python** (không có
`returned_code` để poll). Các helper order trả về **ticket number** khi thành công.

- `MT4Account` phát sinh `ApiExceptionMT4` khi server lỗi và `ConnectExceptionMT4`
  nếu bạn gọi method trước khi kết nối.
- `MT4Sugar` phát sinh các lớp con của `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### Recommended pattern

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] Order opened: #{ticket}")
except OrderRejected as e:
    print(f"[X] Order rejected: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] Lỗi: {e}")
```

## 📝 Tài liệu

- [Tham khảo API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API low-level (18 method cốt lõi)
- [Tổng quan MT4Service](../MT4Service/MT4Service.Overview.md) - facade có kiểu + helper giao dịch
- [Tham khảo MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - Sugar API high-level (~60 method)
- [Tham khảo cách dùng ENUM](ENUMS_USAGE_REFERENCE.md) - Tập hợp mọi ENUM tại một nơi
- [Tham khảo Return Codes](RETURN_CODES_REFERENCE.md) - error / return code

## 🔑 Cấu hình

### settings.json

Chỉnh sửa `examples/0_common/settings.json`:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### Environment overrides

`examples/0_common/demo_helpers.py` cho phép hai biến môi trường ghi đè file khi được
thiết lập (tiện cho CI hoặc đổi server mà không phải sửa JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## Mẹo

1. **Bắt đầu đơn giản** - Bỏ comment từng ví dụ một.
2. **Dùng Sugar API** - `buy_market(..., sl_pips=, tp_pips=)` và `calc_lot_by_risk()` dễ dùng hơn call low-level
3. **Xử lý exception** - bọc call giao dịch trong `try/except`
4. **Kiểm thử trên demo** - trước tiên hãy bảo đảm bạn đang dùng tài khoản demo
5. **Đọc tài liệu** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) giải thích các error code
6. **Dùng async/await** - Tất cả phương thức đều bất đồng bộ.
7. **Type hint** - tận dụng tính năng gợi ý của IDE
8. **Kiểm tra ví dụ** - thư mục `examples/` có đầy đủ ví dụ đang hoạt động

## Lỗi thường gặp

[X] **Quên dùng await**
```python
q = sugar.last_quote("EURUSD")  # ĐỪNG quên await!
```

[+] **Luôn dùng await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **Truyền lots theo vị trí**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots chỉ được truyền bằng keyword!
```

[+] **Truyền lots dưới dạng keyword**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **Không xử lý exception**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # không có try/except!
```

[+] **Luôn xử lý exception**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Đã mở lệnh: #{ticket}")
except Exception as e:
    print(f"Lỗi: {e}")
```

## Nhận trợ giúp

- **Protobuf type**: xem thư mục `package/MetaRpcMT4/` để tìm toàn bộ định nghĩa protobuf
- **Mã lỗi**: Xem [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md).
- **Ví dụ**: xem thư mục `examples/` để tìm code đang hoạt động
- **Tài liệu API**: xem phần Tham khảo API

## Ví dụ: Hàm sandbox hoàn chỉnh

Đoạn này mô phỏng `run_user_code(account, service, sugar)` thực tế trong
`examples/5_usercode/17_usercode.py` — kết nối đã được thực hiện sẵn, bạn chỉ cần
thêm logic:

```python
async def run_user_code(account, service, sugar):
    """Sandbox của bạn. `account`, `service`, `sugar` đã kết nối và sẵn sàng."""

    # Trạng thái tài khoản
    try:
        summary = await service.account_summary()
        print(f"Balance: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"Lỗi khi lấy số dư: {e}")
        return

    # Khối lượng lot theo rủi ro (1% với SL 50 pip)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"Lỗi khối lượng lot: {e}")
        return

    # Mở market order với SL/TP tính bằng pip
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] Đã mở order: #{ticket} với {lots:.2f} lot")
    except Exception as e:
        print(f"Lỗi khi gửi lệnh: {e}")
        return

    print("Đã chạy xong chiến lược!")
```

**Chúc bạn giao dịch thuận lợi!**
