# စာရင်းအင်း + Equity + အရောင်းအဝယ်များ

> စာရင်းအင်း၊ equity မျဉ်းကွေး **နှင့်** အရောင်းအဝယ်စာရင်း — စွမ်းဆောင်ရည် အစီရင်ခံစာအတွက် လိုအပ်သမျှကို အသွားအပြန်တစ်ကြိမ်တည်း။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.trade_stats_equity_history(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** ပေါင်းစပ် payload- [trade_stats](trade_stats.md) နှင့် တူညီသော `StatsData`၊ equity `charts` ([equity_history](equity_history.md) နှင့် တူညီသော အမှတ်များ)၊ ပိတ်ပြီးသော အရောင်းအဝယ်စာရင်းနှင့် ဖွင့်ထားသော အရောင်းအဝယ်စာရင်း။
* **ဘာကြောင့် လိုအပ်သလဲ။** ခေါ်ဆိုမှု သုံးကြိမ် သီးခြားမလုပ်ဘဲ အစီရင်ခံစာ အပြည့်အစုံ (ကိန်းဂဏန်း + မျဉ်းကွေး + အရောင်းအဝယ်) တည်ဆောက်ရန်။
* **ဘယ်အချိန် သုံးမလဲ။** အရာအားလုံး တသမတ်တည်း တစ်ကြိမ်တည်း လိုချင်သော အစီရင်ခံ/ထုတ်ယူ မျက်နှာပြင်များ။

---

## 🎯 ရည်ရွယ်ချက်

* ခေါင်းစီးစာရင်းအင်း (`stats`)
* Equity မျဉ်းကွေး အမှတ်များ (`charts`)
* ပိတ်ပြီးသော အရောင်းအဝယ်များ (`trades`) နှင့် လက်ရှိ ဖွင့်ထားသော အရောင်းအဝယ်များ (`open_trades`)
* အစီရင်ခံစာ အပြည့်အစုံအတွက် အသွားအပြန်တစ်ကြိမ်

---

## Method လက်မှတ်

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 စတင်ချိန်၊ ဗလာ = မှတ်တမ်းအပြည့်
  string from_utc = 2;          // UTC ဖြင့် ISO-8601 စတင်ချိန်
  bool exclude_same_bars = 3;   // ဆက်တိုက် တူညီသော equity အမှတ်များကို ပေါင်းစည်းရန်
}
```

**Payload မက်ဆေ့ချ်:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // trade_stats ကို ကြည့်ပါ
  repeated EquityPointData charts = 2;         // equity_history ကို ကြည့်ပါ
  repeated TradeHistoryItemData trades = 3;    // ပိတ်ပြီးသော အရောင်းအဝယ်များ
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

## 🔽 ထည့်သွင်းမှု

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `from_time` | datetime၊ ရွေးချယ်နိုင် | ဝင်းဒိုး၏ အစ၊ ISO-8601 စာကြောင်းအဖြစ် စီစဉ်သည်။ မှတ်တမ်းအပြည့်အတွက် ချန်လှပ်ပါ။ |
| `exclude_same_bars` | bool၊ ရွေးချယ်နိုင် | `charts` ကို ကျုံ့ရန် ဆက်တိုက် တူညီသော equity အမှတ်များကို ပေါင်းစည်းပါ။ |
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် ပကတိ UTC နောက်ဆုံးအချိန်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးမှု — `StatsWithChartsData`

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `stats` | `StatsData` | ခေါင်းစီးစာရင်းအင်း — [trade_stats](trade_stats.md) ကို ကြည့်ပါ |
| `charts` | `list[EquityPointData]` | Equity မျဉ်းကွေး အမှတ်များ — [equity_history](equity_history.md) ကို ကြည့်ပါ |
| `trades` | `list[TradeHistoryItemData]` | ပိတ်ပြီးသော အရောင်းအဝယ်များ |
| `open_trades` | `list[TradeHistoryItemData]` | လက်ရှိ ဖွင့်ထားသော အရောင်းအဝယ်များ |

`TradeHistoryItemData` တစ်ခုစီ:

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `ticket` | `int` | အရောင်းအဝယ် ticket |
| `symbol` | `str` | သင်္ကေတ |
| `is_buy` | `bool` | True = ဝယ်၊ False = ရောင်း |
| `lots` | `float` | ပမာဏ |
| `open_price` / `close_price` | `float` | ဝင်ရောက် / ထွက်ခွာ ဈေးနှုန်း |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | ဝင်ရောက် / ထွက်ခွာ အချိန် |
| `profit` | `float` | အရောင်းအဝယ် အမြတ် (commission/swap မပါ) |
| `commission` / `swap` | `float` | ကုန်ကျစရိတ် |
| `comment` | `str` | Order မှတ်ချက် |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **ခေါ်ဆိုမှုတစ်ကြိမ်၊ မြင်ကွင်းသုံးခု။** `stats` သည် အကျဉ်းချုပ်၊ `charts` သည် မျဉ်းကွေး၊ `trades`/`open_trades` သည် ကုန်ကြမ်းအတန်းများ ဖြစ်သည် — snapshot တစ်ခုတည်း ဖြစ်သောကြောင့် အရာအားလုံး တသမတ်တည်း ရှိသည်။
* **အရောင်းအဝယ်တစ်ခုလျှင် အသားတင်ရလဒ်** သည် `profit + commission + swap` ဖြစ်သည် (commission နှင့် swap သည် ပုံမှန်အားဖြင့် အနုတ်)။ စုစုပေါင်းတွက်သောအခါ ကုန်ကျစရိတ်များကို မမေ့ပါနှင့်။
* **`is_buy` သည် ဘက် ဖြစ်သည်** — ဤနေရာတွင် သီးခြား order-type enum မရှိပါ၊ `True` = long၊ `False` = short။
* **ကြီးမားနိုင်သည်။** `charts` နှင့် `trades` သည် အကောင့်အသက်နှင့်အတူ ကြီးထွားသည် — မျဉ်းကွေးအတွက် `from_time` နှင့် `exclude_same_bars=True` ဖြင့် ကန့်သတ်ပါ။
* **သုံးခုလုံး အတူလိုအပ်လျှင် ခေါ်ဆိုမှုသုံးကြိမ်ထက် ဤနည်းကို ဦးစားပေးပါ**၊ တစ်ခုသာ လိုအပ်လျှင် တစ်ခုချင်း method များကို သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) အသွားအပြန်တစ်ကြိမ်ဖြင့် အစီရင်ခံစာ အပြည့်အစုံ

အားလုံးကို ဆွဲယူပြီး ကျစ်လစ်သော အစီရင်ခံစာ ခေါင်းစီးကို ပရင့်ထုတ်ပါ။

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── အစီရင်ခံစာ ───────────────────────────────────")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" အရောင်းအဝယ်        : {s.trades}  (ယခု ဖွင့်ထား: {len(r.open_trades)})")
    print(f" တိုးတက်မှု        : {s.growth_percent:+.2f}%")
    print(f" Equity အမှတ်များ : {len(r.charts)}")
    print(f" ပိတ်ပြီး အရောင်းအဝယ် : {len(r.trades)}")
```

### 2) မကြာသေးသော ပိတ်ပြီး အရောင်းအဝယ်ဇယား

နောက်ဆုံး ပိတ်ပြီး အရောင်းအဝယ် အနည်းငယ်ကို ဘက်၊ အရွယ်အစားနှင့် အသားတင်ရလဒ်နှင့်အတူ ပြပါ။

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Ticket':>10} {'သင်္ကေတ':<8} {'ဘက်':<5} {'Lots':>6} {'အသားတင်':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) ယခုအချိန် ဖွင့်ထားသော ထိတွေ့မှု

လက်ရှိ ဖွင့်ထားသော အရောင်းအဝယ်များကို (`open_trades` မှ တိုက်ရိုက်) အကျဉ်းချုပ်ပါ (အရေအတွက်၊ lots၊ floating P/L)။

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"ဖွင့်ထားသော အရောင်းအဝယ်: {len(r.open_trades)} | lots: {lots:.2f} | floating: {floating:+.2f}")
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **ဤအုပ်စုတွင် အလေးဆုံး ခေါ်ဆိုမှု။** စာရင်းအင်း + မျဉ်းကွေး + အရောင်းအဝယ်တိုင်းကို ပြန်ပေးသည် — (`from_time`၊ `exclude_same_bars`) ဖြင့် ကန့်သတ်ပြီး အတန်းအားလုံး ထုတ်ခြင်းထက် အကျဉ်းချုပ်ပါ။
* **ကုန်ကျစရိတ်များ သီးခြား ဖြစ်သည်။** `profit` သည် `commission` နှင့် `swap` ကို မပါဝင်ပါ၊ အသားတင် အစစ်အတွက် ၎င်းတို့ကို ပေါင်းပါ။
* **အကောင့် ဗလာ။** `trades`၊ `open_trades` နှင့် `charts` အားလုံး ဗလာ ဖြစ်နိုင်သည် — အညွှန်းမလုပ်မီ စစ်ဆေးပါ။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ပုံမှန်လမ်းကြောင်း (မှတ်တမ်းရှိသော demo)။** တူညီသော ဝင်းဒိုးအတွက် `stats.trades` သည် `len(r.trades)` နှင့် ညီသည်၊ `charts` သည် ဗလာမဟုတ်။
* **ဖွင့်ထားနှင့် ပိတ်ပြီး။** `len(open_trades)` သည် [opened_orders](../2. Orders_History/opened_orders.md) အစီရင်ခံသည့်အရာနှင့် ကိုက်ညီသည်။
* **တသမတ်တည်းဖြစ်မှု။** ဤနေရာရှိ `stats` သည် တူညီသော `from_time` ဖြင့် သီးခြား [trade_stats](trade_stats.md) ခေါ်ဆိုမှုနှင့် ညီသည်။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [အကောင့်အကျဉ်းချုပ်](account_summary.md)
* [အရောင်းအဝယ်စာရင်းအင်း](trade_stats.md)
* [မရရှိသေးသော P/L အစွန်းတန်ဖိုးများ](trade_unrealized_pl.md)
* [Equity မျဉ်းကွေး](equity_history.md)

* **ပြန်သွားရန်:** [အကောင့်အချက်အလက် — ခြုံငုံသုံးသပ်ချက်](Account_Information.Overview.md) · [MT4Account — အဓိကခြုံငုံသုံးသပ်ချက်](../MT4Account.Master.Overview.md)
