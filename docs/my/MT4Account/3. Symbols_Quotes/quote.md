# နောက်ဆုံး Quote

> symbol တစ်ခုအတွက် နောက်ဆုံး quote — bid၊ ask၊ နေ့စဉ် အမြင့်/အနိမ့်နှင့် အချိန်တံဆိပ်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.quote(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 အဓိကအချက်များ

* **၎င်းသည် အဘယ်နည်း။** symbol တစ်ခုအတွက် တစ်ကြိမ်တည်း ဈေးနှုန်း ဖတ်ခြင်း: လက်ရှိ `bid`/`ask`၊ session `high`/`low` နှင့် quote အချိန်။
* **အဘယ်ကြောင့် လိုအပ်သနည်း။** order တင်ခြင်း သို့မဟုတ် စီမံခြင်းမပြုမီ ဈေးကွက်ကို ဖတ်ရန်။
* **မည်သည့်အခါ သုံးရမည်နည်း။** တစ်ကြိမ်ဖတ်ခြင်းများ။ ဆက်တိုက် ဒေတာလိုပါက [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ကို သုံးပါ။

---

## 🎯 ရည်ရွယ်ချက်

* symbol အတွက် လက်ရှိ bid / ask
* Session အမြင့် / အနိမ့်
* Quote အချိန်တံဆိပ် (server / UTC)
* Spread တွက်ချက်ခြင်းနှင့် ကုန်သွယ်နိုင်မှု စစ်ဆေးခြင်း

---

## နည်းလမ်း လက်မှတ်

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**တောင်းဆိုချက် မက်ဆေ့ချ်:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // session အမြင့်
  double low = 6;       // session အနိမ့်
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ထည့်သွင်းချက်

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `symbol` | `str` | Symbol အမည်၊ ဥပမာ `"EURUSD"`။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် UTC အချိန်ကန့်သတ်ချက်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | တောင်းဆိုမှုကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးချက် — `QuoteData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` | `float` | လက်ရှိ bid (bid ဖြင့် ရောင်းသည်) |
| `ask` | `float` | လက်ရှိ ask (ask ဖြင့် ဝယ်သည်) |
| `high` / `low` | `float` | Session အမြင့် / အနိမ့် |
| `date_time` / `date_time_utc` | `datetime` | Quote အချိန် (server / UTC) |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **Spread = `ask − bid`။** ဈေးနှုန်းယူနစ်ဖြင့် ဖြစ်သည်၊ pip ဖြင့် ဖော်ပြရန် symbol ၏ pip အရွယ်အစားဖြင့် စားပါ။
* **ask ဖြင့် ဝယ်၊ bid ဖြင့် ရောင်း။** market buy သည် `ask` အနီးတွင် ပြည့်သည်၊ market sell သည် `bid` အနီးတွင် ပြည့်သည် — spread သည် ဝင်ရောက်ချိန်၏ ချက်ချင်း ကုန်ကျစရိတ်ဖြစ်သည်။
* **အချိန်အကွက်မှာ `date_time` ဖြစ်သည်** (`time` မဟုတ်)။ ၎င်းသည် protobuf Timestamp ဖြစ်သည် — `.ToDatetime()` ဖြင့် ပြောင်းပါ။
* **ခေါ်ဆိုမှု တစ်ကြိမ်လျှင် symbol တစ်ခု။** symbol များစွာအတွက် [quote_many](quote_many.md) ကို သုံးပါ၊ live stream အတွက် [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ကို သုံးပါ။
* **Market Watch။** broker က ဈေးနှုန်း မပေးပါက symbol ကို ဦးစွာ ရွေးချယ်ရန် လိုနိုင်သည် — [symbol_select](symbol_select.md) ကို ကြည့်ပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Bid / ask / spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) Spread ကျဉ်းမှသာ ကုန်သွယ်ခြင်း

ဝင်ရောက်မီ ခေါ်သော စစ်ဆေးချက် — spread ပုံမှန်မဟုတ်ဘဲ ကျယ်နေချိန် (သတင်း၊ ငွေဖြစ်လွယ်မှု နည်းသော အချိန်များ) တွင် ဝင်ရောက်မှုကို ကျော်ပါ။

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — ဝင်ရောက်မှု ကျော်မည်")
        return False
    return True

# အသုံးပြုပုံ: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) ယနေ့ အပိုင်းအခြားတွင် ဈေးနှုန်း မည်သည့်နေရာတွင် ရှိသနည်း?

လက်ရှိ mid ကို session အမြင့်/အနိမ့်အတွင်း နေရာချပါ (0% = အနိမ့်၊ 100% = အမြင့်)။

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} သည် [{q.low:.5f}, {q.high:.5f}] အတွင်း -> အပိုင်းအခြား၏ {pct:.0f}%")
    return pct
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **ဓာတ်ပုံရိုက်ချက်သာဖြစ်ပြီး stream မဟုတ်ပါ။** quote သည် ခေါ်ဆိုချိန်၏ ဈေးနှုန်းဖြစ်သည်၊ ကျဉ်းသော loop ဖြင့် ထပ်ခါတလဲလဲ မမေးပါနှင့် — live အပ်ဒိတ်အတွက် [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ကို သုံးပါ။
* **Spread သည် ဈေးနှုန်းယူနစ်ဖြစ်သည်။** symbol များအကြား နှိုင်းယှဉ်မီ symbol ၏ pip အရွယ်အစားဖြင့် pip သို့ ပြောင်းပါ ([symbol_params_many](symbol_params_many.md) ကို ကြည့်ပါ)။
* **မရွေးချယ်ရသေးသော symbol များ။** အချို့ broker များသည် symbol ကို Market Watch တွင် မထည့်မချင်း error သို့မဟုတ် ဈေးနှုန်းဗလာ ပြန်ပေးသည်။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ပုံမှန်လမ်းကြောင်း။** `ask >= bid`၊ နှစ်ခုစလုံး အပေါင်း၊ session အတွင်း `low <= bid <= high` (ခန့်မှန်းခြေ)။
* **မသိသော symbol။** မရှိသော အမည်သည် တိတ်ဆိတ်စွာ သုည မဟုတ်ဘဲ `ApiExceptionMT4` ကို ပေါ်စေသည်။
* **Spread တံခါး။** `spread_ok()` သည် `max_spread` အလွန်သေးပါက False ပြန်ပေးပြီး ရက်ရောပါက True ပြန်ပေးသည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Quote များစွာ](quote_many.md)
* [Quote မှတ်တမ်း (OHLC)](quote_history.md)
* [On Symbol Tick (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **ပြန်သွားရန်:** [Symbol နှင့် Quote — အကျဉ်းချုပ်](Symbols_Quotes.Overview.md) · [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
