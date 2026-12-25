# MT4 cho người mới bắt đầu: Những bước đầu tiên trong giao dịch

Chào mừng bạn! Hướng dẫn này dành cho người hoàn toàn mới, chưa từng sử dụng MetaTrader 4 hoặc giao dịch. Chúng ta sẽ đi qua mọi điều cần biết để bắt đầu.

---

## MetaTrader 4 (MT4) là gì?

**MetaTrader 4** là nền tảng giao dịch mạnh mẽ được hàng triệu trader trên toàn thế giới sử dụng. Bạn có thể:

- Giao dịch forex, cổ phiếu, hàng hóa và tiền mã hóa
- Phân tích thị trường bằng biểu đồ và chỉ báo
- Chạy các chiến lược giao dịch tự động
- Theo dõi vị thế theo thời gian thực

Hãy xem MT4 như "buồng lái" để truy cập thị trường tài chính. PyMT4 cho phép bạn điều khiển buồng lái này bằng Python.

---

## Tài khoản demo và tài khoản thật: Bắt đầu an toàn

### Vì sao nên bắt đầu bằng tài khoản demo?

**Tài khoản demo** là tài khoản luyện tập không có rủi ro, sử dụng tiền ảo. Chúng tôi **rất khuyến nghị** bắt đầu bằng demo vì các lý do sau:

- ✅ **Không có rủi ro** — luyện tập bằng tiền ảo (thường là $10.000–$100.000)
- ✅ **Điều kiện thị trường thực** — giá trực tiếp và diễn biến thị trường thật
- ✅ **Làm quen nền tảng** — hiểu cách MT4 hoạt động trước khi mạo hiểm tiền thật
- ✅ **Kiểm thử mã** — phù hợp để phát triển và thử nghiệm ứng dụng PyMT4

### Tài khoản thật

**Tài khoản thật** sử dụng tiền thật của bạn. Chỉ chuyển sang giao dịch thật khi bạn:

- Hiểu cách MT4 hoạt động
- Đã kiểm thử kỹ các chiến lược trên tài khoản demo
- Nhận thức rõ những rủi ro liên quan

---

## Bắt đầu nhanh: Tạo tài khoản demo

Cách nhanh nhất để bắt đầu là tạo tài khoản demo trực tiếp trong ứng dụng terminal MT4.

### Bước 1️⃣: Tải xuống và cài đặt terminal MT4

1. Truy cập trang web chính thức của MetaTrader 4: [https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)

2. Tải phiên bản phù hợp với hệ điều hành (Windows/Mac/Linux)

3. Cài đặt ứng dụng

---

### Bước 2️⃣: Mở MT4 và tìm bảng Navigator

Khi mở ứng dụng MetaTrader 4, bạn thường sẽ thấy cửa sổ bật lên đề nghị:

- Đăng ký cộng đồng MQL

- Mở tài khoản mới hoặc đăng nhập tài khoản hiện có

Nếu cửa sổ này không tự xuất hiện, hãy tìm bảng **Navigator**.

![Navigator Panel Location](../Guide_Images/1.%20NAV.png)


**Tìm bảng Navigator:**

Bảng **Navigator** thường nằm ở **bên trái** màn hình, bên dưới bảng **Market Watch**.

**Trong bảng Navigator**, bạn sẽ thấy một số mục:
- Tài khoản
- Subscription
- Chỉ báo
- Expert Advisor
- Và các mục khác

---

### Bước 3️⃣: Mở tài khoản demo mới

1. Trong bảng **Navigator**, tìm mục **Accounts**
2. **Nhấp chuột phải** vào "Accounts"
3. Chọn **"Open an account"** trong menu ngữ cảnh

Thao tác này sẽ mở bảng tìm kiếm máy chủ broker.

---

### Bước 4️⃣: Chọn máy chủ demo MetaQuotes

Trong cửa sổ tìm kiếm broker, bạn sẽ thấy danh sách các máy chủ MT4 khả dụng.

**Với tài khoản demo đầu tiên, chúng ta dùng lựa chọn đơn giản nhất:**

- Tìm **"MetaQuotes-Demo"** hoặc **"MetaQuotes Ltd"** trong danh sách
- Đây là máy chủ demo tiêu chuẩn do nhà phát triển MetaTrader cung cấp
- Nếu chưa thấy, dùng ô tìm kiếm phía trên để tìm

**Chọn máy chủ MetaQuotes** rồi nhấp **Next**.

![MetaQuotes Server Selection](../Guide_Images/2.%20META.png)

---

### Bước 5️⃣: Chọn loại tài khoản

Ở màn hình tiếp theo, bạn sẽ có các lựa chọn:

- **Open a new demo account** (lựa chọn đầu tiên)
- Đăng nhập tài khoản hiện có (demo hoặc thật)

**Chọn "Open a new demo account"** rồi nhấp **Next**.

![Open New Demo Account](../Guide_Images/3.%20OPEN.png)


---

### Bước 6️⃣: Điền thông tin cá nhân

Bạn sẽ thấy biểu mẫu yêu cầu thông tin:

- **Name**: Tên của bạn
- **Last Name**: Họ của bạn
- **Email**: Địa chỉ email
- **Phone**: Không bắt buộc (có thể bỏ qua khi dùng demo)
- **Account Type**: Chọn cấu hình tài khoản mong muốn
- **Deposit**: Số tiền ảo (ví dụ $10.000)
- **Leverage**: 1:100 là mức khởi đầu phù hợp
- **Currency**: USD, EUR, v.v.

**Đánh dấu ô** để đồng ý với điều khoản, rồi nhấp **Next**.

![Personal Information Form](../Guide_Images/4.%20creator.png)

---

### Bước 7️⃣: Lưu thông tin đăng nhập tài khoản

MT4 sẽ tạo tài khoản demo và hiển thị thông tin đăng nhập:

**Thông tin đăng nhập quan trọng:**

- **Login**: Số tài khoản (ví dụ 591129415)
- **Password**: Mật khẩu chính dùng để giao dịch
- **Investor Password**: Mật khẩu chỉ đọc (dùng để theo dõi)
- **Server**: Tên máy chủ (ví dụ "MetaQuotes-Demo")

**⚠️ CỰC KỲ QUAN TRỌNG**: **Hãy lưu ngay thông tin này!** Bạn sẽ cần chúng để:
- Đăng nhập lại MT4
- Cấu hình PyMT4 trong `examples/0_common/settings.json`

Nhấp **Finish** để hoàn tất việc tạo tài khoản.

![Account Credentials](../Guide_Images/5.%20OKK.png)

---

### Bước 8️⃣: Cấu hình PyMT4 bằng thông tin tài khoản

Sau khi có tài khoản demo MT4, bạn cần cấu hình PyMT4 để kết nối với tài khoản đó.

1. Mở dự án PyMT4
2. Mở **`examples/0_common/settings.json`**
3. Điền thông tin đăng nhập vừa lưu:


```json
{
  "user": 591129415,
  "password": "YourPasswordHere",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

**Lưu ý quan trọng:**

- **user**: Thay bằng số đăng nhập của bạn
- **password**: Thay bằng mật khẩu của bạn
- **mt_cluster**: Dùng đúng tên máy chủ trong MT4 (ví dụ "MetaQuotes-Demo")
- **grpc_server**: Địa chỉ gateway MetaRPC — giữ nguyên khi dùng demo
- **api_key**: `"TRIAL"` hoạt động ngay (1 terminal mỗi IP); dùng key tại [mrpc.pro/my](https://mrpc.pro/my) để tăng giới hạn

---

### Bước 9️⃣: Kiểm tra kết nối MT4

Quay lại terminal MT4:

1. MT4 sẽ tự động đăng nhập tài khoản demo mới
2. Kiểm tra **góc dưới bên phải** của cửa sổ terminal — bạn sẽ thấy:
   - **Đèn báo kết nối màu xanh** (đã kết nối với máy chủ)
   - **Số dư tài khoản** (ví dụ $10.000)

**Bây giờ bạn đã sẵn sàng thử nghiệm!**

---

### Bước 🔟: Bắt đầu thử nghiệm PyMT4

Sau khi tạo tài khoản demo MT4 và cấu hình `settings.json`, bạn có thể chạy các ví dụ:

```bash
# Mở thư mục examples
cd examples

# Chạy ví dụ đầu tiên
python main.py 1

# Hoặc chạy ở chế độ tương tác
python main.py
```

Khi giao dịch được thực hiện, số dư tài khoản demo sẽ tăng hoặc giảm tương ứng. **Hãy thoải mái thử nghiệm** — đây là tiền ảo nên không có rủi ro!

Mọi giao dịch do PyMT4 thực hiện sẽ xuất hiện theo thời gian thực trong terminal MT4.

---

## 🧩 Tìm hiểu các loại mật khẩu MT4

MT4 sử dụng **hai loại mật khẩu** để bảo đảm an toàn và linh hoạt:

### Mật khẩu chính

- **Toàn quyền truy cập** tài khoản giao dịch
- Có thể mở/đóng lệnh, nạp/rút tiền và thay đổi cài đặt
- **Đây là mật khẩu bạn tạo** khi đăng ký tài khoản
- Dùng mật khẩu này để:
  - Giao dịch (bao gồm cả ứng dụng PyMT4)
  - Thay đổi cài đặt tài khoản
  - Rút tiền (với tài khoản thật)

### Mật khẩu nhà đầu tư (mật khẩu chỉ đọc)

- **Chỉ có quyền xem** tài khoản
- Có thể xem giao dịch, số dư và lịch sử — **nhưng không thể giao dịch**
- Hữu ích để:
  - Chia sẻ kết quả giao dịch với người khác (nhà đầu tư, bạn bè)
  - Theo dõi tài khoản mà không có rủi ro
  - Dùng cho công cụ kiểm toán và phân tích

**Cách lấy mật khẩu nhà đầu tư:**

1. Trong MT4, mở **Tools → Options**
2. Chọn thẻ **Server**
3. Nhấp **Change** cạnh mục "Investor Password"
4. Đặt mật khẩu nhà đầu tư mới

---

## Chọn broker (tùy chọn)

Bạn có thể dùng máy chủ demo MetaQuotes để luyện tập, nhưng cũng có thể chọn broker cụ thể để:

- Giao dịch thật sau này
- Có điều kiện demo tốt hơn (spread, sản phẩm)
- Nhận hỗ trợ theo khu vực

### Một số broker MT4 phổ biến:

**Lưu ý**: Đây không phải lời khuyên tài chính. Hãy tự nghiên cứu kỹ trước khi chọn broker.

- **IC Markets** — Phổ biến với forex và spread thấp
- **Pepperstone** - Được quản lý tốt, thân thiện với người mới
- **OANDA** - Danh tiếng tốt, chấp nhận khách hàng Mỹ
- **XM** - Mở tài khoản dễ dàng, nhiều loại tài khoản
- **RoboForex** — Phù hợp cho giao dịch tự động
- **FxPro** - Điều kiện giao dịch demo rất tốt

### Những điều cần xem xét:

- ✅ **Giấy phép** — Kiểm tra broker có chịu sự quản lý của FCA, ASIC, CySEC hay không.

- ✅ **Hỗ trợ MT4** — Hãy chắc chắn broker cung cấp MetaTrader 4, không chỉ MT5.

- ✅ **Tài khoản demo** — Demo miễn phí không hết hạn (tuy nhiên tài khoản demo thường không hoạt động sau 30 ngày).

- ✅ **Spread tốt** — Spread thấp đồng nghĩa chi phí giao dịch thấp hơn.

- ✅ **Hỗ trợ khách hàng** — Đội ngũ hỗ trợ phản hồi bằng ngôn ngữ của bạn.

---


---

## Tiếp theo là gì?

Bây giờ bạn đã có tài khoản demo và nắm được kiến thức cơ bản, bạn có thể:

### 1. Thiết lập PyMT4

Làm theo hướng dẫn bắt đầu chính để kết nối PyMT4 với tài khoản MT4:

👉 **[Bắt đầu với PyMT4](GETTING_STARTED.md)**

### 2. Tìm hiểu kiến trúc API

PyMT4 được xây dựng theo **ba lớp**, từ cấp thấp đến cấp cao. Bạn có thể chọn điểm bắt đầu tùy nhu cầu:

#### Lớp 1: MT4Account (nền tảng gRPC cấp thấp)
👉 **[MT4Account Overview](../MT4Account/MT4Account.Master.Overview.md)**

- **Call gRPC trực tiếp** tới terminal MT4
- **Nền tảng của mọi thứ** — các lớp khác đều dùng lớp này bên trong
- Kiểm soát và khả năng tùy biến tối đa
- Phù hợp nhất với: Người dùng nâng cao cần kiểm soát chi tiết

#### Lớp 2: MT4Service (wrapper tiện dụng)
👉 **[MT4Service Overview](../MT4Service/MT4Service.Overview.md)**

- **Các method wrapper** bọc call gRPC của MT4Account
- Xử lý lỗi và phân tích response đơn giản hơn
- Dễ sử dụng hơn gRPC thô
- Phù hợp nhất với: Hầu hết tình huống giao dịch thông thường

#### Lớp 3: MT4Sugar (helper cấp cao)
👉 **[MT4Sugar API Overview](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **Syntactic sugar** và các method tiện ích
- Thao tác có thể nối chuỗi, default thông minh
- Trực quan và thân thiện nhất với người mới
- Phù hợp cho: tạo prototype nhanh và chiến lược đơn giản

---

## Lời nhắc quan trọng

### 🛡️ Bảo mật

- **Không bao giờ chia sẻ mật khẩu chính** với bất kỳ ai
- Dùng mật khẩu nhà đầu tư cho công cụ theo dõi/phân tích
- Bảo vệ thông tin đăng nhập (có thể dùng trình quản lý mật khẩu)

### 📊 Quản lý rủi ro

- Tài khoản demo **không có rủi ro**, nhưng hãy hình thành thói quen tốt:
  - Luôn dùng Stop Loss
  - Không rủi ro quá 1–2% cho mỗi giao dịch
  - Hiểu cách tính khối lượng vị thế

### 🧪 Kiểm thử

- Kiểm thử toàn bộ mã PyMT4 **trên demo trước**
- Đánh giá chiến lược trong nhiều tuần hoặc tháng, không chỉ vài ngày
- Giao dịch giấy (demo) không bảo đảm kết quả khi giao dịch thật

### 📚 Học tập

- Giao dịch có đường cong học tập dốc
- Tập trung vào việc học, chưa cần đặt nặng lợi nhuận
- Có thể tham khảo khóa học, sách và cộng đồng

---

## Lệnh Python hữu ích

### Cài đặt

```bash
# Cài package PyMT4 cùng toàn bộ dependency
pip install MetaRpcMT4
```

### Chạy ví dụ

```bash
# Trước tiên mở thư mục examples
cd examples

# Cách 1: Chạy ví dụ theo số
python main.py 1

# Cách 2: Menu tương tác
python main.py

# Cách 3: Chạy trực tiếp tệp ví dụ
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### Kiểm tra môi trường

```bash
# Kiểm tra phiên bản Python (yêu cầu 3.8+)
python --version
```

---

**Sẵn sàng viết mã?** Hãy mở [Bắt đầu với PyMT4](GETTING_STARTED.md) để kết nối PyMT4 với tài khoản MT4!

**Chúc bạn giao dịch hiệu quả! 🚀**
