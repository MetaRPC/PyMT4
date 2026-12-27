---
hide:
  - navigation
  - toc
---

Tài liệu PyMT4 SDK

ℹ️ **Account ID / Session ID**: Khi kết nối bằng `Connect` / `ConnectEx`, MetaRPC tự tạo GUID cho phiên terminal và trả về trong `terminalInstanceGuid`. Bạn không cần gọi `GetId` hay gửi header `id` trước khi kết nối. Các lệnh tiếp theo (như đăng ký nhận dữ liệu hoặc gửi yêu cầu đặt lệnh) sẽ tự dùng ID phiên này.

!!! info "Dùng SDK MT4 cùng MetaRPC"

    MetaRPC cung cấp API và hạ tầng terminal được lưu trữ cho lập trình viên. Bạn xây ứng dụng khách trên Windows, macOS hoặc Linux; tài khoản sàn và quyết định giao dịch vẫn thuộc về bạn.

    Bắt đầu với hướng dẫn thiết lập API, thử khu thử nghiệm trên trình duyệt, hoặc nối quy trình sao chép lệnh.

    [Thiết lập API và giá](https://mrpc.pro/start/api?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_setup)

    [Thử khu thử nghiệm API](https://mrpc.pro/api?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_playground#live-code)

    [Xem sao chép lệnh](https://mrpc.pro/start/copier?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=api_sdk_discovery&utm_content=pymt4_copier)

[Đọc tóm tắt tài khoản MT4 bằng Python](https://mrpc.pro/sdks/python?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_code&utm_content=pymt4_vi&platform=mt4#request) qua REST. Ví dụ riêng này cần một terminal dùng thử đã kết nối. Giữ khóa API trên máy chủ của bạn.

<p><a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_vi">Quy trình đầu tiên trên bảng điều khiển MT4 (4:51)</a></p>
<p><a href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_docs_walkthrough&amp;utm_content=pymt4_vi">Giá MT4 trực tiếp qua WebSocket (4:15)</a></p>

<details>
<summary>Ví dụ chỉ đọc bằng 16 ngôn ngữ</summary>
<p>
<a lang="en" dir="auto" href="https://mrpc.pro/sdks/python?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_en&amp;platform=mt4#request">English</a> ·
<a lang="es" dir="auto" href="https://mrpc.pro/sdks/python?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_es&amp;platform=mt4#request">Español</a> ·
<a lang="pt" dir="auto" href="https://mrpc.pro/sdks/python?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_pt&amp;platform=mt4#request">Português</a> ·
<a lang="fr" dir="auto" href="https://mrpc.pro/sdks/python?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_fr&amp;platform=mt4#request">Français</a> ·
<a lang="ru" dir="auto" href="https://mrpc.pro/sdks/python?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ru&amp;platform=mt4#request">Русский</a> ·
<a lang="zh" dir="auto" href="https://mrpc.pro/sdks/python?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_zh&amp;platform=mt4#request">中文</a> ·
<a lang="ja" dir="auto" href="https://mrpc.pro/sdks/python?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ja&amp;platform=mt4#request">日本語</a> ·
<a lang="ko" dir="auto" href="https://mrpc.pro/sdks/python?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ko&amp;platform=mt4#request">한국어</a> ·
<a lang="vi" dir="auto" href="https://mrpc.pro/sdks/python?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_vi&amp;platform=mt4#request">Tiếng Việt</a> ·
<a lang="id" dir="auto" href="https://mrpc.pro/sdks/python?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_id&amp;platform=mt4#request">Bahasa Indonesia</a> ·
<a lang="th" dir="auto" href="https://mrpc.pro/sdks/python?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_th&amp;platform=mt4#request">ไทย</a> ·
<a lang="tr" dir="auto" href="https://mrpc.pro/sdks/python?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_tr&amp;platform=mt4#request">Türkçe</a> ·
<a lang="ar" dir="auto" href="https://mrpc.pro/sdks/python?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ar&amp;platform=mt4#request">العربية</a> ·
<a lang="hi" dir="auto" href="https://mrpc.pro/sdks/python?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_hi&amp;platform=mt4#request">हिन्दी</a> ·
<a lang="bn" dir="auto" href="https://mrpc.pro/sdks/python?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_bn&amp;platform=mt4#request">বাংলা</a> ·
<a lang="ur" dir="auto" href="https://mrpc.pro/sdks/python?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_docs_code&amp;utm_content=pymt4_ur&amp;platform=mt4#request">اردو</a>
</p>
</details>

<div class="hx-wrap" markdown="0">

<div class="hx-hero">
  <p class="hx-sub">SDK Python đầy đủ để tự động hóa giao dịch MetaTrader 4 qua gRPC: kết nối, nhận báo giá trực tiếp và đặt lệnh từ bất kỳ ứng dụng Python nào.</p>
  <div class="hx-stats">
    <div class="hx-stat"><span class="hx-statV">3</span><span class="hx-statL">Tầng API</span></div>
    <div class="hx-stat"><span class="hx-statV">gRPC</span><span class="hx-statL">Giao thức</span></div>
    <div class="hx-stat"><span class="hx-statV">MT4</span><span class="hx-statL">Terminal trên đám mây</span></div>
    <div class="hx-stat"><span class="hx-statV">Python 3.8+</span><span class="hx-statL">Môi trường chạy</span></div>
  </div>
</div>

<div class="hx-cards hx-cards-4">

  <a href="All_Guides/Your_First_Project/" class="hx-gc hx-orange">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Bắt đầu</div>
      <div class="hx-gcTitle">Bắt đầu nhanh</div>
      <p class="hx-gcDesc">Tạo dự án đầu tiên từ đầu trong 10 phút: kết nối, đọc số dư và đặt một lệnh.</p>
      <div class="hx-gcCount">10 phút · thực hành</div>
    </div>
  </a>

  <a href="All_Guides/GETTING_STARTED/" class="hx-gc hx-blue">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Tìm hiểu</div>
      <div class="hx-gcTitle">Hướng dẫn bắt đầu</div>
      <p class="hx-gcDesc">Bạn mới sử dụng? Hãy bắt đầu với cài đặt, cấu hình và tổng quan về cách tổ chức SDK.</p>
      <div class="hx-gcCount">cài đặt · tổng quan</div>
    </div>
  </a>

  <a href="All_Guides/PROJECT_MAP/" class="hx-gc hx-purple">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Kiến trúc</div>
      <div class="hx-gcTitle">Sơ đồ dự án</div>
      <p class="hx-gcDesc">Tổng quan kiến trúc và cách các tầng thấp, trung gian, Sugar phối hợp với nhau.</p>
      <div class="hx-gcCount">cấu trúc · các tầng</div>
    </div>
  </a>

  <a href="All_Guides/GLOSSARY/" class="hx-gc hx-pink">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Tài liệu tham khảo</div>
      <div class="hx-gcTitle">Bảng thuật ngữ</div>
      <p class="hx-gcDesc">Các thuật ngữ MT4, mã trả về, enum và khái niệm cần tra cứu trong quá trình phát triển.</p>
      <div class="hx-gcCount">thuật ngữ · khái niệm</div>
    </div>
  </a>

</div>

<div class="hx-cards">

  <a href="MT4Account/MT4Account.Master.Overview/" class="hx-gc hx-teal">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Tham khảo · tầng thấp</div>
      <div class="hx-gcTitle">MT4Account</div>
      <p class="hx-gcDesc">Tầng gRPC / protobuf trực tiếp, cho phép kiểm soát tối đa từng yêu cầu và phản hồi.</p>
      <div class="hx-gcCount">gRPC thô · toàn quyền kiểm soát</div>
    </div>
  </a>

  <a href="MT4Service/MT4Service.Overview/" class="hx-gc hx-rose">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Tham khảo · tầng trung gian</div>
      <div class="hx-gcTitle">MT4Service</div>
      <p class="hx-gcDesc">Lớp bao gọn gàng cho MT4Account, cung cấp kiểu dữ liệu Python nguyên bản và các phương thức tiện ích.</p>
      <div class="hx-gcCount">giảm 30–50% lượng mã</div>
    </div>
  </a>

  <a href="MT4Sugar/MT4Sugar.Master.Overview/" class="hx-gc hx-green">
    <div class="hx-gcTop"></div>
    <div class="hx-gcBody">
      <div class="hx-gcTag">Tham khảo · tầng cao</div>
      <div class="hx-gcTitle">MT4Sugar</div>
      <p class="hx-gcDesc">Các thao tác một dòng, tính khối lượng theo rủi ro và giá trị mặc định hợp lý giúp xây dựng chiến lược nhanh hơn.</p>
      <div class="hx-gcCount">thao tác một dòng · tính khối lượng theo rủi ro</div>
    </div>
  </a>

</div>

</div>
