# Quote မှတ်တမ်း (OHLC)

> အချိန်အပိုင်းအခြားအတွင်း symbol နှင့် timeframe အတွက် OHLC bar မှတ်တမ်း — ဇယား၊ indicator နှင့် backtest အတွက် ဖယောင်းတိုင်များ။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.quote_history(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** ရွေးချယ်ထားသော timeframe တွင် symbol တစ်ခုအတွက် `from_time` နှင့် `to_time` ကြားရှိ OHLC bar စာရင်း။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** ဇယားဆွဲခြင်း၊ indicator များ (SMA/ATR/…) နှင့် backtest များအတွက်။
* **မည်သည့်အခါ သုံးရမည်နည်း။** တစ်ခုတည်းသော live ဈေးနှုန်းအစား ဖယောင်းတိုင်များ လိုအပ်သော ခွဲခြမ်းစိတ်ဖြာမှုတိုင်း။

---

## 🎯 ရည်ရွယ်ချက်

* timeframe အတွက် OHLC bar များ (M1 … MN1)
* from/to အချိန်အပိုင်းအခြားဖြင့် ကန့်သတ်ထားသည်
* bar တစ်ခုချင်းစီ၏ tick volume နှင့် spread
* indicator၊ ဇယားနှင့် backtest များကို ကျွေးခြင်း

---

## နည်းလမ်း လက်မှတ်

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase ကို သတိပြုပါ
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbol` | `str` | Symbol အမည်။ |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | Bar timeframe (`QH_PERIOD_*`)။ |
| `from_time` | datetime | အပိုင်းအခြား၏ အစ (UTC)။ |
| `to_time` | datetime | အပိုင်းအခြား၏ အဆုံး (UTC)။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` bar စာရင်း:

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Bar ဖွင့်ချိန် (server / UTC) |
| `open` / `high` / `low` / `close` | `float` | OHLC ဈေးနှုန်းများ |
| `tick_volume` | `int` | Bar အတွင်း tick အရေအတွက် |
| `real_volume` | `int` | တကယ့် volume (broker က မပေးပါက 0) |
| `spread` | `int` | Bar ရှိ spread၊ point ယူနစ် |
| `symbol` | `str` | Symbol |
| `index` | `int` | စီးရီးအတွင်း bar အညွှန်း |

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — ထည့်သွင်းချက် `timeframe`

| ကိန်းသေ | အဓိပ္ပာယ် |
|----------|---------|
| `QH_PERIOD_M1` | ၁ မိနစ် |
| `QH_PERIOD_M5` | ၅ မိနစ် |
| `QH_PERIOD_M15` | ၁၅ မိနစ် |
| `QH_PERIOD_M30` | ၃၀ မိနစ် |
| `QH_PERIOD_H1` | ၁ နာရီ |
| `QH_PERIOD_H4` | ၄ နာရီ |
| `QH_PERIOD_D1` | ၁ ရက် |
| `QH_PERIOD_W1` | ၁ ပတ် |
| `QH_PERIOD_MN1` | ၁ လ |

> `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` မှတစ်ဆင့် ဝင်ရောက်ပါ။ (မှတ်ချက်: ဤသည်မှာ နည်းလမ်းက မျှော်လင့်သော
> `market_info` enum ဖြစ်သည် — သီးခြား `quote_history` module မှ
> အမည်ဆင်သော `QHB_PERIOD_*` မဟုတ်ပါ။)

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **မှန်ကန်သော enum ကို သုံးပါ။** နည်းလမ်းသည် `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`) ကို မျှော်လင့်သည်။ အခြား module မှ တန်ဖိုး ပို့ပါက မကိုက်ညီပါ။
* **`from_time` / `to_time` လိုအပ်သည်** နှင့် ၎င်းတို့သည် datetime (UTC) ဖြစ်သည် — အပိုင်းအခြားသည် ပြန်ရမည့် bar အရေအတွက်ကို ကန့်သတ်သည်။
* **`tick_volume` နှင့် `real_volume`။** FX တွင် broker အများစုသည် tick volume ကို အစီရင်ခံသည်၊ `real_volume` သည် မကြာခဏ 0 ဖြစ်သည်။
* **Bar များကို `time` အလိုက် စီထားသည်**၊ `index` သည် စီးရီးအတွင်း ၎င်းတို့၏ နေရာဖြစ်သည်။
* **live ဈေးနှုန်း တစ်ခုအတွက်** [quote](quote.md) ကို သုံးပါ၊ live stream အတွက် [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ကို သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) နောက်ဆုံး နာရီ bar N ခု ရယူခြင်း

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"H1 bar {len(bars)} ခု")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) ပိတ်ဈေးများ၏ ရိုးရှင်းသော ရွေ့လျားပျမ်းမျှ

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) ပျမ်းမျှ နေ့စဉ် အပိုင်းအခြား (နောက်ဆုံး ၁၄ ရက်)

နေ့စဉ် bar များမှ ATR ပုံစံ မတည်ငြိမ်မှုကို အမြန်ဖတ်ခြင်း။

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **မှားသော timeframe enum။** `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` ကို သုံးပါ — အခြား module မှ `QHB_PERIOD_*` မဟုတ်ပါ။
* **အပိုင်းအခြား ကျယ်လွန်းခြင်း။** ရှည်သော အပိုင်းအခြားပေါ်တွင် ကျဉ်းသော timeframe သည် bar အများအပြား ပြန်ပေးသည် — လိုအပ်သည့် ပြတင်းပေါက်သာ ကန့်သတ်ပါ။
* **နောက်ဆုံး bar မပြည့်သေးခြင်း။** အသစ်ဆုံး bar သည် ဖွဲ့စည်းနေဆဲ ဖြစ်နိုင်သည်၊ ယာယီဟု ယူဆပါ။
* **ရလဒ် ဗလာ။** စနေ/တနင်္ဂနွေ၊ အားလပ်ရက် သို့မဟုတ် session ပြင်ပ အပိုင်းအခြားသည် bar နည်းနည်း သို့မဟုတ် မရှိဘဲ ပြန်နိုင်သည် — အညွှန်းမပြုမီ စစ်ဆေးပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ပုံမှန်လမ်းကြောင်း။** နောက်ဆုံး ၄၈ နာရီအတွင်း H1 သည် `high >= low` နှင့် `low <= close <= high` ရှိသော သင့်လျော်သော bar အရေအတွက်ကို ပြန်ပေးသည်။
* **အစီအစဉ်။** Bar များသည် `time` အလိုက် တက်နေသည်၊ နောက်ဆုံး bar ၏ အချိန်သည် ယခုနှင့် နီးသည်။
* **Timeframe အတိုင်းအတာ။** ၁၄ ရက်အတွင်း D1 သည် bar ~၁၀–၁၄ ခု (ကုန်သွယ်ရက်များ) ပြန်ပေးပြီး H1 ထက် အများကြီး နည်းသည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [နောက်ဆုံး Quote](quote.md)
* [Quote များစွာ](quote_many.md)
* [On Symbol Tick (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
