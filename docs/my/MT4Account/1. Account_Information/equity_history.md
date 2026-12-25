# Equity မျဉ်းကွေး

> လက်ရှိ drawdown များပါသော balance/equity အမှတ်များ၏ အချိန်စဉ် — ဇယားဆွဲရန် သို့မဟုတ် ထုတ်ယူရန် အဆင်သင့် ဖြစ်သော သင့် equity မျဉ်းကွေး။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** အချိန်အစဉ်အလိုက် အမှတ်စာရင်း၊ အမှတ်တစ်ခုစီတွင် balance၊ equity၊ လက်ရှိ drawdown များနှင့် ထိုအချိန်၏ ငွေသားစီးဆင်းမှု ပါသည်။
* **ဘာကြောင့် လိုအပ်သလဲ။** equity မျဉ်းကွေးကို ပုံဆွဲရန်၊ အများဆုံး drawdown ကို တိုင်းရန်၊ သို့မဟုတ် စွမ်းဆောင်ရည်ကို spreadsheet သို့ ထုတ်ယူရန်။
* **ဘယ်အချိန် သုံးမလဲ။** အစီရင်ခံခြင်း၊ ဇယားဆွဲခြင်း၊ drawdown ခွဲခြမ်းစိတ်ဖြာခြင်း။

---

## 🎯 ရည်ရွယ်ချက်

* အချိန်နှင့်အမျှ balance နှင့် equity (မျဉ်းကွေး)
* လက်ရှိ balance/equity drawdown များ (ငွေပမာဏနှင့် %)
* အမှတ်တစ်ခုစီ၏ ရရှိပြီး / မရရှိသေးသော P/L နှင့် ငွေသားစီးဆင်းမှု
* ဇယားများ၊ CSV ထုတ်ယူမှုများနှင့် risk အစီရင်ခံစာများအတွက် ဒေတာပေးရန်

---

## Method လက်မှတ်

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 စတင်ချိန်၊ ဗလာ = မှတ်တမ်းအပြည့်
  string from_utc = 2;          // UTC ဖြင့် ISO-8601 စတင်ချိန်
  bool exclude_same_bars = 3;   // ဆက်တိုက် တူညီသော အမှတ်များကို ပေါင်းစည်းရန်
}
```

**Payload မက်ဆေ့ချ်:**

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
  double balance_drawdown_relative = 6;   // ရာခိုင်နှုန်း
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // ရာခိုင်နှုန်း
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // ဤအမှတ်တွင် အပ်ငွေ/ထုတ်ငွေ
}
```

---

## 🔽 ထည့်သွင်းမှု

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `from_time` | datetime၊ ရွေးချယ်နိုင် | ဝင်းဒိုး၏ အစ၊ ISO-8601 စာကြောင်းအဖြစ် စီစဉ်သည်။ မှတ်တမ်းအပြည့်အတွက် ချန်လှပ်ပါ။ |
| `exclude_same_bars` | bool၊ ရွေးချယ်နိုင် | payload ကို ကျုံ့ရန် ဆက်တိုက် တူညီသော အမှတ်များကို ပေါင်းစည်းပါ။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် ပကတိ UTC နောက်ဆုံးအချိန်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးမှု — `EquityHistoryData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | အချိန်အစဉ်အလိုက် equity မျဉ်းကွေး အမှတ်များ |

`EquityPointData` တစ်ခုစီ:

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | အမှတ်၏ အချိန်တံဆိပ် (ဆာဗာ / UTC) |
| `balance` | `float` | ဤအမှတ်ရှိ balance |
| `equity` | `float` | ဤအမှတ်ရှိ equity |
| `balance_drawdown_raw` / `_relative` | `float` | Balance drawdown (ငွေပမာဏ / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Equity drawdown (ငွေပမာဏ / %) |
| `realized_pl` | `float` | ဤအမှတ်အထိ ရရှိပြီး P/L |
| `unrealized_pl` | `float` | ဤအမှတ်ရှိ floating P/L |
| `cash_flow` | `float` | ဤအမှတ်တွင် သက်ရောက်သော အပ်ငွေ/ထုတ်ငွေ |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **Drawdown များကို ကြိုတင်တွက်ထားသည်။** လက်ရှိ အမြင့်ဆုံးကို ကိုယ်တိုင် တွက်ချက်ရန် မလိုပါ — `equity_drawdown_relative` သည် အမှတ်တစ်ခုစီတွင် high-water mark အောက် ရာခိုင်နှုန်း ဖြစ်ပြီးသား ဖြစ်သည်။
* **`cash_flow` သည် အပ်ငွေကို အရောင်းအဝယ်မှ ခွဲခြားသည်။** `balance` ခုန်တက်ပြီး `cash_flow` ကိုက်ညီလျှင် ၎င်းသည် အရောင်းအဝယ် မဟုတ်ဘဲ အပ်ငွေ/ထုတ်ငွေ ဖြစ်သည် — အရောင်းအဝယ် စွမ်းဆောင်ရည် တိုင်းသောအခါ ဖယ်ထုတ်ပါ။
* **ဤ payload သည် ကြီးမားနိုင်သည်။** ကြာရှည်အသုံးပြုသော အကောင့်တွင် အမှတ်များစွာ ရှိသည်၊ ဝင်းဒိုးကို ကန့်သတ်ရန် `from_time` ပေးပါ နှင့်/သို့မဟုတ် ပြားနေသော အပိုင်းများကို ဖယ်ရန် `exclude_same_bars=True` သုံးပါ။
* **အချိန်တံဆိပ်များသည် protobuf Timestamp များ ဖြစ်သည်** — `.ToDatetime()` ဖြင့် ပြောင်းပါ။
* **[trade_stats](trade_stats.md) နှင့် တွဲသုံးနိုင်သည်။** ခေါင်းစီးအချိုးများအတွက် `trade_stats` နှင့် မျဉ်းကွေးအတွက် `equity_history` ကို သုံးပါ၊ သို့မဟုတ် နှစ်ခုလုံးကို တစ်ပြိုင်နက် ရယူရန် [trade_stats_equity_history](trade_stats_equity_history.md) ကို သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) မျဉ်းကွေးကို CSV သို့ ထုတ်ယူရန်

spreadsheet သို့မဟုတ် notebook တွင် ဇယားဆွဲနိုင်ရန် equity မျဉ်းကွေးကို ထုတ်ပါ။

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
    print(f"အမှတ် {len(data.points)} ခု ရေးပြီး -> {path}")
```

### 2) မျဉ်းကွေးမှ အများဆုံး drawdown

equity drawdown အနက်ဆုံးနှင့် ၎င်းဖြစ်ပွားချိန်ကို ရှာပါ။

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("equity မှတ်တမ်း မရှိပါ")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"အများဆုံး equity drawdown: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) အချိန် {when:%Y-%m-%d %H:%M} UTC")
```

### 3) အရောင်းအဝယ်ရလဒ်သာ (အပ်ငွေ ဖယ်ထုတ်ခြင်း)

`cash_flow` ကို သုံး၍ အရောင်းအဝယ် စွမ်းဆောင်ရည်ကို အပ်ငွေ/ထုတ်ငွေမှ ခွဲပါ။

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"balance {start:,.2f} -> {end:,.2f} | အပ်ငွေ/ထုတ်ငွေ {net_cash:+,.2f} "
          f"| အရောင်းအဝယ် P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **Payload ကြီးမားခြင်း။** မှတ်တမ်းအပြည့်သည် ကြီးနိုင်သည် — `from_time` နှင့်/သို့မဟုတ် `exclude_same_bars=True` ဖြင့် ကန့်သတ်ပါ၊ အမှတ်တိုင်းအစား အရေအတွက်ကို ပရင့်ထုတ်ပါ။
* **အပ်ငွေသည် ကုန်ကြမ်း balance ကွာခြားချက်ကို လွဲစေသည်။** အရောင်းအဝယ် P/L ကို အကောင့်ငွေဖြည့်ခြင်းမှ ခွဲရန် `cash_flow` ကို သုံးပါ။
* **မှတ်တမ်း ဗလာ။** အကောင့်အသစ်သည် ဗလာ `points` စာရင်းကို ပြန်ပေးသည် — `points[0]` / `points[-1]` ကို အညွှန်းမလုပ်မီ စစ်ဆေးပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ပုံမှန်လမ်းကြောင်း (မှတ်တမ်းရှိသော demo)။** `points` သည် ဗလာမဟုတ်ပြီး အချိန်အလိုက် စီထားသည်၊ အမှတ်တိုင်းတွင် `equity_drawdown_relative >= 0`။
* **`exclude_same_bars`။** ပေါင်းစည်းထားသော ခေါ်ဆိုမှုသည် အပြည့်အစုံ ခေါ်ဆိုမှုထက် အမှတ် ပိုမများပါ။
* **ဝင်းဒိုးကန့်သတ်ခြင်း။** မကြာသေးသော `from_time` သည် မှတ်တမ်းအပြည့်ထက် အမှတ် နည်းနည်း ပြန်ပေးသည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [အကောင့်အကျဉ်းချုပ်](account_summary.md)
* [အရောင်းအဝယ်စာရင်းအင်း](trade_stats.md)
* [မရရှိသေးသော P/L အစွန်းတန်ဖိုးများ](trade_unrealized_pl.md)
* [စာရင်းအင်း + Equity + အရောင်းအဝယ်များ](trade_stats_equity_history.md)

* **ပြန်သွားရန်:** [အကောင့်အချက်အလက် — ခြုံငုံသုံးသပ်ချက်](Account_Information.Overview.md) · [MT4Account — အဓိကခြုံငုံသုံးသပ်ချက်](../MT4Account.Master.Overview.md)
