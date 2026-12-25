# 🗺️ نقشه پروژه PyMT4

> کل پروژه به‌صورت یک درخت حاشیه‌نویسی‌شده، همراه با پیوندها. **پیوندها به *نمای کلی* هر بخش اشاره می‌کنند، هرگز به صفحات تک‌متد** — برای ورود به متدها، نمای کلی را باز کنید.

---

## 🧱 سه لایه

PyMT4 در سه لایه جدا از هم ساخته شده است. کد شما می‌تواند از هر سطحی وارد شود.

| لایه | منبع | کار آن | نمای کلی |
| ----- | ------ | ------------ | -------- |
| **۳ · MT4Sugar** | `app/MT4Sugar.py` | راحتی روی Service: حد ضرر / حد سود بر حسب پیپ، اندازه‌گذاری بر اساس ریسک، نرمال‌سازی قیمت/حجم، حد ضرر متحرک / سربه‌سر، بستن / لغو دسته‌ای، ناظرها. | [نمای کلی MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **۲ · MT4Service** | `app/MT4Service.py` | نمای نوع‌دار: امضاهای دوستانه (تایم‌فریم رشته‌ای، ماسک، مرتب‌سازی)، داده‌های بازشده پایتون (بدون proto خام). بیشتر کدها از این لایه استفاده می‌کنند. | [نمای کلی MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **۱ · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC سطح پایین: درخواست/پاسخ proto، اتصال/نشست، اتصال مجدد خودکار، استریم. بقیه روی همین لایه ساخته می‌شوند. | [نمای کلی MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
کد شما  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  درگاه MetaRPC → ترمینال MT4
```

---

## 🌳 درخت مخزن

- **`PyMT4/`** — ریشه مخزن (لایه‌های SDK + پروژه نمایشی قابل‌اجرا)
  - **`app/`** — لایه‌های میانی / بالا
    - `MT4Service.py` — منبع **لایه ۲** → [نمای کلی MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — منبع **لایه ۳** → [نمای کلی MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (استثناهای دامنه)، `rate_limit.py`
  - **`package/MetaRpcMT4/`** — لایه gRPC سطح پایین (همراه مخزن)
    - `mt4_account.py` — منبع **لایه ۱** → [نمای کلی MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stubهای تولیدشده gRPC / protobuf (قرارداد خام)
  - **`Strategy/`** — کتابخانه استراتژی (توسط نمونه‌های ارکستراتور وارد می‌شود)
    - **`orchestrator/`** — پنج ارکستراتور → [نمای کلی استراتژی‌ها](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — پیش‌تنظیم‌های استراتژی و ریسک
  - **`examples/`** — نمایش‌های قابل‌اجرا (منوی شماره‌دار)، از `main.py` اجرا می‌شوند
    - `main.py` — منوی تعاملی / اجراکننده CLI → [راهنمای شروع](GETTING_STARTED.md)
    - **`0_common/`** — کمک‌کننده‌های مشترک (`demo_helpers.py`، `progress_bar.py`) + `settings.json` (اعتبارنامه‌های MT4 شما) · بازرس protobuf (۱۸) → [بازرس Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [نمای کلی MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [نمای کلی MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [نمای کلی MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [نمای کلی استراتژی‌ها](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [راهنمای سندباکس کد کاربر](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — همین سایت مستندات (نقشه پایین را ببینید)
  - `mkdocs.yml` — پیکربندی سایت مستندات · `.github/workflows/` — CI

---

## 📚 درخت مستندات

- **`docs/`**
  - [خانه](../index.md) — صفحه فرود
  - **`All_Guides/`** — راهنماها (راهنمای شروع، اولین پروژه شما، واژه‌نامه، همگام در برابر ناهمگام، استریم gRPC، ENUMها، کدهای بازگشتی، …)؛ آن‌ها را در ناوبری چپ یا در [سایت مستندات](https://metarpc.github.io/PyMT4/) مرور کنید
  - **`MT4Account/`** — مستندات gRPC سطح پایین → [نمای کلی](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(صفحات هر متد در داخل)*
  - **`MT4Service/`** — مستندات نمای نوع‌دار → [نمای کلی](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(صفحات هر گروه در داخل)*
  - **`MT4Sugar/`** — مستندات API راحتی → [نمای کلی](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(صفحات هر گروه در داخل)*
  - **`Strategies/`** — ارکستراتورها → [نمای کلی](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(صفحات هر استراتژی در داخل)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — دارایی‌ها و پوسته

> پوشه‌های `MT4Account/`، `MT4Service/`، `MT4Sugar/` و `Strategies/` صفحات جزئیات را نگه می‌دارند. این نقشه عمداً فقط به **نمای کلی** آن‌ها پیوند می‌دهد — هر نمای کلی فهرست صفحات خودش است.

---

## 🎯 از کدام لایه استفاده کنید؟

- **بیشتر برنامه‌های معاملاتی → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** حد ضرر / حد سود بر حسب پیپ، اندازه‌گذاری ریسک و نرمال‌سازی خودکار شما را از رد شدن به‌خاطر قیمت خارج از مظنه و حجم نامعتبر حفظ می‌کنند.
- **اجرای سفارشی → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** فراخوانی‌های نوع‌دار وقتی اندازه‌گذاری / نرمال‌سازی را خودتان مدیریت می‌کنید.
- **کنترل در سطح پروتکل → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** ساختارهای proto خام و استریم‌ها.
