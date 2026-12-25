# Bắt đầu với PyMT4

> **Thiết lập nhanh và tổng quan** — Bắt đầu tự động hóa giao dịch bằng PyMT4 (Python cho MetaTrader 4) chỉ trong vài phút.

---

## 🎯 PyMT4 là gì?

**PyMT4** là thư viện Python an toàn kiểu dữ liệu, cấp độ sản xuất, dùng để tương tác với các terminal **MetaTrader 4** qua **gRPC** hiệu năng cao. Thư viện loại bỏ các lớp bọc DLL C++ phức tạp và cung cấp khả năng giao dịch trực tiếp, đáng tin cậy bằng mã chương trình.

### 🌟 Ưu điểm chính
- **Thông lượng cao**: gRPC streaming gốc truyền dữ liệu tick giá và thực thi giao dịch với độ trễ dưới một mili giây.
- **Kiến trúc ba lớp**: gRPC cấp thấp (`MT4Account`), các phương thức wrapper có kiểu dữ liệu (`MT4Service`) và lớp tiện ích cấp cao (`MT4Sugar`).
- **Kết nối bền bỉ**: tự động kết nối lại, tăng dần thời gian chờ giữa các lần thử và tự khôi phục kênh kết nối.
- **Sẵn sàng cho môi trường production**: đã được xác minh trên tài khoản tổ chức, hệ thống quỹ phòng hộ và bot giao dịch cá nhân tự động.

---

## 📦 Cài đặt

Cài PyMT4 bằng trình quản lý gói Python thông thường:

```bash
pip install MetaRpcMT4
```

---

## 🔑 API key và xác thực

Để kết nối tới endpoint production của MetaRPC (`mt4.mrpc.pro:443`), bạn cần có API key:

1. **Đăng ký**: tạo tài khoản miễn phí tại [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. **Tạo API key**: trong bảng điều khiển MetaRPC Portal tại [https://mrpc.pro/my](https://mrpc.pro/my), mở **API Keys**, sau đó tạo và sao chép token cá nhân.
3. **Thiết lập kết nối**: truyền API key/token cùng địa chỉ máy chủ (`mt4.mrpc.pro:443`) trong cấu hình kết nối.

---

## 🆔 ID tài khoản và xác thực tự động

Endpoint MetaRPC yêu cầu xác thực và quản lý phiên:
1. **`APIKey`**: token xác thực cá nhân lấy tại [https://mrpc.pro/my](https://mrpc.pro/my) (sau khi đăng ký ở [https://mrpc.pro/signup](https://mrpc.pro/signup)). Token được gửi trong header `APIKey`.
2. **`id`**: GUID của phiên terminal, được trả về bởi `Connect` / `ConnectEx` (`terminalInstanceGuid`).

> 💡 **Tự động hoàn toàn**: bạn không cần gọi `GetId` hoặc tự cung cấp header `id` khi kết nối. Máy chủ tự tạo GUID phiên khi kết nối và trả về cho client. SDK tự lưu ID phiên này, rồi đính kèm nó cùng `APIKey` vào mọi request và subscription streaming tiếp theo.

## 🔌 Ví dụ kết nối tối thiểu

Sau đây là cách khởi tạo `MT4Account`, kết nối với terminal MetaTrader và lấy số dư tài khoản:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")
```

---

## 🗺️ Lộ trình đọc tài liệu

Để khai thác PyMT4 hiệu quả, hãy đọc tài liệu theo thứ tự gợi ý sau:

1. **[Dự án đầu tiên](Your_First_Project.md)** — Xây dựng và chạy một dự án hoàn chỉnh trong 10 phút.
2. **[Sơ đồ dự án](PROJECT_MAP.md)** — Tìm hiểu kiến trúc ba lớp và luồng tương tác.
3. **[Bảng thuật ngữ](GLOSSARY.md)** — Các thuật ngữ cốt yếu về MetaTrader 4 và giao dịch thuật toán.
4. **[MT4 cho người mới bắt đầu](MT4_For_Beginners.md)** — Hướng dẫn từng bước thiết lập terminal và tài khoản demo.
5. **[gRPC streaming](GRPC_STREAM_MANAGEMENT.md)** — Đăng ký nhận tick, sự kiện giao dịch và cập nhật ticket/lợi nhuận của lệnh.
6. **[Mã trả về](RETURN_CODES_REFERENCE.md)** — Tài liệu đầy đủ về mã trả về của broker và gateway.
