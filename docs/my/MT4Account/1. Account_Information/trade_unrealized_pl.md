# မရရှိသေးသော P/L အစွန်းတန်ဖိုးများ

> ဖွင့်ထားသော order တစ်ခုချင်းစီအတွက် ၎င်းရောက်ရှိခဲ့သော **အကောင်းဆုံးနှင့် အဆိုးဆုံး floating P/L** (အချိန်တံဆိပ်များနှင့်အတူ) — ဂန္ထဝင် MFE / MAE excursion ဒေတာ။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.trade_unrealized_pl(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** ဖွင့်ထားသော order တစ်ခုချင်းစီအတွက် ဖွင့်ပြီးကတည်းက ရောက်ရှိခဲ့သော အများဆုံး အကျိုးရှိ (`max_unrealized_pl`) နှင့် အများဆုံး အကျိုးမရှိ (`min_unrealized_pl`) floating P/L၊ တစ်ခုစီတွင် အချိန်တံဆိပ် ပါသည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** MFE/MAE ခွဲခြမ်းစိတ်ဖြာခြင်း — ထွက်မီ အရောင်းအဝယ်များ သင့်ဘက်သို့ မည်မျှ ပြေးသည်၊ ပြန်တက်မီ မည်မျှ နက်နက် ကျသည်။
* **ဘယ်အချိန် သုံးမလဲ။** အမှန်တကယ် အပြုအမူမှ stop-loss / take-profit နေရာချထားမှုနှင့် trailing ယုတ္တိကို ချိန်ညှိရန်။

---

## 🎯 ရည်ရွယ်ချက်

* ဖွင့်ထားသော order တစ်ခုချင်းစီ ရောက်ရှိခဲ့သော အမြတ်အမြင့်ဆုံးကို ကြည့်ရန် (MFE)
* ဖွင့်ထားသော order တစ်ခုချင်းစီ ရှင်သန်ခဲ့သော အနက်ဆုံး drawdown ကို ကြည့်ရန် (MAE)
* အစွန်းတန်ဖိုး နှစ်ခုလုံး၏ အချိန်တံဆိပ်များ (ဆာဗာနှင့် UTC)
* ဒေတာအခြေခံ SL/TP နှင့် trailing ဆုံးဖြတ်ချက်များကို မောင်းနှင်ရန်

---

## Method လက်မှတ်

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 စတင်ချိန်၊ ဗလာ = မှတ်တမ်းအပြည့်
  string from_utc = 2;   // UTC ဖြင့် ISO-8601 စတင်ချိန်
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // အမြတ်အမြင့်ဆုံး ရောက်ရှိချိန်
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — အကောင်းဆုံး floating P/L
  Timestamp min_unrealized_time = 6;      // အနက်ဆုံး အရှုံး ရောက်ရှိချိန်
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — အဆိုးဆုံး floating P/L
}
```

---

## 🔽 ထည့်သွင်းမှု

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `from_time` | datetime၊ ရွေးချယ်နိုင် | ဝင်းဒိုး၏ အစ၊ ISO-8601 စာကြောင်းအဖြစ် စီစဉ်သည်။ မှတ်တမ်းအပြည့်အတွက် ချန်လှပ်ပါ။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် ပကတိ UTC နောက်ဆုံးအချိန်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးမှု — `TradeUnrealizedPLData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | excursion ဒေတာပါသော order တစ်ခုလျှင် တစ်ခု |

`TradeUnrealizedExtremaData` တစ်ခုစီ:

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `ticket` | `int` | Order ticket |
| `symbol` | `str` | သင်္ကေတ |
| `max_unrealized_pl` | `float` | **MFE** — ရောက်ရှိခဲ့သော အမြင့်ဆုံး floating P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE ဖြစ်ပွားချိန် (ဆာဗာ / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — ရောက်ရှိခဲ့သော အနိမ့်ဆုံး floating P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE ဖြစ်ပွားချိန် (ဆာဗာ / UTC) |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **MFE နှင့် MAE။** `max_unrealized_pl` သည် အရောင်းအဝယ် မည်မျှ ကောင်းခဲ့သည် (Maximum Favorable Excursion)၊ `min_unrealized_pl` သည် မည်မျှ ဆိုးခဲ့သည် (Maximum Adverse Excursion)။ နှစ်ခုလုံးသည် order ဖွင့်ထားစဉ် မြင်ရသော *floating* တန်ဖိုးများ ဖြစ်ပြီး ရရှိပြီး ရလဒ် မဟုတ်ပါ။
* **Stop အရွယ်အစား သတ်မှတ်ရန် သုံးပါ။** အနိုင်ရသူများသည် ပုံမှန်အားဖြင့် ပြေးမီ −15 pips (MAE) အထိ ကျလျှင် −10 pip stop သည် ကျဉ်းလွန်းသည်။ MFE သည် သင့်အမှန်တကယ် ထွက်ခွာမှုထက် များစွာ ကျော်လျှင် သင့် TP သည် ငွေကို စားပွဲပေါ်တွင် ချန်ထားနေသည်။
* **လက္ခဏာများ အရေးကြီးသည်။** `max_unrealized_pl` သည် ပုံမှန်အားဖြင့် ≥ 0 နှင့် `min_unrealized_pl` သည် ပုံမှန်အားဖြင့် ≤ 0 ဖြစ်သော်လည်း အမြတ်မရခဲ့သော အရောင်းအဝယ်တွင် အနုတ် MFE ရှိနိုင်သည် — အပေါင်းဖြစ်မည်ဟု မယူဆပါနှင့်။
* **အချိန်တံဆိပ်များသည် protobuf Timestamp များ ဖြစ်သည်** — `.ToDatetime()` ဖြင့် ပြောင်းပါ။
* **`from_time` သည် အစုကို ကန့်သတ်သည်**၊ ရရှိနိုင်သမျှ အားလုံးအတွက် ချန်လှပ်ပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) MFE / MAE ဇယား

Order တစ်ခုချင်းစီအတွက် သင့်ဘက်သို့ မည်မျှ ပြေးသည်နှင့် မည်မျှ နက်နက် ကျသည်ကို ပြပါ။

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Ticket':>10} {'သင်္ကေတ':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) ကျွန်ုပ်၏ stop များ ကျဉ်းလွန်းခဲ့သလား။

ပထမ ရေအောက်သို့ ရောက်ခဲ့သော အနိုင်ရသူများကို ရှာပါ — ၎င်းတို့၏ MAE သည် အမှန်တကယ် လိုအပ်ခဲ့သော stop အကွာအဝေးကို ပြောပြသည်။

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # အနက်ဆုံးကို ရှေ့တွင်
    print(f"order {len(deep)} ခုသည် ယခုမတိုင်မီ {threshold:.2f} အောက်သို့ ကျခဲ့သည်:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} အချိန် {when:%Y-%m-%d %H:%M}")
```

### 3) အမြတ် ပြန်ပေးခြင်း ရှာဖွေကိရိယာ

ခိုင်မာသော အမြင့်ဆုံးသို့ ရောက်ခဲ့သော order များကို မီးမောင်းထိုးပြပါ — trailing stop သို့မဟုတ် စောသော TP က ပိုမို သော့ခတ်နိုင်မည့် ကိုယ်စားလှယ်များ။

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: အမြင့်ဆုံး {e.max_unrealized_pl:.2f} "
                  f"(အဆိုးဆုံး {e.min_unrealized_pl:.2f}) — ထွက်ခွာ/trailing ကို ပြန်စစ်ပါ")
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **ဖွင့်ထားသော order များသာ။** ဤအစွန်းတန်ဖိုးများသည် လက်ရှိ ဖွင့်ထားသော order များ၏ ယခုအထိ ခရီးကို ဖော်ပြသည်၊ ပိတ်ပြီးသော အရောင်းအဝယ် ရလဒ်များအတွက် [orders_history](../2. Orders_History/orders_history.md) သို့မဟုတ် [trade_stats](trade_stats.md) ကို သုံးပါ။
* **Floating ဖြစ်ပြီး ရရှိပြီး မဟုတ်။** MFE မြင့်ခြင်းသည် သင် ဖမ်းယူခဲ့သည်ဟု မဆိုလိုပါ — ၎င်းသည် အမြတ်ပြန်ပေးခြင်း စစ်ဆေးမှု၏ အဓိကအချက် ဖြစ်သည်။
* **Order မဖွင့်ထားလျှင် ဗလာ။** ဖွင့်ထားသော order မရှိလျှင် `extrema` သည် ဗလာ ဖြစ်သည် — သုည အခြေအနေကို ကိုင်တွယ်ပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **Order ဖွင့်ထားလျှင်။** `extrema` သည် ဗလာမဟုတ်၊ အချက်တစ်ခုစီတွင် `max_unrealized_pl >= min_unrealized_pl`။
* **Order မဖွင့်ထားသော အကောင့်။** အမှားမရှိဘဲ ဗလာ `extrema` စာရင်းကို ပြန်ပေးသည်။
* **အချိန်တံဆိပ် ကျိုးကြောင်းဆီလျော်မှု။** `min_unrealized_time` / `max_unrealized_time` ကို ပြောင်းသော datetime များသည် order ၏ ဖွင့်ချိန်နောက်တွင် ကျရောက်သည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [အကောင့်အကျဉ်းချုပ်](account_summary.md)
* [အရောင်းအဝယ်စာရင်းအင်း](trade_stats.md)
* [Equity မျဉ်းကွေး](equity_history.md)
* [စာရင်းအင်း + Equity + အရောင်းအဝယ်များ](trade_stats_equity_history.md)

* **ပြန်သွားရန်:** [အကောင့်အချက်အလက် — ခြုံငုံသုံးသပ်ချက်](Account_Information.Overview.md) · [MT4Account — အဓိကခြုံငုံသုံးသပ်ချက်](../MT4Account.Master.Overview.md)
