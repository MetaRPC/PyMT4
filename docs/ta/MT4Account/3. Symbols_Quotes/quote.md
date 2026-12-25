# சமீபத்திய Quote

> ஒரு symbol-க்கான சமீபத்திய quote — bid, ask, நாள் உயர்/தாழ் மற்றும் timestamp.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.quote(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** ஒரு symbol-க்கான ஒரே முறை விலை வாசிப்பு: தற்போதைய `bid`/`ask`, session `high`/`low`, மற்றும் quote நேரம்.
* **இது ஏன் தேவை.** Order வைக்கும் அல்லது நிர்வகிக்கும் முன் சந்தையைப் படிக்க.
* **எப்போது பயன்படுத்த வேண்டும்.** ஒற்றை வாசிப்புகள். தொடர்ச்சியான ஊட்டத்திற்கு [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)-ஐப் பயன்படுத்துங்கள்.

---

## 🎯 நோக்கம்

* ஒரு symbol-க்கான தற்போதைய bid / ask
* Session உயர் / தாழ்
* Quote timestamp (server / UTC)
* Spread-ஐக் கணக்கிட்டு வர்த்தகம் செய்யக்கூடியதா எனச் சரிபார்த்தல்

---

## Method கையொப்பம்

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload செய்தி:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // session உயர்
  double low = 6;       // session தாழ்
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbol` | `str` | Symbol பெயர், எ.கா. `"EURUSD"`. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `QuoteData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` | `float` | தற்போதைய bid (நீங்கள் bid-இல் விற்கிறீர்கள்) |
| `ask` | `float` | தற்போதைய ask (நீங்கள் ask-இல் வாங்குகிறீர்கள்) |
| `high` / `low` | `float` | Session உயர் / தாழ் |
| `date_time` / `date_time_utc` | `datetime` | Quote நேரம் (server / UTC) |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Spread = `ask − bid`.** விலை அலகுகளில்; pip-களில் வெளிப்படுத்த symbol-இன் pip அளவால் வகுக்கவும்.
* **Ask-இல் வாங்குங்கள், bid-இல் விற்கவும்.** Market buy `ask`-க்கு அருகில் நிரம்பும், market sell `bid`-க்கு அருகில் — spread என்பது நுழைவின் உடனடி செலவு.
* **நேரப் புலம் `date_time`** (`time` அல்ல). இது protobuf Timestamp — `.ToDatetime()` கொண்டு மாற்றவும்.
* **ஒரு அழைப்புக்கு ஒரு symbol.** பல symbol-களுக்கு [quote_many](quote_many.md)-ஐப் பயன்படுத்துங்கள்; நேரடி stream-க்கு [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)-ஐப் பயன்படுத்துங்கள்.
* **Market Watch.** Broker விலை திருப்பி அளிக்காவிட்டால், முதலில் symbol-ஐத் தேர்ந்தெடுக்க வேண்டியிருக்கலாம் — [symbol_select](symbol_select.md)-ஐப் பார்க்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Bid / ask / spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) Spread இறுக்கமாக இருக்கும்போது மட்டும் வர்த்தகம்

நுழைவுக்கு முன் அழைக்கும் பாதுகாப்பு — spread அசாதாரணமாக அகலமாக இருக்கும்போது (செய்தி, திரவமற்ற நேரங்கள்) நுழைவுகளைத் தவிர்க்கவும்.

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — நுழைவைத் தவிர்")
        return False
    return True

# பயன்பாடு: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) இன்றைய வரம்பில் விலை எங்கே உள்ளது?

தற்போதைய நடு விலையை session high/low-க்குள் நிலைப்படுத்துங்கள் (0% = தாழ், 100% = உயர்).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} [{q.low:.5f}, {q.high:.5f}]-இல் -> வரம்பின் {pct:.0f}%")
    return pct
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **Snapshot, stream அல்ல.** Quote என்பது அழைப்பு நேரத்தின் விலை; இறுக்கமான loop-இல் poll செய்ய வேண்டாம் — நேரடி புதுப்பிப்புகளுக்கு [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)-ஐப் பயன்படுத்துங்கள்.
* **Spread விலை அலகுகளில் உள்ளது.** Symbol-களுக்கு இடையே ஒப்பிடும் முன் symbol-இன் pip அளவால் pip-களாக மாற்றவும் ([symbol_params_many](symbol_params_many.md)-ஐப் பார்க்கவும்).
* **தேர்ந்தெடுக்கப்படாத symbol-கள்.** Symbol Market Watch-இல் இருக்கும் வரை சில broker-கள் பிழை/காலி விலையைத் திருப்பி அளிக்கும்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை.** `ask >= bid`, இரண்டும் நேர்மறை; session-இன்போது (ஏறக்குறைய) `low <= bid <= high`.
* **தெரியாத symbol.** போலியான பெயர் அமைதியான பூஜ்யத்தை அல்ல, `ApiExceptionMT4`-ஐ வெளிப்படுத்தும்.
* **Spread வாயில்.** சிறிய `max_spread`-க்கு `spread_ok()` False திருப்பி அளிக்கும், தாராளமானதற்கு True.

---

## 📚 மேலும் பார்க்க

* [பல Quotes](quote_many.md)
* [Quote வரலாறு (OHLC)](quote_history.md)
* [On Symbol Tick (நேரடி stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
