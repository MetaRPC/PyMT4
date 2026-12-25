# புள்ளிவிவரம் + Equity + வர்த்தகங்கள்

> புள்ளிவிவரங்கள், equity வளைவு **மற்றும்** வர்த்தகப் பட்டியல் — செயல்திறன் அறிக்கைக்குத் தேவையான அனைத்தும், ஒரே round-trip-இல்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.trade_stats_equity_history(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** இணைந்த payload: [trade_stats](trade_stats.md)-இல் உள்ள அதே `StatsData`, equity `charts` ([equity_history](equity_history.md)-இல் உள்ள அதே புள்ளிகள்), மேலும் மூடப்பட்ட மற்றும் திறந்த வர்த்தகப் பட்டியல்கள்.
* **இது ஏன் தேவை.** மூன்று தனி அழைப்புகள் இல்லாமல் முழு அறிக்கையை (எண்கள் + வளைவு + வர்த்தகங்கள்) உருவாக்குங்கள்.
* **எப்போது பயன்படுத்த வேண்டும்.** அனைத்தும் நிலையாகவும் ஒரே முறையிலும் வேண்டிய அறிக்கை/export திரைகள்.

---

## 🎯 நோக்கம்

* தலைப்பு புள்ளிவிவரங்கள் (`stats`)
* Equity-வளைவு புள்ளிகள் (`charts`)
* மூடப்பட்ட வர்த்தகங்கள் (`trades`) மற்றும் தற்போது திறந்த வர்த்தகங்கள் (`open_trades`)
* முழுமையான அறிக்கைக்கு ஒரே round-trip

---

## Method கையொப்பம்

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 தொடக்கம்; காலி = முழு வரலாறு
  string from_utc = 2;          // UTC-இல் ISO-8601 தொடக்கம்
  bool exclude_same_bars = 3;   // தொடர்ச்சியான சம equity புள்ளிகளைச் சுருக்கு
}
```

**Payload செய்தி:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // trade_stats பார்க்கவும்
  repeated EquityPointData charts = 2;         // equity_history பார்க்கவும்
  repeated TradeHistoryItemData trades = 3;    // மூடப்பட்ட வர்த்தகங்கள்
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `from_time` | datetime, விருப்பமானது | சாளரத்தின் தொடக்கம்; ISO-8601 string-ஆக serialize செய்யப்படும். முழு வரலாற்றுக்கு விட்டுவிடுங்கள். |
| `exclude_same_bars` | bool, விருப்பமானது | `charts`-ஐச் சுருக்க தொடர்ச்சியான சம equity புள்ளிகளை இணைக்கவும். |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `StatsWithChartsData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `stats` | `StatsData` | தலைப்பு புள்ளிவிவரங்கள் — [trade_stats](trade_stats.md) பார்க்கவும் |
| `charts` | `list[EquityPointData]` | Equity-வளைவு புள்ளிகள் — [equity_history](equity_history.md) பார்க்கவும் |
| `trades` | `list[TradeHistoryItemData]` | மூடப்பட்ட வர்த்தகங்கள் |
| `open_trades` | `list[TradeHistoryItemData]` | தற்போது திறந்த வர்த்தகங்கள் |

ஒவ்வொரு `TradeHistoryItemData`:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `ticket` | `int` | வர்த்தக ticket |
| `symbol` | `str` | Symbol |
| `is_buy` | `bool` | True = buy, False = sell |
| `lots` | `float` | அளவு |
| `open_price` / `close_price` | `float` | நுழைவு / வெளியேறும் விலை |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | நுழைவு / வெளியேறும் நேரம் |
| `profit` | `float` | வர்த்தக லாபம் (commission/swap தவிர்த்து) |
| `commission` / `swap` | `float` | செலவுகள் |
| `comment` | `str` | Order comment |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **ஒரே அழைப்பு, மூன்று காட்சிகள்.** `stats` சுருக்கம், `charts` வளைவு, `trades`/`open_trades` மூல வரிசைகள் — ஒரே snapshot என்பதால் அனைத்தும் நிலையாக இருக்கும்.
* **ஒரு வர்த்தகத்திற்கான நிகர முடிவு** `profit + commission + swap` (commission மற்றும் swap பொதுவாக எதிர்மறை). மொத்தம் கணக்கிடும்போது செலவுகளை மறக்க வேண்டாம்.
* **`is_buy` பக்கம்** — இங்கு தனி order-type enum இல்லை; `True` = long, `False` = short.
* **பெரியதாக இருக்கலாம்.** `charts` மற்றும் `trades` கணக்கு வயதுடன் வளரும் — `from_time` மற்றும் வளைவுக்கு `exclude_same_bars=True` மூலம் வரம்பிடுங்கள்.
* **மூன்றும் ஒன்றாகத் தேவைப்படும்போது இதை மூன்று அழைப்புகளை விட விரும்புங்கள்**; ஒன்று மட்டும் தேவைப்படும்போது தனி method-களைப் பயன்படுத்துங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) ஒரே round-trip-இல் முழு அறிக்கை

அனைத்தையும் இழுத்து சுருக்கமான அறிக்கை தலைப்பை அச்சிடுங்கள்.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── அறிக்கை ───────────────────────────────────")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" வர்த்தகங்கள்     : {s.trades}  (இப்போது திறந்தவை: {len(r.open_trades)})")
    print(f" வளர்ச்சி       : {s.growth_percent:+.2f}%")
    print(f" Equity புள்ளிகள் : {len(r.charts)}")
    print(f" மூடப்பட்ட வர்த்தகங்கள் : {len(r.trades)}")
```

### 2) சமீபத்திய மூடப்பட்ட வர்த்தக அட்டவணை

கடைசி சில மூடப்பட்ட வர்த்தகங்களை பக்கம், அளவு மற்றும் நிகர முடிவுடன் காட்டுங்கள்.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Ticket':>10} {'Sym':<8} {'பக்கம்':<5} {'Lots':>6} {'நிகர':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) இப்போதைய திறந்த வெளிப்பாடு

`open_trades`-இலிருந்து நேரடியாக தற்போதைய திறந்த வர்த்தகங்களைச் சுருக்குங்கள் (எண்ணிக்கை, lots, floating P/L).

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"திறந்த வர்த்தகங்கள்: {len(r.open_trades)} | lots: {lots:.2f} | floating: {floating:+.2f}")
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **இந்தக் குழுவில் மிகக் கனமான அழைப்பு.** இது புள்ளிவிவரங்கள் + வளைவு + ஒவ்வொரு வர்த்தகத்தையும் திருப்பி அளிக்கிறது — (`from_time`, `exclude_same_bars`) மூலம் வரம்பிட்டு அனைத்து வரிசைகளையும் கொட்டுவதற்குப் பதிலாக சுருக்குங்கள்.
* **செலவுகள் தனியானவை.** `profit` என்பது `commission` மற்றும் `swap`-ஐ உள்ளடக்காது; உண்மையான நிகரத்திற்கு அவற்றைச் சேர்க்கவும்.
* **காலி கணக்கு.** `trades`, `open_trades` மற்றும் `charts` அனைத்தும் காலியாக இருக்கலாம் — அணுகும் முன் சரிபார்க்கவும்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை (வரலாறுள்ள demo).** அதே சாளரத்திற்கு `stats.trades` என்பது `len(r.trades)`-க்குச் சமம்; `charts` காலியாக இல்லை.
* **திறந்தவை மற்றும் மூடப்பட்டவை.** `len(open_trades)` [opened_orders](../2. Orders_History/opened_orders.md) தெரிவிப்பதற்குப் பொருந்துகிறது.
* **நிலைத்தன்மை.** இங்குள்ள `stats` அதே `from_time` மீதான தனி [trade_stats](trade_stats.md) அழைப்புக்குச் சமம்.

---

## 📚 மேலும் பார்க்க

* [கணக்குச் சுருக்கம்](account_summary.md)
* [வர்த்தக புள்ளிவிவரங்கள்](trade_stats.md)
* [உணரப்படாத P/L உச்ச/அடி மதிப்புகள்](trade_unrealized_pl.md)
* [Equity வளைவு](equity_history.md)

* **திரும்ப:** [கணக்குத் தகவல் — மேலோட்டம்](Account_Information.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
