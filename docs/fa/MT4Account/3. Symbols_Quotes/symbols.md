# نمادها

> فهرست کامل نمادهای موجود در حساب — نام‌ها و اندیس آن‌ها.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.symbols(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **بار داده:** `SymbolsData`

## 💬 فقط نکات ضروری

* **چیست.** هر ابزاری که کارگزار روی این حساب ارائه می‌کند، به‌صورت جفت‌های `(name, index)`.
* **چرا لازم است.** برای کشف نمادهای قابل‌معامله در زمان اجرا و اعتبارسنجی ورودی کاربر.
* **چه زمانی استفاده شود.** هنگام راه‌اندازی، ساخت انتخاب‌گر نماد، یا پیش از گرفتن قیمت/معامله روی نامی ناشناخته.

---

## 🎯 هدف

* فهرست کامل نمادها از کارگزار
* اعتبارسنجی نام نماد پیش از استفاده
* ساخت جدول جست‌وجو (نام → اندیس) برای فراخوانی‌های دیگر

---

## امضای متد

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message SymbolsRequest {
}
```

**پیام بار داده:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `SymbolsData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | همه نمادهای موجود |

هر `SymbolNameInfo`:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `symbol_name` | `str` | نام نماد (مثلاً `"EURUSD"`) |
| `symbol_index` | `int` | اندیس اختصاص‌یافته توسط کارگزار |

---

## 🧩 نکات و راهنماها

* **به نام فیلد دقت کنید.** فیلد تکراری `SymbolNameInfos` است (PascalCase) — یعنی `data.SymbolNameInfos`، نه `symbol_name_infos`.
* **نام‌ها متعلق به کارگزارند.** نمادها ممکن است پسوند داشته باشند (`EURUSD.m`، `EURUSD-ECN`) — هرگز فرض نکنید `"EURUSD"` بدون پسوند وجود دارد؛ فهرست را بررسی کنید.
* **این فهرست است، نه قوانین.** برای محدودیت لات، تعداد رقم اعشار و حالت معامله از [symbol_params_many](symbol_params_many.md) استفاده کنید؛ برای قیمت‌ها از [quote](quote.md).
* **Market Watch.** برخی کارگزاران پیش از ارائه قیمت، انتخاب نماد را الزامی می‌دانند — نگاه کنید به [symbol_select](symbol_select.md).

---

## 🔗 نمونه‌های استفاده

### 1) فهرست و شمارش

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} نماد، مثلاً {names[:8]}")
    return names
```

### 2) آیا نماد وجود دارد (با پذیرش پسوند)؟

نماد موردنظر را اعتبارسنجی کنید و پسوندهای کارگزار را بپذیرید.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # به اولین نامی برگرد که با نماد پایه شروع می‌شود
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' پیدا نشد؛ از '{matches[0]}' استفاده می‌شود")
        return matches[0]
    raise ValueError(f"هیچ نمادی مطابق {wanted!r} نیست")
```

### 3) نگاشت نام → اندیس

جدولی بسازید که بعداً هم بتوانید از آن استفاده کنید.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ مشکلات رایج

* **نام فیلد نادرست.** نام درست `SymbolNameInfos` است (S بزرگ، جمع) — منبع رایج `AttributeError`.
* **پسوندها.** `"EURUSD"` را در کد ثابت ننویسید؛ آن را با فهرست واقعی تطبیق دهید تا با کارگزارانی که پسوند دارند سازگار بمانید.
* **فقط فهرست.** اینجا قیمت یا قوانین معامله نیست — آن را با [quote](quote.md) / [symbol_params_many](symbol_params_many.md) همراه کنید.

---

## 🧪 پیشنهادهای آزمایش

* **غیرخالی.** روی حساب دموی متصل، `SymbolNameInfos` چند ورودی دارد و نام‌ها یکتا هستند.
* **تطبیق نام.** `resolve_symbol("EURUSD")` نام واقعی موجود در فهرست را برمی‌گرداند.
* **یکپارچگی نگاشت.** نگاشت نام→اندیس همان طول فهرست نمادها را دارد (نام تکراری نیست).

---

## 📚 همچنین ببینید

* [قیمت](quote.md)
* [پارامترهای نماد](symbol_params_many.md)
* [انتخاب نماد (Market Watch)](symbol_select.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
