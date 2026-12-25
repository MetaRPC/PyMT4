# பல Quotes

> ஒரே round-trip-இல் பல symbol-களுக்கான சமீபத்திய quotes.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.quote_many(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** தொகுதி விலை வாசிப்பு — ஒரு அழைப்பு கோரப்பட்ட ஒவ்வொரு symbol-க்கும் ஒரு `QuoteData`-ஐத் திருப்பி அளிக்கும்.
* **இது ஏன் தேவை.** N தனி [quote](quote.md) அழைப்புகளுக்குப் பதிலாக ஒரு கூடைக்கு ஒரே round-trip.
* **எப்போது பயன்படுத்த வேண்டும்.** Dashboard-கள், பல-symbol strategy-கள், correlation/spread ஸ்கேன்கள்.

---

## 🎯 நோக்கம்

* Symbol பட்டியலுக்கான quotes ஒரே நேரத்தில்
* [quote](quote.md)-ஐ loop செய்வதை விடக் குறைந்த round-trip-கள்
* ஒற்றை quote-இன் அதே symbol வாரியான புலங்கள்

---

## Method கையொப்பம்

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload செய்தி:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // ஒவ்வொரு symbol-க்கும் ஒரு QuoteData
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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbols` | `list[str]` | Symbol பெயர்கள், எ.கா. `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `QuoteManyData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | கோரப்பட்ட ஒவ்வொரு symbol-க்கும் ஒரு quote |

ஒவ்வொரு `QuoteData`-இலும் `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` உள்ளன — புல விவரங்களுக்கு [quote](quote.md)-ஐப் பார்க்கவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Loop-ஐ விட இதை விரும்புங்கள்.** பல symbol-களுக்கு, ஒரு `quote_many` N `quote` அழைப்புகளை விடச் சிறந்தது — குறைந்த round-trip-களும் ஒரே snapshot-உம்.
* **`symbol`-ஆல் பொருத்துங்கள், நிலையால் அல்ல.** Response வரிசை உங்கள் request வரிசையுடன் பொருந்தும் எனக் கருதாமல், `q.symbol`-ஆல் முடிவை index செய்யுங்கள்.
* **ஒற்றை quote-இன் அதே வடிவம்** — spread என்பது `ask − bid`, நேரங்கள் protobuf Timestamp-கள்.
* **பெரிய கூடைகள்.** பல symbol-களைக் கோருவது சரியே, ஆனால் உண்மையில் பயன்படுத்தும் பட்டியலுக்கு மட்டும் வைத்திருங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) கூடையை dict-ஆக quote செய்தல்

தேடல்கள் வரிசை சாராமல் இருக்க symbol-ஆல் index செய்யுங்கள்.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) Spread-ஆல் symbol-களைத் தரவரிசைப்படுத்துதல்

இப்போது நுழைய எந்த instrument-கள் மலிவானவை/விலை உயர்ந்தவை எனக் கண்டறியுங்கள்.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) Watchlist snapshot-ஐப் புதுப்பித்தல்

Dashboard tick-க்கு முழு watchlist-ஐயும் ஒரே நேரத்தில் இழுங்கள்.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **வரிசையைக் கருத வேண்டாம்.** முடிவுகளை `q.symbol`-ஆல் வரைபடமாக்குங்கள்; response பட்டியல் request வரிசையைப் பிரதிபலிக்காமல் இருக்கலாம், தெரியாத symbol-கள் விடப்படலாம்.
* **Snapshot, stream அல்ல.** தொடர்ச்சியான புதுப்பிப்புகளுக்கு symbol பட்டியலுடன் [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)-ஐப் பயன்படுத்துங்கள்.
* **Spread-கள் symbol-க்கு ஏற்ப வேறுபடும்.** வெவ்வேறு pip அளவுகள் உள்ள instrument-களுக்கு இடையே தரவரிசைப்படுத்தும்போது pip-களில் ஒப்பிடுங்கள் ([symbol_params_many](symbol_params_many.md) வழியாக).

---

## 🧪 சோதனை பரிந்துரைகள்

* **கவரேஜ்.** 3 செல்லுபடியாகும் symbol-களைக் கோரினால் அதிகபட்சம் 3 quotes திரும்பும்; ஒவ்வொரு `symbol`-உம் கோரப்பட்டவற்றில் ஒன்று.
* **வரிசை சார்பின்மை.** Dict-ஐ உருவாக்கி, response வரிசை எப்படியிருந்தாலும் பெயரால் தேடல்கள் வெற்றி பெறுகின்றன என உறுதிப்படுத்துங்கள்.
* **ஒற்றை quote-உடன் சமநிலை.** ஒரு symbol-இன் `quote_many` உள்ளீடு, அதே நேரத்தில் எடுத்த தனி [quote](quote.md) அழைப்புடன் பொருந்தும் (tick இரைச்சலுக்குள்).

---

## 📚 மேலும் பார்க்க

* [சமீபத்திய Quote](quote.md)
* [Quote வரலாறு (OHLC)](quote_history.md)
* [On Symbol Tick (நேரடி stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
