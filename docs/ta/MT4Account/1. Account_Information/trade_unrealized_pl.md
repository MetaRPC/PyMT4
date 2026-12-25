# உணரப்படாத P/L உச்ச/அடி மதிப்புகள்

> ஒவ்வொரு திறந்த order-க்கும், அது அடைந்த **சிறந்த மற்றும் மோசமான floating P/L** (timestamp-களுடன்) — பாரம்பரிய MFE / MAE excursion தரவு.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.trade_unrealized_pl(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** ஒவ்வொரு திறந்த order-க்கும், திறந்ததிலிருந்து அடைந்த அதிகபட்ச சாதகமான (`max_unrealized_pl`) மற்றும் அதிகபட்ச பாதகமான (`min_unrealized_pl`) floating P/L, ஒவ்வொன்றும் timestamp-உடன்.
* **இது ஏன் தேவை.** MFE/MAE பகுப்பாய்வு — நீங்கள் வெளியேறும் முன் வர்த்தகங்கள் உங்கள் சாதகமாக எவ்வளவு தூரம் சென்றன, மீள்வதற்கு முன் எவ்வளவு ஆழமாக இறங்கின.
* **எப்போது பயன்படுத்த வேண்டும்.** உண்மையான நடத்தையிலிருந்து stop-loss / take-profit இடம் மற்றும் trailing தர்க்கத்தைச் சரிசெய்ய.

---

## 🎯 நோக்கம்

* ஒவ்வொரு திறந்த order-ம் அடைந்த உச்ச லாபத்தைப் பார்க்க (MFE)
* ஒவ்வொரு திறந்த order-ம் தாங்கிய ஆழமான drawdown-ஐப் பார்க்க (MAE)
* இரு உச்ச/அடி மதிப்புகளின் timestamp-கள் (server மற்றும் UTC)
* தரவு அடிப்படையிலான SL/TP மற்றும் trailing முடிவுகளை இயக்க

---

## Method கையொப்பம்

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 தொடக்கம்; காலி = முழு வரலாறு
  string from_utc = 2;   // UTC-இல் ISO-8601 தொடக்கம்
}
```

**Payload செய்தி:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // உச்ச லாபம் அடைந்த நேரம்
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — சிறந்த floating P/L
  Timestamp min_unrealized_time = 6;      // ஆழமான இழப்பு அடைந்த நேரம்
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — மோசமான floating P/L
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `from_time` | datetime, விருப்பமானது | சாளரத்தின் தொடக்கம்; ISO-8601 string-ஆக serialize செய்யப்படும். முழு வரலாற்றுக்கு விட்டுவிடுங்கள். |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `TradeUnrealizedPLData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | Excursion தரவுடன் ஒவ்வொரு order-க்கும் ஒரு பதிவு |

ஒவ்வொரு `TradeUnrealizedExtremaData`:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `ticket` | `int` | Order ticket |
| `symbol` | `str` | Symbol |
| `max_unrealized_pl` | `float` | **MFE** — அடைந்த மிக உயர்ந்த floating P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE நிகழ்ந்த நேரம் (server / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — அடைந்த மிகக் குறைந்த floating P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE நிகழ்ந்த நேரம் (server / UTC) |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **MFE மற்றும் MAE.** `max_unrealized_pl` வர்த்தகம் எவ்வளவு நன்றாக இருந்தது (Maximum Favorable Excursion); `min_unrealized_pl` எவ்வளவு மோசமாக இருந்தது (Maximum Adverse Excursion). இரண்டும் order திறந்திருக்கும்போது காணப்பட்ட *floating* மதிப்புகள், உணரப்பட்ட முடிவு அல்ல.
* **Stop-களை அளவிட இதைப் பயன்படுத்துங்கள்.** வெற்றி பெறுபவை வழக்கமாக −15 pips (MAE) வரை இறங்கி பின் ஓடினால், −10 pip stop மிக இறுக்கமானது. MFE உங்கள் உண்மையான வெளியேற்றங்களை விட மிக அதிகமாக இருந்தால், உங்கள் TP மேசையில் பணம் விட்டுச் செல்கிறது.
* **குறிகள் முக்கியம்.** `max_unrealized_pl` பொதுவாக ≥ 0 மற்றும் `min_unrealized_pl` பொதுவாக ≤ 0, ஆனால் ஒருபோதும் லாபத்தில் இல்லாத வர்த்தகத்திற்கு எதிர்மறை MFE இருக்கலாம் — நேர்மறையை ஊகிக்க வேண்டாம்.
* **Timestamp-கள் protobuf Timestamp-கள்** — `.ToDatetime()` மூலம் மாற்றவும்.
* **`from_time` தொகுப்பை வரம்பிடுகிறது**; கிடைக்கும் அனைத்திற்கும் விட்டுவிடுங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) MFE / MAE அட்டவணை

ஒவ்வொரு order-க்கும், அது உங்கள் சாதகமாக எவ்வளவு தூரம் சென்றது மற்றும் எவ்வளவு ஆழமாக இறங்கியது எனக் காட்டுங்கள்.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Ticket':>10} {'Symbol':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) என் stop-கள் மிக இறுக்கமாக இருந்தனவா?

முதலில் நீருக்கடியில் சென்ற வெற்றிகளைக் கண்டறியுங்கள் — அவற்றின் MAE உண்மையில் தேவையான stop தூரத்தைத் தெரிவிக்கும்.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # ஆழமானவை முதலில்
    print(f"{len(deep)} order(கள்) இப்போதுக்கு முன் {threshold:.2f}-க்குக் கீழே இறங்கின:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} நேரம் {when:%Y-%m-%d %H:%M}")
```

### 3) லாபத் திரும்பப் பெறல் கண்டறிதல்

உறுதியான உச்சத்தை அடைந்த order-களை முன்னிலைப்படுத்துங்கள் — trailing stop அல்லது முந்தைய TP அதிக லாபத்தைப் பூட்டியிருக்கக்கூடிய வேட்பாளர்கள்.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: உச்சம் {e.max_unrealized_pl:.2f} "
                  f"(மோசமானது {e.min_unrealized_pl:.2f}) — வெளியேற்றம்/trailing-ஐ மதிப்பாய்வு செய்யுங்கள்")
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **திறந்த order-கள் மட்டும்.** இந்த உச்ச/அடி மதிப்புகள் தற்போது திறந்த order-களின் இதுவரையிலான பயணத்தை விவரிக்கின்றன; மூடப்பட்ட வர்த்தக முடிவுகளுக்கு [orders_history](../2. Orders_History/orders_history.md) அல்லது [trade_stats](trade_stats.md) பயன்படுத்துங்கள்.
* **Floating, உணரப்பட்டது அல்ல.** உயர் MFE நீங்கள் அதைப் பிடித்தீர்கள் என்று பொருளல்ல — திரும்பப் பெறல் சரிபார்ப்பின் நோக்கமே அதுதான்.
* **திறந்த order இல்லாதபோது காலி.** திறந்த order இல்லாதபோது `extrema` காலி — பூஜ்ய நிலையைக் கையாளுங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **திறந்த order-களுடன்.** `extrema` காலியாக இல்லை; ஒவ்வொரு பதிவுக்கும் `max_unrealized_pl >= min_unrealized_pl`.
* **திறந்த order இல்லாத கணக்கு.** பிழை இல்லாமல் காலியான `extrema` பட்டியலைத் திருப்பி அளிக்கிறது.
* **Timestamp சரிபார்ப்பு.** `min_unrealized_time` / `max_unrealized_time` order-இன் திறப்பு நேரத்திற்குப் பிறகு விழும் datetime-களாக மாறுகின்றன.

---

## 📚 மேலும் பார்க்க

* [கணக்குச் சுருக்கம்](account_summary.md)
* [வர்த்தக புள்ளிவிவரங்கள்](trade_stats.md)
* [Equity வளைவு](equity_history.md)
* [புள்ளிவிவரம் + Equity + வர்த்தகங்கள்](trade_stats_equity_history.md)

* **திரும்ப:** [கணக்குத் தகவல் — மேலோட்டம்](Account_Information.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
