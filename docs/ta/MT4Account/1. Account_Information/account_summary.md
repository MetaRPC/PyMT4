# கணக்குச் சுருக்கம் (பரிந்துரைக்கப்படுகிறது)

> ஒரே அழைப்பில் முழுமையான கணக்கு snapshot (balance, equity, margin, leverage, நாணயம், server நேரம்).

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.account_summary(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** அனைத்து அத்தியாவசிய கணக்குப் பண்புகளையும் திருப்பி அளிக்கும் ஒரே அழைப்பு.
* **இது ஏன் தேவை.** balance/equity/margin-ஐ ஒரே நேரத்தில் படிக்க மிகத் திறமையான வழி — பல தனிப் புல அழைப்புகளுக்குப் பதிலாக ஒரே round-trip.
* **எப்போது பயன்படுத்த வேண்டும்.** session தொடக்கத்தில் (banner / சரிபார்ப்பு), மேலும் எந்த risk முடிவு அல்லது order-க்கு முன்பும்.

---

## 🎯 நோக்கம்

* கணக்கு நிலையைப் படிக்க பரிந்துரைக்கப்பட்ட வழி
* ஒரே round-trip-இல் balance, equity, credit
* Login, பெயர், server, நிறுவனம்
* Leverage மற்றும் வர்த்தக முறை (DEMO/REAL)
* நாணயம் மற்றும் server நேரம்

---

## Method கையொப்பம்

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message AccountSummaryRequest {
}
```

**Payload செய்தி:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `AccountSummaryData`

| புலம் | Proto Type | Python Type | விளக்கம் |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | கணக்கு எண் |
| `account_balance` | double | `float` | வைப்பு நாணயத்தில் balance (floating P/L சேராது) |
| `account_equity` | double | `float` | Equity = balance + திறந்த order-களின் floating P/L |
| `account_user_name` | string | `str` | கணக்கு உரிமையாளர் |
| `account_leverage` | int64 | `int` | Leverage (எ.கா. 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | Broker பெயர் |
| `account_currency` | string | `str` | வைப்பு நாணயம் (எ.கா. USD) |
| `server_time` | Timestamp | `datetime` | தற்போதைய server நேரம் |
| `server_time_utc` | Timestamp | `datetime` | UTC-இல் தற்போதைய server நேரம் |
| `account_credit` | double | `float` | வைப்பு நாணயத்தில் credit |
| `is_investor` | bool | `bool` | investor (படிக்க-மட்டும்) கடவுச்சொல்லுடன் இணைந்திருந்தால் True |
| `utc_server_time_shift_minutes` | int32 | `int` | UTC-இலிருந்து server நேர விலகல், நிமிடங்கள் |
| `server_utc_offset_seconds` | int32 | `int` | Server UTC offset, வினாடிகள் |
| `account_margin` | double | `float` | திறந்த order-களால் தற்போது பயன்படுத்தப்படும் margin |
| `account_margin_free` | double | `float` | புதிய order-களுக்குக் கிடைக்கும் free margin |
| `account_margin_level` | double | `float` | Margin level % = equity / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | Margin கணக்கீட்டு முறை |
| `account_trade_allowed` | bool | `bool` | கணக்கில் வர்த்தகம் அனுமதிக்கப்படுகிறதா |
| `account_trade_expert` | bool | `bool` | Expert/தானியங்கி வர்த்தகம் அனுமதிக்கப்படுகிறதா |

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `EnumAccountTradeMode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | Demo / பயிற்சிக் கணக்கு |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | Contest கணக்கு |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | Real (live) கணக்கு |

### `EnumAccountMarginMode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | Retail, netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | Exchange margin மாதிரி |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | Retail, hedging (வழக்கமான MT4) |

> Python-இல் pb2 module வழியாக மதிப்புகளை அணுகவும், எ.கா. `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **பல அழைப்புகளை விட ஒரே அழைப்பு சிறந்தது.** `account_summary()` balance, equity, margin, free margin மற்றும் margin level-ஐ ஒன்றாகத் திருப்பி அளிக்கிறது — இவற்றுக்காக பல அழைப்புகளாகப் பிரிக்க வேண்டாம்.
* **`balance` மற்றும் `equity`.** Balance திறந்த order-களைப் புறக்கணிக்கிறது; equity அவற்றின் floating P/L-ஐ உள்ளடக்குகிறது. திறந்த order இல்லாத கணக்கில் இரண்டும் சமம்; திறந்த order-கள் இருந்தால், `equity − balance` உங்கள் தற்போதைய floating P/L.
* **பணம் வைப்பு நாணயத்தில் உள்ளது.** ஒவ்வொரு பணப் புலமும் `account_currency`-இல் உள்ளது. மாற்றாமல் instrument-இன் quote நாணயத்துடன் கலக்க வேண்டாம்.
* **திறந்த order இல்லாதபோது `margin_level` 0** (பூஜ்ய margin-ஆல் வகுத்தல் 0 எனத் தெரிவிக்கப்படும்), எனவே stop-out வரம்புடன் ஒப்பிடும் முன் சரிபார்க்கவும்.
* **Server நேரம்.** `server_time` / `server_time_utc` protobuf Timestamp-கள் — `.ToDatetime()` பயன்படுத்தவும்; `server_utc_offset_seconds` broker-இன் offset-ஐத் தெரிவிக்கும்.
* **படிக்க-மட்டும் session-கள்.** `is_investor` true (investor கடவுச்சொல்) அல்லது `account_trade_allowed` false என்றால் வர்த்தக அழைப்புகள் நிராகரிக்கப்படும் — order வைக்கும் முன் இவற்றைச் சரிபார்க்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Session-தொடக்க banner

உங்கள் bot இணைக்கும்போது தெளிவான கணக்கு banner-ஐ அச்சிடுங்கள் — log-களுக்கும் சரிபார்ப்புக்கும் பயனுள்ளது.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" கணக்கு #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" Broker : {s.account_company_name}")
    print(f" Balance: {s.account_balance:,.2f} {s.account_currency}")
    print(f" Equity : {s.account_equity:,.2f}  (floating {floating:+,.2f})")
    print(f" Margin : பயன்பாடு {s.account_margin:,.2f} / கிடைக்கும் {s.account_margin_free:,.2f}")
    print(f" Leverage 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) வர்த்தகத்திற்கு முந்தைய risk வாயில்

கணக்கு உண்மையில் ஏற்க முடியாத வரை புதிய order-ஐத் திறக்க மறுங்கள் — ஒவ்வொரு நுழைவுக்கும் முன் அழைக்கும் பாதுகாப்பு.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("இந்தக் கணக்கில் வர்த்தகம் அனுமதிக்கப்படவில்லை (படிக்க-மட்டும் / முடக்கப்பட்டது).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Free margin மிகக் குறைவு: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # திறந்த order இல்லாதபோது margin_level 0 — margin பயன்பாட்டில் இருக்கும்போது மட்டுமே இதைச் செயல்படுத்தவும்
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Margin level மிகக் குறைவு: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# பயன்பாடு:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) Equity / drawdown கண்காணிப்பு

இடைவெளியில் equity-ஐ poll செய்து, session உச்சத்திலிருந்து drawdown வரம்பைக் கடக்கும்போது எச்சரிக்கை விடுங்கள்.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"equity={eq:,.2f} உச்சம்={peak:,.2f} drawdown={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[எச்சரிக்கை] drawdown {dd:.2f}% ≥ {max_dd_percent}% — risk-ஐக் குறைக்கப் பரிசீலிக்கவும்")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **Snapshot, stream அல்ல.** Equity/margin ஒரு குறிப்பிட்ட நேர வாசிப்பு — risk சரிபார்ப்பு அல்லது order-க்கு முன் மீண்டும் வினவுங்கள், காலப்போக்கில் cache செய்ய வேண்டாம்.
* **திறந்த order இல்லாதபோது `margin_level` == 0.** Level-ஐ stop-out/நுழைவு வரம்புடன் ஒப்பிடும் முன் `account_margin > 0` எனச் சரிபார்க்கவும்.
* **நாணயப் பொருத்தமின்மை.** அனைத்து பணப் புலங்களும் `account_currency`-இல் உள்ளன; instrument P/L-ஐ கணக்கு நாணயமாக மாற்றுவது உங்கள் பொறுப்பு.
* **படிக்க-மட்டும் / முடக்கப்பட்ட கணக்குகள்.** `is_investor` அல்லது `account_trade_allowed == False` என்றால் இந்த அழைப்பு வெற்றி பெற்றாலும் order-கள் நிராகரிக்கப்படும்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை (demo).** புலங்கள் நிரப்பப்பட்டுள்ளன; `account_currency` காலியாக இல்லை; திறந்த order இல்லாத கணக்கில் `equity == balance` மற்றும் `account_margin == 0`.
* **திறந்த order-களுடன்.** `equity != balance`, `account_margin > 0`, மேலும் `account_margin_level` நியாயமான சதவீதம்.
* **Risk வாயில்.** செயற்கை சுருக்கங்களுக்கு எதிராக `can_open()`-ஐ unit-test செய்யுங்கள் (குறைந்த free margin, investor session, வர்த்தகம் முடக்கப்பட்டது) மற்றும் அது மறுக்கிறது என உறுதிப்படுத்துங்கள்.

---

## 📚 மேலும் பார்க்க

* [வர்த்தக புள்ளிவிவரங்கள்](trade_stats.md)
* [உணரப்படாத P/L உச்ச/அடி மதிப்புகள்](trade_unrealized_pl.md)
* [Equity வளைவு](equity_history.md)
* [புள்ளிவிவரம் + Equity + வர்த்தகங்கள்](trade_stats_equity_history.md)

* **திரும்ப:** [கணக்குத் தகவல் — மேலோட்டம்](Account_Information.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
