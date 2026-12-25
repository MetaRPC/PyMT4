# Phương thức đồng bộ và bất đồng bộ — Khi nào nên dùng (Python)

> Tìm hiểu mô hình thực thi của PyMT4: thư viện ưu tiên **async** và cách chạy từ script, notebook hoặc bot.

---

## 🎯 Tóm tắt nhanh

**PyMT4 hoàn toàn bất đồng bộ.** Mọi phương thức mạng của `MT4Account`,
`MT4Service` và `MT4Sugar` đều là `async def` và phải được `await` bên trong
event loop của asyncio. Không có **wrapper mạng đồng bộ dạng blocking** — chỉ có
helper cục bộ không async (chẳng hạn setter cấu hình `set_defaults` và
phép tính thuần túy như `breakeven_price`).

Vì vậy, "sync và async" trong PyMT4 thực chất xoay quanh hai câu hỏi thực tế:

1. **Chạy event loop như thế nào?** — dùng `asyncio.run(...)` trong script, hoặc `await` trực tiếp
   trong notebook (Jupyter/IPython đã chạy sẵn event loop).
2. **Tuần tự hay đồng thời?** — các call `await` thông thường chạy lần lượt;
   `asyncio.gather` và stream `async for` cho phép xử lý đồng thời.

---

## 🧭 Chọn mô hình phù hợp

| Khía cạnh | `await` tuần tự | Đồng thời (`gather` / streaming) |
|--------|--------------------|-----------------------------------|
| **Chặn thread** | Không blocking (`await` nhường event loop) | Không blocking |
| **Thông lượng** | Mỗi lần một thao tác | Nhiều thao tác / event đang được xử lý |
| **Dữ liệu thời gian thực** | ⚠️ Không lý tưởng cho stream liên tục | ✅ Rất phù hợp cho stream tick và giao dịch |
| **Độ đơn giản** | Đơn giản nhất, dễ đọc theo tuyến tính | Cần chú ý thứ tự và cancellation |
| **Dùng cho** | Script, notebook, tác vụ một lần | Bot, giao dịch nhiều symbol, service |

---

## ▶️ Chạy từ script

Dùng `asyncio.run()` để khởi động event loop, sau đó dùng `await` bên trong:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 Chạy từ notebook (Jupyter / IPython)

Notebook đã chạy sẵn event loop, vì vậy bạn dùng `await` trực tiếp — **không** gọi
`asyncio.run()` (sẽ lỗi vì "event loop is already running"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 Các mô hình chạy đồng thời

### 1. Market data streaming

Tick đến liên tục. Hãy tiêu thụ chúng bằng `async for` để vòng lặp không bị chặn:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

Xem [Quản lý stream gRPC](GRPC_STREAM_MANAGEMENT.md) để biết cách cancellation và dọn dẹp.

### 2. Request đồng thời trên nhiều symbol

Chạy các call độc lập đồng thời bằng `asyncio.gather` thay vì await từng call một:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 Tóm tắt

- Mọi thao tác truy cập mạng đều là `async` — luôn `await` chúng.
- Trong **script**, bọc code trong `async def` và khởi chạy bằng `asyncio.run()`.
- Trong **notebook**, dùng `await` trực tiếp (event loop đã tồn tại).
- Dùng `asyncio.gather` và `async for` khi cần chạy đồng thời hoặc nhận stream trực tiếp.
