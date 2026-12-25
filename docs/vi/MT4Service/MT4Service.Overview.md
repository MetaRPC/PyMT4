# MT4Service — Tổng quan

> **Facade cấp trung**: cung cấp các thao tác giống `MT4Account`, nhưng có chữ ký Python dễ dùng hơn và kết quả đã được tháo gói.

`MT4Service` là **Lớp 2**. Nó bọc một [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) đã kết nối và:

* nhận **enum dạng chuỗi** (`timeframe="H1"`, `sort="open_desc"`) thay cho hằng số protobuf,
* **tháo gói** container protobuf thành các list Python thông thường,
* nhận **tên keyword dễ dùng** (`side`, `lots`, `sl`, `tp`, `magic`) rồi ánh xạ sang request thô,
* tự điền **giá trị mặc định hợp lý** (ví dụ khoảng thời gian lịch sử cho `quote_history`).

Các helper một dòng và tính khối lượng theo rủi ro nằm ở lớp trên là [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (truy cập qua `service.sugar`).

```
MT4Sugar    (HIGH)   one-liners, risk sizing, watchers
MT4Service  (MID)    facade dễ dùng  ← bạn đang ở đây
MT4Account  (LOW)    raw gRPC / protobuf
```

---

## 🚦 Nhóm phương thức

Mỗi nhóm được mô tả trong một trang riêng; hãy mở các liên kết tương ứng.

* **[1. Thông tin tài khoản](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Lệnh và lịch sử](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Symbol và báo giá](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. Thao tác giao dịch](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** các helper `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Phương thức streaming](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 Kết nối và vòng đời

`MT4Service` bọc một `MT4Account`; bạn có thể kết nối thông qua một trong hai đối tượng.

| Method | Description |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | Connect via broker server name. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | Kết nối tới host/port của terminal. |
| `reconnect()` | Thiết lập lại phiên. |
| `disconnect(delete=False)` | Giải phóng phiên. |
| `get_headers()` | Current gRPC metadata headers. |

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    s = await service.account_summary()
    print(s.account_balance, s.account_equity)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧩 Property `sugar`

`service.sugar` trả về một [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) đã liên kết với service này — đây là API cấp cao:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ Trade helpers — `MT4ServiceTrade`

Các helper đặt lệnh tiện dụng nằm trong lớp đi kèm `MT4ServiceTrade`, được xây dựng trên `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="my bot")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

Các helper được mô tả trong [4. Thao tác giao dịch](./4.%20Trading_Operations.md).

---

## See Also

* [MT4Account — Tổng quan chính](../MT4Account/MT4Account.Master.Overview.md)
* [Tài liệu MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Return Codes Reference](../All_Guides/RETURN_CODES_REFERENCE.md)
