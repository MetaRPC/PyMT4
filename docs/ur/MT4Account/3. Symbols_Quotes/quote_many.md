# کئی کوٹس

> ایک ہی راؤنڈ ٹرپ میں کئی سمبلز کے تازہ ترین کوٹس۔

**API معلومات:**

* **لو لیول API:** `MT4Account.quote_many(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** قیمتوں کی بیچ پڑھائی — ایک کال ہر مطلوبہ سمبل کے لیے ایک `QuoteData` واپس کرتی ہے۔
* **اس کی ضرورت کیوں ہے۔** ٹوکری کے لیے ایک راؤنڈ ٹرپ، N الگ [quote](quote.md) کالز کی جگہ۔
* **کب استعمال کریں۔** ڈیش بورڈز، کثیر سمبل حکمتِ عملیاں، ارتباط/اسپریڈ اسکین۔

---

## 🎯 مقصد

* سمبلز کی فہرست کے کوٹس ایک ساتھ
* لوپ میں [quote](quote.md) چلانے سے کم راؤنڈ ٹرپس
* ایک کوٹ جیسے ہی فی سمبل فیلڈز

---

## طریقے کا دستخط

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload پیغام:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // ہر سمبل کے لیے ایک QuoteData
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbols` | `list[str]` | سمبل کے نام، مثلاً `["EURUSD", "GBPUSD"]`۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `QuoteManyData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | ہر مطلوبہ سمبل کے لیے ایک کوٹ |

ہر `QuoteData` میں `symbol`، `bid`، `ask`، `high`، `low`، `date_time` / `date_time_utc` ہوتے ہیں — فیلڈ کی تفصیل کے لیے [quote](quote.md) دیکھیں۔

---

## 🧩 نوٹس اور تجاویز

* **لوپ پر اسے ترجیح دیں۔** کئی سمبلز کے لیے ایک `quote_many`، N `quote` کالز سے بہتر ہے — کم راؤنڈ ٹرپس اور ایک مستقل اسنیپ شاٹ۔
* **`symbol` سے ملائیں، پوزیشن سے نہیں۔** نتیجے کو `q.symbol` سے انڈیکس کریں، یہ فرض نہ کریں کہ جواب کی ترتیب آپ کی درخواست کی ترتیب سے ملتی ہے۔
* **ایک کوٹ جیسی ہی ساخت** — اسپریڈ `ask − bid` ہے، اوقات protobuf Timestamps ہیں۔
* **بڑی ٹوکریاں۔** بہت سے سمبلز مانگنا ٹھیک ہے، لیکن فہرست کو انہی تک رکھیں جو آپ واقعی استعمال کرتے ہیں۔

---

## 🔗 استعمال کی مثالیں

### 1) ٹوکری کے کوٹس کو dict میں ڈالیں

سمبل سے انڈیکس کریں تاکہ تلاش ترتیب سے آزاد ہو۔

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) سمبلز کو اسپریڈ کے مطابق درجہ دیں

معلوم کریں کہ اس وقت داخلہ کن آلات پر سستا/مہنگا ہے۔

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} اسپریڈ={sp:.5f}")
    return rows
```

### 3) واچ لسٹ کا اسنیپ شاٹ تازہ کریں

ڈیش بورڈ کے ایک ٹک کے لیے پوری واچ لسٹ ایک ساتھ کھینچیں۔

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ عام غلطیاں

* **ترتیب فرض نہ کریں۔** نتائج کو `q.symbol` سے میپ کریں؛ جواب کی فہرست درخواست کی ترتیب کی نقل نہیں ہو سکتی، اور نامعلوم سمبلز چھوٹ سکتے ہیں۔
* **اسنیپ شاٹ، اسٹریم نہیں۔** مسلسل اپ ڈیٹس کے لیے سمبلز کی فہرست کے ساتھ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) استعمال کریں۔
* **اسپریڈ سمبل کے مطابق مختلف ہوتے ہیں۔** مختلف pip سائز والے آلات پر درجہ بندی کرتے وقت pips میں موازنہ کریں ([symbol_params_many](symbol_params_many.md) کے ذریعے)۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **کوریج۔** 3 درست سمبلز مانگنے پر زیادہ سے زیادہ 3 کوٹس واپس آئیں؛ ہر `symbol` انہی میں سے ہو جو مانگے گئے۔
* **ترتیب سے آزادی۔** dict بنائیں اور تصدیق کریں کہ جواب کی ترتیب سے قطع نظر نام سے تلاش کامیاب ہو۔
* **ایک کوٹ سے مطابقت۔** کسی سمبل کا `quote_many` اندراج اسی لمحے الگ [quote](quote.md) کال سے ملے (ٹک کے شور کی حد تک)۔

---

## 📚 یہ بھی دیکھیں

* [کوٹ](quote.md)
* [کوٹ کی تاریخ (OHLC)](quote_history.md)
* [سمبل ٹک (اسٹریم)](../5. Streaming_Methods/on_symbol_tick.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
