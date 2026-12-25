# வர்த்தக புள்ளிவிவரங்கள்

> ஒரே அழைப்பில் தொகுக்கப்பட்ட வர்த்தக புள்ளிவிவரங்கள் — profit factor, வெற்றி/தோல்வி, drawdown-கள், expectancy மற்றும் சந்தை வாரியான பிரிவு.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.trade_stats(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** உங்கள் வர்த்தக செயல்திறனின் சுருக்கம்: தலைப்பு விகிதங்கள், drawdown-கள், மற்றும் சந்தை வாரியான பிரிவு.
* **இது ஏன் தேவை.** Dashboard அல்லது வாராந்திர மதிப்பாய்வுக்குத் தேவையான எண்கள் — மூல வரலாற்றிலிருந்து நீங்களே கணக்கிடாமல்.
* **எப்போது பயன்படுத்த வேண்டும்.** அறிக்கை, காலமுறை செயல்திறன் சரிபார்ப்பு, "நான் எப்படிச் செயல்படுகிறேன்?" திரைகள்.

---

## 🎯 நோக்கம்

* Profit factor, expectancy, Sharpe ratio, GHPR, Z-score
* வெற்றி/தோல்வி எண்ணிக்கைகள் மற்றும் சதவீதங்கள்
* Balance & equity drawdown-கள் (முழுமையான மற்றும் சார்பு)
* சந்தை வாரியான பிரிவு (வர்த்தகங்கள், lots, லாபம், வெற்றி விகிதம்)
* கணக்கு மொத்தங்கள்: வைப்புகள், எடுப்புகள், வளர்ச்சி %

---

## Method கையொப்பம்

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 தொடக்கம்; காலி = முழு வரலாறு
  string from_utc = 2;   // UTC-இல் ISO-8601 தொடக்கம்
}
```

**Payload செய்தி (மேல் நிலை):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // திறந்த/நாள்/வாரம்/மாதம்/மொத்த லாபம்
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // சதவீதம்
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // சதவீதம்
  repeated MarketTradeCountData markets = 6; // symbol வாரியான பிரிவு
  ProfitabilityData profitability = 7;       // வெற்றி/தோல்வி எண்ணிக்கைகள் & சதவீதங்கள்
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pips & டாலர்
  double ghpr = 25;                          // வடிவியல் வைத்திருக்கும் கால வருவாய்
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ வெளியீடு — `StatsData`

தலைப்பு **scalars**:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `profit_factor` | `float` | மொத்த லாபம் ÷ மொத்த இழப்பு (> 1 லாபகரமானது) |
| `expectancy` | `ExpectancyData` | ஒரு வர்த்தகத்திற்கான எதிர்பார்க்கப்படும் முடிவு (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | Risk-சரிசெய்யப்பட்ட வருவாய் |
| `ghpr` | `float` | வடிவியல் வைத்திருக்கும்-கால வருவாய் |
| `standard_deviation` | `float` | வர்த்தக முடிவுகளின் நிலையான விலகல் |
| `pips` / `lots` / `comissions` | `float` | மொத்த pips, வர்த்தகம் செய்த lots, கமிஷன்கள் |
| `trades` | `int` | மொத்த வர்த்தக எண்ணிக்கை |
| `growth_percent` | `float` | கணக்கு வளர்ச்சி, % |
| `deposits` / `withdrawals` | `float` | வைப்பு நாணயத்தில் மொத்தங்கள் |
| `max_balance_drawdown_raw` | `float` | மோசமான balance drawdown (பணம்) |
| `max_balance_drawdown_relative` | `float` | மோசமான balance drawdown (%) |
| `max_equity_drawdown_raw` | `float` | மோசமான equity drawdown (பணம்) |
| `max_equity_drawdown_relative` | `float` | மோசமான equity drawdown (%) |
| `average_trade_length` | `str` | சராசரி வைத்திருக்கும் நேரம் |

உள்ளடக்கிய **submessage-கள்**:

| புலம் | Message | முக்கிய புலங்கள் |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **`summary` என்பது "இன்று/இந்த வாரம்/இந்த மாதம்" தொகுதி** — சுருக்கமான P/L widget-க்கு ஏற்றது, எல்லா-கால விகிதங்களிலிருந்து தனியாக.
* **Drawdown-கள் இரண்டு வகைகளில் வருகின்றன:** balance மற்றும் equity, ஒவ்வொன்றும் மூல பணம் மற்றும் சார்பு % ஆக. Risk-க்கு பொதுவாக முக்கியமானது equity drawdown.
* **`markets` உங்கள் symbol வாரியான பங்களிப்பு** — எந்த instrument-கள் உண்மையில் பணம் ஈட்டுகின்றன அல்லது இழக்கின்றன எனப் பார்க்க அதைச் சுழற்றுங்கள்.
* **Proto எழுத்துப்பிழையைக் கவனியுங்கள்.** புலப் பெயர்கள் server-இன் எழுத்துப்பிழையைக் கொண்டுள்ளன: `comissions`, `tiket`, `won_persent` — அவற்றை அப்படியே பயன்படுத்துங்கள்.
* **`from_time` சாளரத்தைக் குறைக்கிறது.** முழு கணக்கு வரலாற்றுக்கு விட்டுவிடுங்கள்; ஒரு காலத்திற்கு (எ.கா. இந்த மாதம்) புள்ளிவிவரங்களை வரம்பிட அதை அனுப்புங்கள் — இது ISO-8601 string-ஆக அனுப்பப்படும்.
* **[equity_history](equity_history.md)-உடன் இணைகிறது.** எண்களுக்கு `trade_stats`-ஐயும் வளைவுக்கு `equity_history`-ஐயும் பயன்படுத்துங்கள், அல்லது ஒரே round-trip-இல் இரண்டையும் பெற [trade_stats_equity_history](trade_stats_equity_history.md)-ஐப் பயன்படுத்துங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) வாராந்திர செயல்திறன் அறிக்கை

புள்ளிவிவரங்களைப் படிக்கக்கூடிய அறிக்கை வரியாக மாற்றுங்கள் — log செய்யவோ சேனலுக்கு அனுப்பவோ ஏற்ற வகை.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── செயல்திறன் ──────────────────────────────")
    print(f" வர்த்தகங்கள்     : {s.trades}  (வெற்றி {win_rate:.1f}%)")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" Expectancy    : {s.expectancy.dollar:+.2f} / வர்த்தகம்")
    print(f" வளர்ச்சி       : {s.growth_percent:+.2f}%")
    print(f" அதிகபட்ச DD (eq)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" இந்த வாரம்     : {s.summary.week_profit:+,.2f}")
```

### 2) எந்தச் சந்தைகள் பணம் ஈட்டுகின்றன?

இழப்பவற்றைக் குறைத்து வெற்றி பெறுபவற்றின் அளவை உயர்த்த சந்தை வாரியான பிரிவைத் தரவரிசைப்படுத்துங்கள்.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'Symbol':<10}{'வர்த்தகம்':>7}{'வெற்றி%':>7}{'லாபம்':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"மோசமானது: {worst.market_name} ({worst.profit:,.2f}) — மதிப்பாய்வு செய்யுங்கள் அல்லது முடக்குங்கள்")
```

### 3) மாத-தொடக்கம் முதல் இன்று வரையிலான நிலைச் சரிபார்ப்பு

புள்ளிவிவரங்களைத் தற்போதைய மாதத்திற்கு வரம்பிட்டு பலவீனமான profit factor-ஐக் குறியிடுங்கள்.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"MTD: வர்த்தகங்கள்={s.trades} PF={s.profit_factor:.2f} "
          f"முடிவு={s.summary.month_profit:+,.2f} -> {'சரி' if ok else 'பலவீனம்'}")
    return ok
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **காலி வரலாறு.** மூடப்பட்ட வர்த்தகங்கள் இல்லாத புதிய கணக்கு பூஜ்ய புள்ளிவிவரங்களைத் திருப்பி அளிக்கும் — வகுத்தல்களைப் பாதுகாக்கவும் (எ.கா. `trades == 0` ஆக இருக்கும்போது `profit_factor`-ஐ நம்ப வேண்டாம்).
* **கனமானதாக இருக்கலாம்.** `markets` பட்டியல் வர்த்தகம் செய்த symbol-களின் எண்ணிக்கையுடன் வளரும்; அனைத்தையும் அச்சிடுவதற்குப் பதிலாக சுருக்குவது சரியே.
* **எழுத்துப்பிழை விசித்திரங்கள்.** `comissions`, `tiket`, `won_persent` உண்மையான புலப் பெயர்கள் — எழுத்துப்பிழை போல் தோன்றும் attribute அணுகல் சரியானது.
* **வரம்பு விழிப்புணர்வு.** எண்கள் `from_time` சாளரத்தைப் பிரதிபலிக்கின்றன (விட்டுவிட்டால் முழு வரலாறு) — மாத-வரம்பு அழைப்பை எல்லா-கால அழைப்புடன் ஒப்பிட வேண்டாம்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை (வரலாறுள்ள demo).** `trades > 0`, `profit_factor` முடிவுள்ளது, `len(markets) >= 1`.
* **புதிய கணக்கு.** மூடப்பட்ட வர்த்தகங்கள் இல்லாதபோது, அழைப்பு இன்னும் வெற்றி பெறுகிறது எனவும் உங்கள் அறிக்கை பூஜ்யத்தால் வகுக்காமல் பூஜ்யங்களைக் கையாள்கிறது எனவும் உறுதிப்படுத்துங்கள்.
* **சாளரமிடல்.** இன்றைய `from_time` மற்றும் ஒரு வருடம் முந்தையது வேறுபட்ட `trades` எண்ணிக்கைகளைத் திருப்பி அளிக்கின்றன; வரம்பிடப்பட்ட எண்ணிக்கை ≤ முழு எண்ணிக்கை என உறுதிப்படுத்துங்கள்.

---

## 📚 மேலும் பார்க்க

* [கணக்குச் சுருக்கம்](account_summary.md)
* [உணரப்படாத P/L உச்ச/அடி மதிப்புகள்](trade_unrealized_pl.md)
* [Equity வளைவு](equity_history.md)
* [புள்ளிவிவரம் + Equity + வர்த்தகங்கள்](trade_stats_equity_history.md)

* **திரும்ப:** [கணக்குத் தகவல் — மேலோட்டம்](Account_Information.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
