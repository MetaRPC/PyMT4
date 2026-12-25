# MT4Sugar — Tổng quan chính

> **API cấp cao**: helper một dòng, SL/TP theo pip, tính khối lượng theo rủi ro, trailing stop, watcher và waiter. Đây là điểm bắt đầu phù hợp cho hầu hết chiến lược.

`MT4Sugar` là **Lớp 3**. Nó nằm trên [`MT4Service`](../MT4Service/MT4Service.Overview.md) và biến các thao tác thô thành helper một dòng dễ dùng — bạn truyền symbol, lot, pip và giá; Sugar xử lý chuẩn hóa, ánh xạ enum và phần kết nối bên dưới.

```
MT4Sugar    (HIGH)   helper một dòng, tính lot theo rủi ro, trailing, watcher  ← bạn đang ở đây
MT4Service  (MID)    facade dễ dùng trên MT4Account
MT4Account  (LOW)    gRPC / protobuf thô
```

Lấy một instance từ service đã kết nối:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← the high-level API

    # one-liners:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` cũng hỗ trợ `async with` để giới hạn phạm vi sử dụng.

---

## 🚦 Nhóm phương thức

* **[1. Kết nối và mặc định](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. Giá và báo giá](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. Tính toán symbol và chuẩn hóa](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. Tính khối lượng theo rủi ro](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. Vào lệnh](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. Quản lý lệnh](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing và hòa vốn](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Watcher và waiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. Thông tin lệnh và mức phơi nhiễm](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 Quy ước

* **Dùng pip, không dùng point.** SL/TP và khoảng cách đều tính bằng **pip** (`sl_pips`, `tp_pips`, `distance_pips`); Sugar chuyển chúng thành giá dựa trên kích thước pip của symbol.
* **Lots chỉ truyền bằng keyword** trong các phương thức vào lệnh (`buy_market("EURUSD", lots=0.01)`).
* **Chuẩn hóa được thực hiện tự động.** Lot được làm tròn theo bước volume và giá theo số chữ số của symbol.
* **Mặc định.** `set_defaults(...)` đặt symbol/magic/deviation/risk mặc định dùng lại giữa các lần gọi; `with_defaults(...)` là ghi đè trong một phạm vi.
* **Lỗi** phát sinh các lớp con của `MT4Error` (`OrderRejected`, `ModifyRejected`, …) — xem [Tài liệu mã trả về](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## See Also

* [MT4Service — Overview](../MT4Service/MT4Service.Overview.md)
* [MT4Account — Tổng quan chính](../MT4Account/MT4Account.Master.Overview.md)
* [Return Codes Reference](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC Stream Management](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
