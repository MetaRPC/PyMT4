# Bảng thuật ngữ PyMT4

> Các thuật ngữ và khái niệm riêng của dự án. Bảng thuật ngữ này bao quát kiến trúc PyMT4, các thành phần và thuật ngữ tự động hóa giao dịch được dùng trong toàn bộ mã nguồn.

---

## 🏗️ Thuật ngữ kiến trúc

### Kiến trúc ba lớp

Mẫu thiết kế cốt lõi của PyMT4 gồm ba cấp độ trừu tượng:

- **Lớp 1 (MT4Account):** Giao tiếp gRPC cấp thấp với terminal MT4
- **Lớp 2 (MT4Service):** Facade có kiểu dữ liệu trên MT4Account, kèm helper giao dịch tiện dụng
- **Lớp 3 (MT4Sugar):** API cấp cao với các helper một dòng và mẫu có sẵn

---

### MT4Account

**🔹 Tầng 1 - API cấp thấp**

Lớp nền tảng cung cấp quyền truy cập trực tiếp vào terminal MT4 qua giao thức gRPC.

**Đặc điểm chính:**

- Gọi gRPC thô tới terminal MT4
- Kết nối bền bỉ với khả năng tự kết nối lại (`execute_with_reconnect`)
- Làm việc với các đối tượng protobuf Request/Response
- Toàn quyền kiểm soát, nhưng độ phức tạp cao nhất
- **18 method API cốt lõi** (account, order, history, symbol/quote, giao dịch, streaming) cùng các helper kết nối và stream
- Trả về các đối tượng protobuf Data
- Quản lý phiên qua GUID của terminal (`terminalInstanceGuid`)

**Khi nào nên dùng:** Người dùng nâng cao cần kiểm soát chi tiết, tích hợp tùy chỉnh hoặc xây dựng wrapper riêng.

**Vị trí:** `package/MetaRpcMT4/mt4_account.py` (khoảng 1200 dòng)

**Tài liệu:** [Tài liệu API MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 Tầng 2 - Facade có kiểu**

Lớp trung gian cung cấp chữ ký phương thức đơn giản hơn, không cần xử lý phần mẫu protobuf.

**Đặc điểm chính:**

- Bọc toàn bộ **18 thao tác MT4Account** theo kiểu một-một (cùng tên: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- Bổ sung **helper giao dịch** tiện dụng: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` để dùng các mặc định lệnh chung
- Cung cấp lớp cấp cao qua property `service.sugar`
- Mục đích chính: lớp middleware kiến trúc làm nền cho MT4Sugar

**Khi nên dùng:** Khi xây chiến lược riêng cần nhiều quyền kiểm soát hơn Sugar nhưng ít phần mẫu hơn MT4Account.

**Vị trí:** `app/MT4Service.py` (khoảng 985 dòng)

**Tài liệu:** [Tổng quan MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 Tầng 3 - API tiện ích**

API cấp cao cho các thao tác giao dịch thường dùng.

**Đặc điểm chính:**

- Hỗ trợ async context manager (`async with MT4Sugar(service) as sugar`)
- Các helper ưu tiên pip (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- Điểm vào order thống nhất (`place_order`) với default thông minh (`set_defaults` / `with_defaults`)
- Thao tác một dòng và watcher chạy nền
- Có type hint ở mọi nơi
- **Khoảng 60 method high-level**
- **Điểm bắt đầu phù hợp nhất** cho hầu hết trường hợp

**Tính năng chính:**

- `buy_market(symbol, lots=...)` — mở lệnh thị trường bằng một dòng
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - tự động tính lot theo rủi ro
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` — mở lệnh với SL/TP theo pip
- `set_trailing_stop(ticket, distance_pips=...)` - trailing theo kiểu server-side
- `close_all(symbol=...)` - đóng hàng loạt / thoát khẩn cấp

**Khi nào nên dùng:** Phát triển nhanh, tạo prototype, viết strategy đơn giản hoặc script dùng nhanh.

**Vị trí:** `app/MT4Sugar.py` (khoảng 2230 dòng)

**Tài liệu:** [Tài liệu MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Khái niệm riêng của Python

### Mẫu Async/Await
Mô hình lập trình bất đồng bộ tích hợp sẵn của Python.

**Tất cả phương thức trong PyMT4 đều là async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Khởi tạo và kết nối
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # Phải dùng 'await' cho mọi thao tác async
    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# Chạy hàm async
asyncio.run(main())
```

**Vì sao dùng async?**

- I/O không chặn khi gọi gRPC
- Hiệu năng tốt hơn khi thực hiện nhiều thao tác
- Xử lý dữ liệu streaming hiệu quả
- Mẫu chuẩn của Python cho các thao tác mạng

**Tài liệu:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
Các vùng chứa dữ liệu có cấu trúc của Python.

**Tầng Strategy dùng preset `@dataclass`** để cấu hình rõ ràng và có kiểu:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> Dữ liệu account (`account_summary`) trả về một **protobuf object**, không phải dataclass.
> Hãy truy cập trực tiếp các field có kiểu:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**Lợi ích của dataclass:**

- Type hint giúp IDE tự động gợi ý
- Truy cập thuộc tính rõ ràng (không cần khóa dict)
- Tự động có `__repr__` và `__eq__`

---

### Async Generator
Cách Python streaming dữ liệu theo phương thức bất đồng bộ.

**Các method streaming low-level trả về async generator:**
```python
# Streaming returns an async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # Có thể thoát bất cứ lúc nào
    if some_condition:
        break

# Tự dọn dẹp khi vòng lặp kết thúc
```

**Quy tắc quan trọng:**

- Dùng `async for` để nhận dữ liệu
- Generator tự dừng khi gặp break
- Không cần dọn dẹp thủ công

**Ví dụ có timeout:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("Đã hết thời gian xử lý")
```

---

### Đọc trạng thái tài khoản
MT4Sugar **không** cung cấp balance/equity dưới dạng property. Trạng thái tài khoản lấy từ
`account_summary()` (qua Service hoặc Account), trả về một protobuf object:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

Để lấy giá theo thời gian thực, hãy dùng các helper báo giá của Sugar:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread tính theo pip
```

---

### Context Manager
Mẫu của Python giúp tự động dọn dẹp tài nguyên.

**MT4Sugar hỗ trợ `async with`:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# Dùng Sugar với context manager
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# Manual channel cleanup still recommended
await account.channel.close()
```

**Vì sao nên dùng context manager?**

- Cấu trúc code rõ ràng hơn
- Mẫu chuẩn của Python
- Giới hạn phạm vi resource usage

**Quan trọng: Dọn dẹp channel thủ công**

`account.channel` là kết nối gRPC tới terminal MT4. Gọi `await account.channel.close()` để:

- Đóng kết nối gRPC đang mở
- Giải phóng tài nguyên mạng
- Tránh rò rỉ kết nối

**Cách dùng khuyến nghị để dọn dẹp đúng cách:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # Thực hiện xử lý tại đây
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # Luôn dọn dẹp
```

---

## 📦 Khái niệm kỹ thuật

### Chuẩn hóa
Điều chỉnh tham số giao dịch theo yêu cầu của broker.

**Những gì được chuẩn hóa:**

- **Khối lượng (lot):** Được làm tròn theo bước khối lượng của broker (ví dụ: 0.01)
- **Giá:** Được làm tròn theo số chữ số/tick size của symbol (ví dụ: 5 chữ số thập phân với EURUSD)

**Trong PyMT4:** MT4Sugar cung cấp các helper rõ ràng để bạn không phải tự đoán:

```python
# Làm tròn khối lượng lot theo bước khối lượng của broker
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# Làm tròn giá theo số chữ số của symbol
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# Kích thước point / pip của symbol
point = await sugar.point("EURUSD")       # e.g. 0.00001 (5-digit broker)
pip   = await sugar.pip_size("EURUSD")    # e.g. 0.0001
```

> `buy_market` / `buy_limit` / … tự chuẩn hóa lot và giá bên trong, vì vậy chỉ cần
> chuẩn hóa thủ công khi bạn tự thực hiện các phép tính riêng.

---

### Tính lot theo rủi ro
Tính khối lượng vị thế dựa trên mức rủi ro của tài khoản thay vì lot cố định.

**Các method (MT4Sugar):**

```python
# Khối lượng lot theo % rủi ro và khoảng cách SL tính bằng pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Mở lệnh bằng khối lượng lot theo rủi ro
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# Mức rủi ro tiền tệ theo lot và khoảng cách SL
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**Trường hợp sử dụng:** Quản lý rủi ro nhất quán cho mọi giao dịch.

---

### Point và pip
**Point:** Mức biến động giá nhỏ nhất của symbol (1 tick).

**Pip:** Đơn vị truyền thống trong forex (0.0001 với hầu hết các cặp tiền).

**Mối quan hệ:**

- **5-digit brokers:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **3-digit brokers:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**Trong PyMT4:** MT4Sugar ưu tiên **pip** — hãy dùng helper để chuyển đổi thay vì tự tính:

```python
# kích thước pip / point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# Convert pips <-> absolute price delta
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### Đặt lệnh theo pip
Mở lệnh với SL/TP được biểu diễn bằng pip, cách quen thuộc với trader forex.

**Các method (MT4Sugar):**

```python
# Lệnh thị trường với SL/TP tính bằng pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Pending orders: absolute price + SL/TP in pips
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> Bạn cũng có thể truyền `sl_price=` / `tp_price=` tuyệt đối thay cho các tham số theo pip.

---

### Trailing Stop
Stop Loss động, bám theo giá khi giá di chuyển theo hướng có lợi nhuận.

**Trong PyMT4:** MT4Sugar chạy một worker trailing nền thay cho bạn:

```python
# Bắt đầu trailing: giữ SL cách giá khoảng 20 pip, cập nhật theo bước 5 pip
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# Stop trailing that ticket
await sugar.unset_trailing_stop(ticket)
```

**Trường hợp sử dụng:** Khóa lợi nhuận khi thị trường có xu hướng.

---

### Hòa vốn
Đưa Stop Loss về giá vào lệnh hoặc vượt qua giá vào lệnh để loại bỏ rủi ro.

**Các method (MT4Sugar):**
```python
# Tính giá hòa vốn từ giá vào lệnh (helper đồng bộ — không dùng await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# Tự động đưa SL về hòa vốn khi lệnh đạt đủ lợi nhuận
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# Hoặc tự di chuyển SL tới một giá tuyệt đối
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging
Mở một lệnh ngược chiều để khóa mức lãi/lỗ hiện tại.

**Cách triển khai:**
```python
# Main order
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... giá đi ngược xu hướng dự đoán ...

# Phòng hộ
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**CẢNH BÁO:** Không phải broker/quy định nào cũng cho phép hedging. Broker tại Mỹ thường không hỗ trợ.

---

### Lệnh chờ
Lệnh tự động được thực thi khi giá chạm một mức xác định.

**Các loại:**

- **BUY LIMIT:** Mua ở mức giá THẤP HƠN giá hiện tại (kỳ vọng pullback rồi tăng)
- **SELL LIMIT:** Bán ở mức giá CAO HƠN giá hiện tại (kỳ vọng tăng rồi giảm)
- **BUY STOP:** Mua ở mức giá CAO HƠN giá hiện tại (breakout tăng)
- **SELL STOP:** Sell at a price BELOW current (breakout down)

**Các method (MT4Sugar):**
```python
# Buy limit không có SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit với SL/TP tính bằng pip
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop với SL/TP tuyệt đối
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# Cancel pending orders (optionally filtered by symbol/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 Thuật ngữ gRPC và giao thức

### gRPC
Framework RPC (Remote Procedure Call) hiệu năng cao sử dụng HTTP/2.

**Trong PyMT4:**

- Lớp MT4Account gửi request gRPC tới gateway MetaRPC
- Mọi thao tác đều theo mô hình Request/Response
- Dùng async/await để các lệnh gọi không chặn chương trình

**Thiết lập kết nối:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**Tài liệu:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - định dạng tuần tự hóa dữ liệu độc lập ngôn ngữ của Google.

**Trong PyMT4:**

- Mọi phương thức MT4Account đều dùng message Request/Response của protobuf
- Được tạo trong các module `MetaRpcMT4.mt4_term_api_*_pb2`
- Tuần tự hóa nhị phân hiệu quả, cấu trúc message an toàn kiểu dữ liệu

**Ví dụ:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Giá trị ENUM nằm trong các module pb2 đã tạo
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account trả về các object Data của protobuf. MT4Service và MT4Sugar tháo gói các phần
> thường cần dùng thành kiểu Python thông thường (float, int, dict và ticket dạng int).

---

### Mã trả về và lỗi
Cách lỗi giao dịch được thể hiện trong PyMT4.

- **MT4Account** phát sinh `ApiExceptionMT4` khi server trả về lỗi và
  `ConnectExceptionMT4` nếu bạn gọi method trước khi kết nối.
- **MT4Sugar** phát sinh các lớp con của `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) kèm thông tin có cấu trúc.
- Các helper đặt lệnh trả về **ticket number** (`int`) khi thành công.

**Ví dụ:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Trade successful! Ticket: {ticket}")
except OrderRejected as e:
    print(f"Order rejected: {e}")
except ApiExceptionMT4 as e:
    print(f"Lỗi server: {e}")
```

**Tài liệu:** [Tham khảo Return Codes](RETURN_CODES_REFERENCE.md)

---

### 📡 Mẫu streaming
Các luồng dữ liệu theo thời gian thực.

**Cấp thấp (async generator trên MT4Account):**
```python
# Stream dữ liệu tick
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # Auto cleanup

# Stream event giao dịch
async for ev in account.on_trade():
    print(f"Type: {ev.type}")

# Streaming cập nhật P/L của lệnh đang mở
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**Cấp cao (watcher callback trên MT4Sugar):**
```python
# Đăng ký callback; trả về watch id
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... later ...
await sugar.unwatch(watch_id)
```

**Có timeout (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # tối đa 60 giây
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**Tài liệu:** [gRPC Stream Management](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ Thuật ngữ giao dịch

### Thuật ngữ giao dịch cơ bản

Các khái niệm giao dịch cốt lõi mà mọi trader cần hiểu trước khi làm việc với MT4.

| Thuật ngữ | Mô tả | Ví dụ / Chi tiết |
|------|-------------|-------------------|
| **Bid** | Giá broker **mua** từ bạn (bạn **bán** tại Bid) | Bid EURUSD: 1.10000 |
| **Ask** | Giá broker **bán** cho bạn (bạn **mua** tại Ask) | Ask EURUSD: 1.10002 |
| **Spread** | Chênh lệch giữa Ask và Bid (phí của broker) | Ask 1.10002 − Bid 1.10000 = spread 2 pip |
| **Long / Buy** | Mở lệnh BUY (có lãi khi giá tăng) | Mua EURUSD ở 1.10000, đóng ở 1.10050 = +50 pip |
| **Short / Sell** | Mở lệnh SELL (có lãi khi giá giảm) | Bán EURUSD ở 1.10000, đóng ở 1.09950 = +50 pip |
| **Order** | Giao dịch trên tài khoản — market hoặc pending (MT4 dùng một danh sách order duy nhất) | BUY 0.1 lot EURUSD ở 1.10000 |
| **Market Order** | Lệnh được khớp ngay theo giá hiện tại | BUY EURUSD theo giá Ask hiện tại |
| **Pending Order** | Lệnh tự động kích hoạt khi giá chạm một mức nhất định | BUY LIMIT ở 1.09950 |
| **Lot / Volume** | Khối lượng position (1 lot = 100.000 đơn vị tiền tệ cơ sở) | 0.01 lot = 1.000 đơn vị (micro lot) |
| **Stop Loss (SL)** | Mức giá tự động đóng lệnh để giới hạn khoản lỗ | SL ở 1.09950 giới hạn lỗ ở 50 pip |
| **Take Profit (TP)** | Mức giá tự động đóng lệnh để chốt lời | TP ở 1.10050 chốt 50 pip lợi nhuận |
| **Pip** | Đơn vị biến động giá tiêu chuẩn (0.0001 với phần lớn forex) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | Bước biến động giá nhỏ nhất (1 tick) | Với broker 5 chữ số: 1 pip = 10 point |
| **Leverage** | Vốn vay từ broker (ví dụ: 1:100) | Với 1:100, kiểm soát $100,000 chỉ với $1,000 margin |
| **Margin** | Khoản tiền bị khóa làm tài sản đảm bảo cho các order đang mở | 1 lot EURUSD ở 1:100 ≈ $1,000 margin |
| **Free Margin** | Số dư khả dụng để mở order mới | Equity − Margin |
| **Balance** | Tiền trong tài khoản chưa tính các order đang mở | Tiền nạp ban đầu + P/L của giao dịch đã đóng |
| **Equity** | Giá trị hiện tại của tài khoản (Balance ± P/L thả nổi) | Balance $10,000 + Floating $500 = Equity $10,500 |
| **Floating P/L** | Lãi/lỗ chưa thực hiện của các order đang mở | Order hiện đang +$50 (chưa đóng) |
| **Margin Level** | Tỷ lệ Equity trên Margin (%) | Equity $10.500 / Margin $1.000 = 1050% |
| **Margin Call** | Cảnh báo khi Margin Level giảm dưới ngưỡng | Broker cảnh báo ở mức Margin Level 100% |
| **Stop Out** | Đóng cưỡng bức khi Margin Level xuống quá thấp | Broker đóng order ở khoảng 50% Margin Level |
| **Drawdown** | Mức sụt giảm từ balance/equity đỉnh | Đỉnh $11,000 → $10,000 = drawdown $1,000 |
| **Slippage** | Chênh lệch giữa giá mong muốn và giá khớp | Yêu cầu 1.10000, khớp 1.10003 = slippage 3 point |

**Các thao tác API thường dùng:**

```python
# Prices
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# Account state
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# Các order đang mở
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# Đóng order
await sugar.close(buy_ticket)

# Modify SL/TP (absolute prices)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Mức rủi ro
Số tiền trong tài khoản mà bạn chấp nhận rủi ro nếu Stop Loss bị chạm.

**Được dùng trong:**

```python
# Khối lượng lot cho rủi ro 2% với SL 50 pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Mở lệnh bằng khối lượng lot theo rủi ro
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Giao dịch Grid
Chiến lược đặt nhiều pending order cách đều nhau quanh giá hiện tại.

**Cách hoạt động:**

1. Đặt các lệnh Buy Limit bên dưới giá hiện tại (ví dụ, cách nhau 20 pip)
2. Đặt các lệnh Sell Limit bên trên giá hiện tại (ví dụ, cách nhau 20 pip)
3. Khi giá dao động, các order được kích hoạt và đóng tại TP
4. Hoạt động tốt nhất trong thị trường đi ngang

**Cách triển khai:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit thấp hơn Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit cao hơn Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> Dự án cung cấp sẵn orchestrator `grid_dca` — xem tài liệu Strategies.

**CẢNH BÁO:** Biến động mạnh có thể kích hoạt nhiều lệnh và làm tăng mức độ rủi ro.

---

### Scalping
Chiến lược nhanh với mục tiêu lợi nhuận nhỏ (5–25 pip) và stop ngắn (10–20 pip).

**Cách triển khai:**
```python
# Scalping với SL 10 pip và TP 15 pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### News Trading (OCO Straddle)
Đặt stop order ở cả hai phía của giá trước một sự kiện tin tức lớn.

**Cách triển khai:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... sau khi một phía được kích hoạt, xóa pending order còn lại ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> Dự án cung cấp sẵn orchestrator `oco_straddle` — xem tài liệu Strategies.

**CẢNH BÁO:** Slippage khi có tin có thể khiến cả hai lệnh cùng được kích hoạt.

---

### Giới hạn volume
Các giới hạn của broker đối với kích thước order (min / max / step).

**Trong PyMT4:** `normalize_lot` đưa mọi giá trị về phạm vi và bước mà broker cho phép:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

Giá trị min/max/step gốc được lấy từ `symbol_params_many` ở tầng MT4Account nếu bạn
cần chúng một cách rõ ràng.

---

## 🔑 Thuật ngữ cấu hình

### File cài đặt
Các ví dụ đọc thông tin kết nối từ `examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` tải file này và cũng hỗ trợ hai biến môi trường
ghi đè các giá trị trong file khi được thiết lập:

```bash
MRPC_API_KEY=mrpc_live_...        # overrides api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # overrides grpc_server
```

**Tải trong Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **Không bao giờ commit thông tin xác thực thật.** `settings.json` trong repository chỉ có
> placeholder; `.terminal_id` được git-ignore.

---

## Thuật ngữ liên thành phần

### Thao tác theo lô
Thực hiện một thao tác trên nhiều order cùng lúc.

**Các method (MT4Sugar):**
```python
# Đóng tất cả order đang mở (có thể lọc tùy chọn)
await sugar.close_all()                    # everything
await sugar.close_all(symbol="EURUSD")     # by symbol
await sugar.close_all(only_profit=True)    # only profitable

# Cancel pending orders
await sugar.cancel_pendings(symbol="EURUSD")
```

**Trường hợp sử dụng:** Thoát khẩn cấp, dọn dẹp cuối phiên hoặc đặt lại chiến lược.

---

### 📝 Truy vấn lịch sử
Truy xuất các order trước đây để phân tích.

**Low-level (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**High-level (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**Trường hợp sử dụng:** Phân tích hiệu suất, nhật ký giao dịch và kiểm chứng chiến lược.

---

### Dự án học tập

Các ví dụ và helper của PyMT4 dùng cho mục đích học tập và minh họa API, KHÔNG phải hệ thống giao dịch dùng trong môi trường thực tế.

**Ảnh hưởng:**

- Nghiên cứu code và các pattern ✅
- Điều chỉnh theo nhu cầu của bạn ✅
- Kiểm thử trên tài khoản demo ✅
- Dùng làm template cho chiến lược của bạn ✅
- Không dùng nguyên trạng với tiền thật ❌
- Không kỳ vọng có hệ thống quản lý rủi ro cấp production ❌

**Hãy nhớ:** Đây là ví dụ phục vụ học tập, chưa được kiểm chứng trong môi trường production.

---

## Mẫu riêng trong Python

### error-handling
Cơ chế error-handling của Python đối với lỗi API.

**Exception kết nối / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"Kết nối thất bại: {e}")
except ApiExceptionMT4 as e:
    print(f"Lỗi API: {e}")
```

**Lỗi thao tác giao dịch (tầng Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Đã mở order: ticket {ticket}")
except OrderRejected as e:
    print(f"Order bị từ chối: {e}")
except MT4Error as e:
    print(f"Lỗi SDK: {e}")
```

---

### Type hint
Tính năng khai báo kiểu tĩnh không bắt buộc của Python, giúp IDE hỗ trợ tốt hơn.

**Toàn bộ code PyMT4 đều dùng type hint:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """Mở market order BUY. Trả về ticket number."""
    ...
```

**Lợi ích:**

- Tự động gợi ý trong IDE
- Kiểm tra kiểu tĩnh bằng mypy
- Phát hiện lỗi trước khi chạy chương trình

---

### 🧱 Enums
Các hằng số có tên dùng cho giá trị protobuf.

**Các enum của PyMT4 nằm trong những module được sinh tự động `mt4_term_api_*_pb2`:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# Order operation (used by order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# History sort mode
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Ở tầng Sugar, bạn hiếm khi phải thao tác trực tiếp với enum — chỉ cần truyền `"buy"` / `"sell"`,
> khoảng cách pip và giá; SDK sẽ ánh xạ chúng sang giá trị enum phù hợp.

**Tài liệu:** [Enums Usage Reference](ENUMS_USAGE_REFERENCE.md)

---

## Xem thêm

- **[Tham khảo API MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - tài liệu API low-level
- **[Tổng quan MT4Service](../MT4Service/MT4Service.Overview.md)** - API facade có kiểu
- **[Tham khảo MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - Sugar API high-level
- **[Quản lý stream gRPC](GRPC_STREAM_MANAGEMENT.md)** - Hướng dẫn về các subscription streaming
- **[Tham khảo Return Codes](RETURN_CODES_REFERENCE.md)** - tài liệu return code
- **[Hướng dẫn User Code Sandbox](USERCODE_SANDBOX_GUIDE.md)** - Cách viết code tùy chỉnh
- **[Dự án đầu tiên của bạn](Your_First_Project.md)** - Hướng dẫn thiết lập và bắt đầu nhanh
- **[Tham khảo cách dùng enum](ENUMS_USAGE_REFERENCE.md)** - Tất cả enum hiện có
- **[Hướng dẫn Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - Khám phá các protobuf type

---

"Giao dịch an toàn, viết code gọn gàng và luôn await đúng cách trong các hàm async."
