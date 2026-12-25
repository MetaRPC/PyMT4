# Dự án Python đầu tiên trong 10 phút

> **Bắt đầu thực hành nhanh** — Tạo dự án giao dịch hoàn chỉnh với MetaTrader 4 và PyMT4 từ đầu.

---

## Bước 0: Lấy API key

Để kết nối tới endpoint MetaRPC (`mt4.mrpc.pro:443`), hãy lấy API key:
1. Đăng ký miễn phí tại [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. Tạo API token trong trang quản lý tại [https://mrpc.pro/my](https://mrpc.pro/my).
3. Đặt token trong biến môi trường hoặc cấu hình kết nối.

---

## Bước 1: Tạo dự án

Tạo thư mục mới cho bot giao dịch:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

Cài đặt package:

```bash
pip install MetaRpcMT4
```

---

## Bước 2: Viết mã giao dịch

Tạo tệp `main.py` rồi dán toàn bộ chương trình sau vào:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ID phiên được tạo khi Connect; quá trình xác thực cũng được xử lý tự động
    account = MT4Account(
        user=12345678,            # thông tin đăng nhập MT4
        password="your_password",   # mật khẩu MT4
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # hoặc key lấy tại mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # tên máy chủ MT4 của broker
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## Bước 3: Chạy chương trình

Chạy ứng dụng:

```bash
python main.py
```

Kết quả dự kiến (giá trị tùy tài khoản):

```text
Balance: 10000.00, Equity: 10000.00
```

---

## 🚀 Bước tiếp theo

Chúc mừng! Bạn đã kết nối trực tiếp với MetaTrader 4 qua gRPC. Tiếp theo:
- Tìm hiểu **[gRPC streaming](GRPC_STREAM_MANAGEMENT.md)** để nhận tick trực tiếp.
- Xem **[Tài liệu API](../MT4Account/MT4Account.Master.Overview.md)** để biết 18 phương thức terminal cốt lõi.
- Tìm hiểu cách quản lý rủi ro cấp cao và tự chuẩn hóa trong **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**.
