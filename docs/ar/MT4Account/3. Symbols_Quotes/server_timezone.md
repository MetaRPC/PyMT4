# المنطقة الزمنية للخادم

> المنطقة الزمنية لخادم التداول / إزاحة UTC — لمواءمة الطوابع الزمنية والجلسات مع وقت الوسيط.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.server_timezone(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **الحمولة:** `ServerTimezoneData`

## 💬 الأساسيات فقط

* **ما هو.** إزاحة UTC لخادم الوسيط (وتسمية/مصدر لها).
* **لماذا تحتاجه.** طوابع الخادم الزمنية بوقت الوسيط؛ وهذا يتيح لك التحويل من/إلى UTC وفهم جلسات التداول.
* **متى تستخدمه.** عند عرض الأوقات، أو الجدولة حول الجلسات، أو مقارنة وقت الخادم بـ UTC.

---

## 🎯 الغرض

* إزاحة UTC للخادم (بالثواني)
* تسمية الخادم/المنطقة الزمنية
* معلومات المصدر والتحقق للإزاحة

---

## توقيع الطريقة

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message ServerTimezoneRequest {
}
```

**رسالة الحمولة:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // تسمية الخادم / المنطقة الزمنية
  int32 utc_offset_seconds = 2;       // الإزاحة عن UTC، بالثواني
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: كيف حُددت الإزاحة
  Timestamp validated_utc = 4;        // متى جرى التحقق من الإزاحة آخر مرة (UTC)
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `ServerTimezoneData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `server` | `str` | تسمية الخادم / المنطقة الزمنية |
| `utc_offset_seconds` | `int` | الإزاحة عن UTC، بالثواني (مثل 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | كيف حُددت الإزاحة (enum، انظر أدناه) |
| `validated_utc` | `datetime` | متى جرى التحقق من الإزاحة آخر مرة (Timestamp من protobuf — استخدم `.ToDatetime()`) |

---

## 🧱 التعدادات ذات الصلة (من proto)

### `SERVER_TIMEZONE_SOURCE` — الحقل `source`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | المصدر غير معروف |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | الإزاحة مقروءة مباشرة من الخادم |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | آخر إزاحة تم التحقق منها (مخزّنة مؤقتًا) |

> الوصول عبر `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 ملاحظات ونصائح

* **الإزاحة بالثواني.** اقسم على 3600 للحصول على الساعات (مثل `3600 → UTC+1`، `10800 → UTC+3`).
* **وقت الخادم مقابل UTC.** `account_summary` يعيد كلًا من `server_time` و`server_time_utc`؛ وهذا الاستدعاء يعطيك الإزاحة لتحويل أي طابع زمني للخادم بنفسك.
* **التوقيت الصيفي.** كثير من خوادم الفوركس تتغير مع التوقيت الصيفي — اقرأ هذا عند بدء الجلسة بدل تثبيت إزاحة في الشيفرة.
* **نادرًا ما يتغير داخل الجلسة** — اجلبه مرة واحدة وخزّنه مؤقتًا؛ حدّثه يوميًا أو عند إعادة الاتصال.

---

## 🔗 أمثلة الاستخدام

### 1) طباعة إزاحة الخادم

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### 2) تحويل وقت الخادم ↔ UTC

استخدم الإزاحة لتحويل طابع زمني للخادم إلى UTC (والعكس).

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) هل هو عطلة نهاية الأسبوع (وقت الخادم)؟

قيّد التداول حول أسبوع الوسيط باستخدام الوقت المحلي للخادم.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # السبت/الأحد بوقت الخادم
```

---

## ⚠️ المزالق

* **ثوانٍ، وليست ساعات.** `utc_offset_seconds` بالثواني — حوّله قبل التنسيق.
* **انحراف التوقيت الصيفي.** لا تخزّن الإزاحة مؤقتًا عبر الأيام؛ الوسطاء يتغيرون مع التوقيت الصيفي.
* **حساب الجلسات.** جلسات التداول والتدوير معرّفة بوقت الخادم — حوّل قبل المقارنة بجداول UTC.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح.** `utc_offset_seconds` قيمة معقولة (عادة مضاعف لـ 1800) و`server` غير فارغ.
* **الاتساق.** `account_summary().server_time` ناقص `server_time_utc` يساوي تقريبًا `utc_offset_seconds`.
* **رحلة التحويل ذهابًا وإيابًا.** `utc_to_server(server_to_utc(dt))` يعيد datetime الأصلي.

---

## 📚 انظر أيضًا

* [ملخص الحساب](../1. Account_Information/account_summary.md)
* [سجل الأسعار (OHLC)](quote_history.md)
* [الرموز](symbols.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
