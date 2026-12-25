# 🗺️ Bản đồ dự án PyMT4

> Toàn bộ dự án được trình bày trong một cây thư mục có chú giải và liên kết. **Các liên kết trỏ đến trang *tổng quan* của từng nhóm, không trỏ trực tiếp đến trang phương thức** — mở trang tổng quan để xem danh sách phương thức.

---

## 🧱 Ba lớp của SDK

PyMT4 gồm ba lớp tách biệt. Bạn có thể bắt đầu viết mã ở bất kỳ lớp nào.

| Lớp | Mã nguồn | Chức năng | Tổng quan |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Lớp tiện ích trên Service: SL/TP theo pip, tính khối lượng theo rủi ro, chuẩn hóa giá/khối lượng, trailing/hòa vốn, đóng/hủy theo lô và watcher. | [Tổng quan MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | Facade có kiểu dữ liệu: chữ ký dễ dùng (timeframe, mask và sort dạng chuỗi), dữ liệu Python đã được tháo gói (không còn proto thô). Đây là lớp được dùng trong phần lớn mã nguồn. | [Tổng quan MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC cấp thấp: proto request/reply, kết nối/session, tự kết nối lại và streaming. Các lớp khác đều dựa trên lớp này. | [Tổng quan MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
Mã của bạn  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  gateway MetaRPC → terminal MT4
```

---

## 🌳 Cây thư mục repository

- **`PyMT4/`** — thư mục gốc của repo (các lớp SDK + dự án demo có thể chạy)
  - **`app/`** — các lớp trung gian/cấp cao
    - `MT4Service.py` — **Layer 2** source → [MT4Service overview](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **Layer 3** source → [MT4Sugar overview](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (domain exceptions), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — lớp gRPC low-level (được đóng gói kèm)
    - `mt4_account.py` — mã nguồn **Lớp 1** → [Tổng quan MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stub gRPC/protobuf được tạo tự động (hợp đồng giao tiếp thô)
  - **`Strategy/`** — thư viện chiến lược (được import bởi các ví dụ orchestrator)
    - **`orchestrator/`** — năm orchestrator → [Tổng quan Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — strategy & risk presets
  - **`examples/`** — ví dụ có thể chạy (menu đánh số), khởi chạy từ `main.py`
    - `main.py` — menu tương tác / trình chạy CLI → [Bắt đầu](GETTING_STARTED.md)
    - **`0_common/`** — helper dùng chung (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (thông tin đăng nhập MT4 của bạn) · protobuf inspector (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [Tổng quan MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service overview](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar overview](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies overview](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [User Code Sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — trang tài liệu này (xem sơ đồ bên dưới)
  - `mkdocs.yml` — cấu hình trang tài liệu · `.github/workflows/` — CI

---

## 📚 Cây thư mục tài liệu

- **`docs/`**
  - [Trang chủ](../index.md) — trang mở đầu
  - **`All_Guides/`** — các hướng dẫn (Bắt đầu, Dự án đầu tiên, Bảng thuật ngữ, Sync và Async, gRPC Streaming, ENUM, mã trả về, …); mở từ thanh điều hướng bên trái hoặc [trang tài liệu](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — tài liệu gRPC cấp thấp → [tổng quan](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(bên trong có trang cho từng phương thức)*
  - **`MT4Service/`** — tài liệu facade có kiểu → [tổng quan](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(các trang theo nhóm ở bên trong)*
  - **`MT4Sugar/`** — tài liệu API tiện ích → [tổng quan](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(các trang theo nhóm ở bên trong)*
  - **`Strategies/`** — các orchestrator → [tổng quan](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(các trang theo từng chiến lược ở bên trong)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — tài nguyên và giao diện

> Các thư mục `MT4Account/`, `MT4Service/`, `MT4Sugar/` và `Strategies/` chứa các trang chi tiết. Theo thiết kế, bản đồ này chỉ liên kết tới **trang tổng quan** — mỗi trang tổng quan là mục lục của nhóm tương ứng.

---

## 🎯 Nên dùng lớp nào?

- **Hầu hết ứng dụng giao dịch → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** SL/TP theo pip, tính khối lượng theo rủi ro và tự chuẩn hóa giúp tránh lỗi giá ngoài báo giá và volume không hợp lệ.
- **Tự quản lý khâu khớp lệnh → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** Dùng các lời gọi có kiểu dữ liệu khi bạn tự tính khối lượng và chuẩn hóa.
- **Kiểm soát ở cấp giao thức → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** Làm việc trực tiếp với cấu trúc proto thô và stream.
