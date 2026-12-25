# Quote များစွာ

> ခေါ်ဆိုမှု တစ်ကြိမ်တည်းဖြင့် symbol များစွာ၏ နောက်ဆုံး quote များ။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.quote_many(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** အစုလိုက် ဈေးနှုန်း ဖတ်ခြင်း — ခေါ်ဆိုမှု တစ်ကြိမ်က တောင်းဆိုထားသော symbol တစ်ခုချင်းစီအတွက် `QuoteData` ကို ပြန်ပေးသည်။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** [quote](quote.md) ကို N ကြိမ် ခွဲခေါ်မည့်အစား အစုတစ်ခုအတွက် ခေါ်ဆိုမှု တစ်ကြိမ်တည်း။
* **မည်သည့်အခါ သုံးရမည်နည်း။** ဒက်ရှ်ဘုတ်များ၊ symbol များစွာ strategy များ၊ ဆက်စပ်မှု/spread စစ်ဆေးမှုများ။

---

## 🎯 ရည်ရွယ်ချက်

* symbol စာရင်းအတွက် တစ်ပြိုင်နက် quote များ
* [quote](quote.md) ကို loop ပတ်ခြင်းထက် ခေါ်ဆိုမှု အရေအတွက် လျော့နည်းခြင်း
* တစ်ခုချင်း quote နှင့် တူညီသော symbol တစ်ခုချင်းစီ အကွက်များ

---

## နည်းလမ်း လက်မှတ်

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // symbol တစ်ခုလျှင် QuoteData တစ်ခု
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

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbols` | `list[str]` | Symbol အမည်များ၊ ဥပမာ `["EURUSD", "GBPUSD"]`။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `QuoteManyData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | တောင်းဆိုထားသော symbol တစ်ခုလျှင် quote တစ်ခု |

`QuoteData` တစ်ခုချင်းစီတွင် `symbol`၊ `bid`၊ `ask`၊ `high`၊ `low`၊ `date_time` / `date_time_utc` ပါသည် — အကွက် အသေးစိတ်အတွက် [quote](quote.md) ကို ကြည့်ပါ။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **loop ထက် ဤနည်းကို ဦးစားပေးပါ။** symbol များစွာအတွက် `quote_many` တစ်ကြိမ်သည် `quote` ကို N ကြိမ် ခေါ်ခြင်းထက် ပိုကောင်းသည် — ခေါ်ဆိုမှု လျော့နည်းပြီး တူညီသော ဓာတ်ပုံရိုက်ချက် ရသည်။
* **နေရာမဟုတ်ဘဲ `symbol` ဖြင့် ကိုက်ညီပါ။** တုံ့ပြန်မှု အစီအစဉ်သည် တောင်းဆိုမှု အစီအစဉ်နှင့် တူမည်ဟု မယူဆဘဲ `q.symbol` ဖြင့် ရလဒ်ကို အညွှန်းပြုပါ။
* **တစ်ခုချင်း quote နှင့် ပုံစံတူသည်** — spread သည် `ask − bid` ဖြစ်ပြီး အချိန်များသည် protobuf Timestamp များဖြစ်သည်။
* **အစုကြီးများ။** symbol များစွာ တောင်းဆိုခြင်း အဆင်ပြေသော်လည်း တကယ်သုံးမည့် စာရင်းသာ ထားပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) အစုတစ်ခု၏ quote ကို dict အဖြစ် ထည့်ခြင်း

အစီအစဉ်နှင့် မသက်ဆိုင်ဘဲ ရှာဖွေနိုင်ရန် symbol ဖြင့် အညွှန်းပြုပါ။

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) Spread အလိုက် symbol များကို အဆင့်သတ်မှတ်ခြင်း

ယခု ဝင်ရောက်ရန် အသက်သာဆုံး/အဈေးအကြီးဆုံး ကိရိယာများကို ရှာပါ။

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) စောင့်ကြည့်စာရင်း ဓာတ်ပုံရိုက်ချက်ကို ပြန်လည်ရယူခြင်း

ဒက်ရှ်ဘုတ် tick အတွက် စောင့်ကြည့်စာရင်း တစ်ခုလုံးကို တစ်ပြိုင်နက် ဆွဲယူပါ။

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **အစီအစဉ်ကို မယူဆပါနှင့်။** `q.symbol` ဖြင့် ရလဒ်များကို မြေပုံဆွဲပါ၊ တုံ့ပြန်မှု စာရင်းသည် တောင်းဆိုမှု အစီအစဉ်ကို မလိုက်နိုင်ပြီး မသိသော symbol များကို ချန်ထားနိုင်သည်။
* **ဓာတ်ပုံရိုက်ချက်သာဖြစ်ပြီး stream မဟုတ်ပါ။** ဆက်တိုက် အပ်ဒိတ်အတွက် symbol စာရင်းနှင့်အတူ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ကို သုံးပါ။
* **Spread သည် symbol အလိုက် ကွာခြားသည်။** pip အရွယ်အစား မတူသော ကိရိယာများအကြား အဆင့်သတ်မှတ်ရာတွင် pip ဖြင့် နှိုင်းယှဉ်ပါ ([symbol_params_many](symbol_params_many.md) မှတစ်ဆင့်)။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **လွှမ်းခြုံမှု။** မှန်ကန်သော symbol ၃ ခု တောင်းဆိုပါက quote အများဆုံး ၃ ခု ပြန်ပေးသည်၊ `symbol` တစ်ခုချင်းစီသည် တောင်းဆိုထားသော အရာများထဲမှ တစ်ခုဖြစ်သည်။
* **အစီအစဉ်နှင့် မသက်ဆိုင်မှု။** dict တည်ဆောက်ပြီး တုံ့ပြန်မှု အစီအစဉ် မည်သို့ပင်ဖြစ်စေ အမည်ဖြင့် ရှာဖွေမှု အောင်မြင်ကြောင်း အတည်ပြုပါ။
* **တစ်ခုချင်း quote နှင့် တူညီမှု။** symbol တစ်ခု၏ `quote_many` အကြောင်းအရာသည် တစ်ချိန်တည်းတွင် ခွဲခေါ်သော [quote](quote.md) နှင့် ကိုက်ညီသည် (tick ဆူညံသံအတွင်း)။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [နောက်ဆုံး Quote](quote.md)
* [Quote မှတ်တမ်း (OHLC)](quote_history.md)
* [On Symbol Tick (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
