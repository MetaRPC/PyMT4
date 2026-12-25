# سرور ٹائم زون

> ٹریڈ سرور کا ٹائم زون / UTC آفسیٹ — ٹائم اسٹیمپس اور سیشنز کو بروکر کے وقت سے ملائیں۔

**API معلومات:**

* **لو لیول API:** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** بروکر سرور کا UTC آفسیٹ (اور اس کا لیبل/ماخذ)۔
* **اس کی ضرورت کیوں ہے۔** سرور کے ٹائم اسٹیمپس بروکر کے وقت میں ہوتے ہیں؛ اس سے آپ UTC سے/میں تبدیل کر سکتے ہیں اور ٹریڈنگ سیشنز سمجھ سکتے ہیں۔
* **کب استعمال کریں۔** اوقات دکھاتے وقت، سیشنز کے گرد شیڈول بناتے وقت، یا سرور کے وقت کا UTC سے موازنہ کرتے وقت۔

---

## 🎯 مقصد

* سرور کا UTC آفسیٹ (سیکنڈ)
* سرور/ٹائم زون کا لیبل
* آفسیٹ کا ماخذ اور تصدیق کی معلومات

---

## طریقے کا دستخط

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message ServerTimezoneRequest {
}
```

**Payload پیغام:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // سرور / ٹائم زون کا لیبل
  int32 utc_offset_seconds = 2;       // UTC سے آفسیٹ، سیکنڈ میں
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: آفسیٹ کیسے طے ہوا
  Timestamp validated_utc = 4;        // آفسیٹ آخری بار کب تصدیق ہوا (UTC)
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `ServerTimezoneData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `server` | `str` | سرور / ٹائم زون کا لیبل |
| `utc_offset_seconds` | `int` | UTC سے آفسیٹ، سیکنڈ میں (مثلاً 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | آفسیٹ کیسے طے ہوا (enum، نیچے دیکھیں) |
| `validated_utc` | `datetime` | آفسیٹ آخری بار کب تصدیق ہوا (protobuf Timestamp — `.ToDatetime()` استعمال کریں) |

---

## 🧱 متعلقہ enums (proto سے)

### `SERVER_TIMEZONE_SOURCE` — فیلڈ `source`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | ماخذ معلوم نہیں |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | آفسیٹ سرور سے لائیو پڑھا گیا |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | آخری تصدیق شدہ آفسیٹ (کیش شدہ) |

> رسائی `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` کے ذریعے۔

---

## 🧩 نوٹس اور تجاویز

* **آفسیٹ سیکنڈ میں ہے۔** گھنٹوں کے لیے 3600 سے تقسیم کریں (مثلاً `3600 → UTC+1`، `10800 → UTC+3`)۔
* **سرور کا وقت بمقابلہ UTC۔** `account_summary` دونوں `server_time` اور `server_time_utc` واپس کرتا ہے؛ یہ کال آپ کو آفسیٹ دیتی ہے تاکہ آپ خود کوئی بھی سرور ٹائم اسٹیمپ تبدیل کر سکیں۔
* **DST۔** بہت سے FX سرورز ڈے لائٹ سیونگ کے ساتھ شفٹ ہوتے ہیں — آفسیٹ ہارڈ کوڈ کرنے کی بجائے سیشن کے آغاز پر یہ پڑھیں۔
* **سیشن کے اندر شاذ و نادر بدلتا ہے** — ایک بار حاصل کریں اور کیش کریں؛ روزانہ یا دوبارہ کنکشن پر تازہ کریں۔

---

## 🔗 استعمال کی مثالیں

### 1) سرور آفسیٹ پرنٹ کریں

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  ماخذ={tz.source}")
    return tz
```

### 2) سرور کا وقت ↔ UTC تبدیل کریں

سرور ٹائم اسٹیمپ کو UTC میں (اور واپس) بدلنے کے لیے آفسیٹ استعمال کریں۔

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) کیا یہ ویک اینڈ ہے (سرور کے وقت میں)؟

سرور کے مقامی وقت سے بروکر کے ہفتے کے مطابق ٹریڈنگ شروع یا بند کریں۔

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # سرور کے وقت میں ہفتہ/اتوار
```

---

## ⚠️ عام غلطیاں

* **سیکنڈ، گھنٹے نہیں۔** `utc_offset_seconds` سیکنڈ ہے — فارمیٹ کرنے سے پہلے تبدیل کریں۔
* **DST کی تبدیلی۔** آفسیٹ کو دنوں کے پار کیش نہ کریں؛ بروکرز ڈے لائٹ سیونگ کے ساتھ شفٹ ہوتے ہیں۔
* **سیشن کا حساب۔** ٹریڈنگ سیشنز اور رول اوور سرور کے وقت میں متعین ہوتے ہیں — UTC شیڈولز سے موازنے سے پہلے تبدیل کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **کامیاب راستہ۔** `utc_offset_seconds` معقول قدر ہو (عام طور پر 1800 کا ضرب) اور `server` خالی نہ ہو۔
* **مطابقت۔** `account_summary().server_time` منفی `server_time_utc` تقریباً `utc_offset_seconds` کے برابر ہو۔
* **تبدیلی کا راؤنڈ ٹرپ۔** `utc_to_server(server_to_utc(dt))` اصل datetime واپس کرے۔

---

## 📚 یہ بھی دیکھیں

* [اکاؤنٹ خلاصہ](../1. Account_Information/account_summary.md)
* [کوٹ کی تاریخ (OHLC)](quote_history.md)
* [سمبلز](symbols.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
