# Equity வளைவு

> நடப்பு drawdown-களுடன் balance/equity புள்ளிகளின் காலத் தொடர் — chart செய்யவோ export செய்யவோ தயாரான உங்கள் equity வளைவு.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.equity_history(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** காலவரிசைப் புள்ளிகளின் பட்டியல்; ஒவ்வொன்றிலும் balance, equity, நடப்பு drawdown-கள் மற்றும் அந்த நேர cash flow உள்ளன.
* **இது ஏன் தேவை.** Equity வளைவை வரைய, அதிகபட்ச drawdown-ஐ அளக்க, அல்லது செயல்திறனை spreadsheet-க்கு export செய்ய.
* **எப்போது பயன்படுத்த வேண்டும்.** அறிக்கை, chart, drawdown பகுப்பாய்வு.

---

## 🎯 நோக்கம்

* காலப்போக்கில் balance & equity (வளைவு)
* நடப்பு balance/equity drawdown-கள் (பணம் மற்றும் %)
* ஒவ்வொரு புள்ளிக்கும் உணரப்பட்ட / உணரப்படாத P/L மற்றும் cash flow
* Chart-கள், CSV export-கள் மற்றும் risk அறிக்கைகளுக்கு ஊட்டம்

---

## Method கையொப்பம்

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 தொடக்கம்; காலி = முழு வரலாறு
  string from_utc = 2;          // UTC-இல் ISO-8601 தொடக்கம்
  bool exclude_same_bars = 3;   // தொடர்ச்சியான சம புள்ளிகளைச் சுருக்கு
}
```

**Payload செய்தி:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // சதவீதம்
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // சதவீதம்
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // இந்தப் புள்ளியில் வைப்பு/எடுப்பு
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `from_time` | datetime, விருப்பமானது | சாளரத்தின் தொடக்கம்; ISO-8601 string-ஆக serialize செய்யப்படும். முழு வரலாற்றுக்கு விட்டுவிடுங்கள். |
| `exclude_same_bars` | bool, விருப்பமானது | Payload-ஐச் சுருக்க தொடர்ச்சியான சம புள்ளிகளை இணைக்கவும். |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `EquityHistoryData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | கால வரிசையில் equity-வளைவு புள்ளிகள் |

ஒவ்வொரு `EquityPointData`:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | புள்ளி timestamp (server / UTC) |
| `balance` | `float` | இந்தப் புள்ளியில் balance |
| `equity` | `float` | இந்தப் புள்ளியில் equity |
| `balance_drawdown_raw` / `_relative` | `float` | Balance drawdown (பணம் / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Equity drawdown (பணம் / %) |
| `realized_pl` | `float` | இந்தப் புள்ளி வரை உணரப்பட்ட P/L |
| `unrealized_pl` | `float` | இந்தப் புள்ளியில் floating P/L |
| `cash_flow` | `float` | இந்தப் புள்ளியில் பயன்படுத்தப்பட்ட வைப்பு/எடுப்பு |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Drawdown-கள் முன்கூட்டியே கணக்கிடப்பட்டுள்ளன.** நடப்பு உச்சத்தை நீங்களே பெற வேண்டியதில்லை — ஒவ்வொரு புள்ளியிலும் உயர்-நீர் மட்டத்திற்குக் கீழே உள்ள % ஏற்கனவே `equity_drawdown_relative`-இல் உள்ளது.
* **`cash_flow` வைப்புகளை வர்த்தகத்திலிருந்து பிரிக்கிறது.** பொருந்தும் `cash_flow`-உடன் `balance`-இல் ஏற்றம் வைப்பு/எடுப்பு, வர்த்தகம் அல்ல — வர்த்தக செயல்திறனை அளக்கும்போது அதை விலக்குங்கள்.
* **இந்த payload பெரியதாக இருக்கலாம்.** நீண்ட காலக் கணக்கில் பல புள்ளிகள் உள்ளன; சாளரத்தை வரம்பிட `from_time`-ஐ அனுப்புங்கள் மற்றும்/அல்லது தட்டையான பகுதிகளை நீக்க `exclude_same_bars=True` அமைக்கவும்.
* **Timestamp-கள் protobuf Timestamp-கள்** — `.ToDatetime()` மூலம் மாற்றவும்.
* **[trade_stats](trade_stats.md)-உடன் இணைகிறது.** தலைப்பு விகிதங்களுக்கு `trade_stats`-ஐயும் வளைவுக்கு `equity_history`-ஐயும் பயன்படுத்துங்கள், அல்லது இரண்டையும் ஒரே நேரத்தில் பெற [trade_stats_equity_history](trade_stats_equity_history.md)-ஐப் பயன்படுத்துங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) வளைவை CSV-க்கு export செய்தல்

Spreadsheet அல்லது notebook-இல் chart செய்ய equity வளைவை வெளியிடுங்கள்.

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"{len(data.points)} புள்ளிகள் எழுதப்பட்டன -> {path}")
```

### 2) வளைவிலிருந்து அதிகபட்ச drawdown

ஆழமான equity drawdown-ஐயும் அது நிகழ்ந்த நேரத்தையும் கண்டறியுங்கள்.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("equity வரலாறு இல்லை")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"அதிகபட்ச equity drawdown: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) நேரம் {when:%Y-%m-%d %H:%M} UTC")
```

### 3) வர்த்தக-மட்டும் முடிவு (வைப்புகளை நீக்குதல்)

`cash_flow`-ஐப் பயன்படுத்தி வர்த்தக செயல்திறனை வைப்பு/எடுப்பிலிருந்து பிரிக்கவும்.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"balance {start:,.2f} -> {end:,.2f} | வைப்பு/எடுப்பு {net_cash:+,.2f} "
          f"| வர்த்தக P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **பெரிய payload-கள்.** முழு வரலாறு பெரியதாக இருக்கலாம் — `from_time` மற்றும்/அல்லது `exclude_same_bars=True` மூலம் வரம்பிடுங்கள்; ஒவ்வொரு புள்ளியையும் அச்சிடுவதற்குப் பதிலாக எண்ணிக்கையை அச்சிடுங்கள்.
* **வைப்புகள் மூல balance வேறுபாடுகளைச் சாய்க்கின்றன.** கணக்கு நிதியிலிருந்து வர்த்தக P/L-ஐத் தனிமைப்படுத்த `cash_flow`-ஐப் பயன்படுத்துங்கள்.
* **காலி வரலாறு.** புதிய கணக்கு காலியான `points` பட்டியலைத் திருப்பி அளிக்கும் — `points[0]` / `points[-1]`-ஐ அணுகும் முன் சரிபார்க்கவும்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை (வரலாறுள்ள demo).** `points` காலியாக இல்லை மற்றும் கால வரிசையில் உள்ளது; ஒவ்வொரு புள்ளிக்கும் `equity_drawdown_relative >= 0`.
* **`exclude_same_bars`.** சுருக்கப்பட்ட அழைப்பு முழு அழைப்பை விட அதிக புள்ளிகளைத் திருப்பி அளிக்காது.
* **சாளரமிடல்.** சமீபத்திய `from_time` முழு வரலாற்றை விடக் குறைவான புள்ளிகளைத் திருப்பி அளிக்கும்.

---

## 📚 மேலும் பார்க்க

* [கணக்குச் சுருக்கம்](account_summary.md)
* [வர்த்தக புள்ளிவிவரங்கள்](trade_stats.md)
* [உணரப்படாத P/L உச்ச/அடி மதிப்புகள்](trade_unrealized_pl.md)
* [புள்ளிவிவரம் + Equity + வர்த்தகங்கள்](trade_stats_equity_history.md)

* **திரும்ப:** [கணக்குத் தகவல் — மேலோட்டம்](Account_Information.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
