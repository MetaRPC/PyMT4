# အရောင်းအဝယ်စာရင်းအင်း

> စုပေါင်းအရောင်းအဝယ်စာရင်းအင်း — profit factor၊ အနိုင်/အရှုံး၊ drawdown များ၊ expectancy နှင့် ဈေးကွက်အလိုက် ခွဲခြမ်းချက်ကို တစ်ကြိမ်ခေါ်ဆိုမှုဖြင့်။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.trade_stats(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** သင့်အရောင်းအဝယ် စွမ်းဆောင်ရည်၏ စုပေါင်းချက်- ခေါင်းစီးအချိုးများ၊ drawdown များနှင့် ဈေးကွက်အလိုက် ခွဲခြမ်းချက်။
* **ဘာကြောင့် လိုအပ်သလဲ။** dashboard သို့မဟုတ် အပတ်စဉ် ပြန်လည်သုံးသပ်မှုအတွက် လိုအပ်သော ကိန်းဂဏန်းများ — ကုန်ကြမ်းမှတ်တမ်းမှ ကိုယ်တိုင် မတွက်ဘဲ။
* **ဘယ်အချိန် သုံးမလဲ။** အစီရင်ခံခြင်း၊ ပုံမှန် စွမ်းဆောင်ရည်စစ်ဆေးခြင်း၊ "ကျွန်ုပ် မည်သို့ လုပ်ဆောင်နေသလဲ။" မျက်နှာပြင်များ။

---

## 🎯 ရည်ရွယ်ချက်

* Profit factor၊ expectancy၊ Sharpe ratio၊ GHPR၊ Z-score
* အနိုင်/အရှုံး အရေအတွက်နှင့် ရာခိုင်နှုန်းများ
* Balance နှင့် equity drawdown များ (ပကတိနှင့် နှိုင်းယှဉ်)
* ဈေးကွက်အလိုက် ခွဲခြမ်းချက် (အရောင်းအဝယ်၊ lots၊ အမြတ်၊ အနိုင်နှုန်း)
* အကောင့်စုစုပေါင်း- အပ်ငွေ၊ ထုတ်ငွေ၊ တိုးတက်မှု %

---

## Method လက်မှတ်

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 စတင်ချိန်၊ ဗလာ = မှတ်တမ်းအပြည့်
  string from_utc = 2;   // UTC ဖြင့် ISO-8601 စတင်ချိန်
}
```

**Payload မက်ဆေ့ချ် (အပေါ်ဆုံးအဆင့်):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // ဖွင့်ထား/နေ့/အပတ်/လ/စုစုပေါင်း အမြတ်
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // ရာခိုင်နှုန်း
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // ရာခိုင်နှုန်း
  repeated MarketTradeCountData markets = 6; // သင်္ကေတအလိုက် ခွဲခြမ်းချက်
  ProfitabilityData profitability = 7;       // အနိုင်/အရှုံး အရေအတွက်နှင့် ရာခိုင်နှုန်း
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
  ExpectancyData expectancy = 24;            // pips နှင့် ဒေါ်လာ
  double ghpr = 25;                          // ဂျီဩမေတြီ ထိန်းသိမ်းကာလ အကျိုးအမြတ်
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ ထုတ်ပေးမှု — `StatsData`

ခေါင်းစီး **scalar** များ:

| အကွက် | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-------------|-------------|
| `profit_factor` | `float` | စုစုပေါင်းအမြတ် ÷ စုစုပေါင်းအရှုံး (> 1 ဆိုလျှင် အမြတ်ရှိ) |
| `expectancy` | `ExpectancyData` | အရောင်းအဝယ်တစ်ခုလျှင် မျှော်မှန်းရလဒ် (`.pips`၊ `.dollar`) |
| `sharpe_ratio` | `float` | Risk ချိန်ညှိထားသော အကျိုးအမြတ် |
| `ghpr` | `float` | ဂျီဩမေတြီ ထိန်းသိမ်းကာလ အကျိုးအမြတ် |
| `standard_deviation` | `float` | အရောင်းအဝယ်ရလဒ်များ၏ စံသွေဖည်မှု |
| `pips` / `lots` / `comissions` | `float` | စုစုပေါင်း pips၊ ရောင်းဝယ်သော lots၊ ကော်မရှင် |
| `trades` | `int` | အရောင်းအဝယ် စုစုပေါင်းအရေအတွက် |
| `growth_percent` | `float` | အကောင့်တိုးတက်မှု၊ % |
| `deposits` / `withdrawals` | `float` | အပ်ငွေငွေကြေးဖြင့် စုစုပေါင်း |
| `max_balance_drawdown_raw` | `float` | အဆိုးဆုံး balance drawdown (ငွေပမာဏ) |
| `max_balance_drawdown_relative` | `float` | အဆိုးဆုံး balance drawdown (%) |
| `max_equity_drawdown_raw` | `float` | အဆိုးဆုံး equity drawdown (ငွေပမာဏ) |
| `max_equity_drawdown_relative` | `float` | အဆိုးဆုံး equity drawdown (%) |
| `average_trade_length` | `str` | ပျမ်းမျှ ထိန်းသိမ်းချိန် |

အသိုက်ဖွဲ့ **submessage** များ:

| အကွက် | မက်ဆေ့ချ် | အဓိက အကွက်များ |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **`summary` သည် "ယနေ့/ဤအပတ်/ဤလ" အပိုင်း ဖြစ်သည်** — စုစုပေါင်းအချိုးများနှင့် သီးခြား၊ ကျစ်လစ်သော P/L widget အတွက် သင့်လျော်သည်။
* **Drawdown များသည် ပုံစံနှစ်မျိုး ရှိသည်-** balance နှင့် equity၊ တစ်ခုစီကို ကုန်ကြမ်းငွေပမာဏနှင့် နှိုင်းယှဉ် % အဖြစ်။ Risk အတွက် အများအားဖြင့် equity drawdown က အရေးကြီးသည်။
* **`markets` သည် သင်္ကေတအလိုက် ခွဲဝေမှု ဖြစ်သည်** — မည်သည့်ကိရိယာများက အမှန်တကယ် အမြတ်ရ သို့မဟုတ် အရှုံးပေါ်သည်ကို ကြည့်ရန် ၎င်းကို လှည့်ပတ်ပါ။
* **proto စာလုံးပေါင်းကို သတိထားပါ။** Field အမည်များသည် ဆာဗာ၏ စာလုံးပေါင်းကို သယ်ဆောင်သည်- `comissions`၊ `tiket`၊ `won_persent` — ရှိသည့်အတိုင်း သုံးပါ။
* **`from_time` သည် ဝင်းဒိုးကို ဖြတ်တောက်သည်။** အကောင့်မှတ်တမ်းအပြည့်အတွက် ချန်လှပ်ပါ၊ ကာလတစ်ခု (ဥပမာ ဤလ) သို့ စာရင်းအင်းကို ကန့်သတ်ရန် ပေးပါ — ၎င်းကို ISO-8601 စာကြောင်းအဖြစ် ပို့သည်။
* **[equity_history](equity_history.md) နှင့် တွဲသုံးနိုင်သည်။** ကိန်းဂဏန်းများအတွက် `trade_stats` နှင့် မျဉ်းကွေးအတွက် `equity_history` ကို သုံးပါ၊ သို့မဟုတ် အသွားအပြန်တစ်ကြိမ်တည်း နှစ်ခုလုံး ရယူရန် [trade_stats_equity_history](trade_stats_equity_history.md) ကို သုံးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) အပတ်စဉ် စွမ်းဆောင်ရည် အစီရင်ခံစာ

စာရင်းအင်းကို ဖတ်ရလွယ်သော အစီရင်ခံစာကြောင်းအဖြစ် ပြောင်းပါ — log ရေးရန် သို့မဟုတ် ချန်နယ်သို့ တင်ရန် အမျိုးအစား။

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── စွမ်းဆောင်ရည် ──────────────────────────────")
    print(f" အရောင်းအဝယ်     : {s.trades}  (အနိုင် {win_rate:.1f}%)")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" Expectancy    : {s.expectancy.dollar:+.2f} / အရောင်းအဝယ်")
    print(f" တိုးတက်မှု        : {s.growth_percent:+.2f}%")
    print(f" အများဆုံး DD (eq)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" ဤအပတ်     : {s.summary.week_profit:+,.2f}")
```

### 2) မည်သည့်ဈေးကွက်များက အမြတ်ရသနည်း။

အရှုံးများကို ဖြတ်ပြီး အနိုင်များကို ပိုကြီးအောင် လုပ်နိုင်ရန် ဈေးကွက်အလိုက် ခွဲခြမ်းချက်ကို အဆင့်သတ်မှတ်ပါ။

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'သင်္ကေတ':<10}{'အရောင်းအဝယ်':>7}{'အနိုင်%':>7}{'အမြတ်':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"အဆိုးဆုံး: {worst.market_name} ({worst.profit:,.2f}) — ပြန်စစ်ပါ သို့မဟုတ် ပိတ်ပါ")
```

### 3) လအစမှ ယနေ့အထိ ကျန်းမာရေးစစ်ဆေးမှု

စာရင်းအင်းကို လက်ရှိလသို့ ကန့်သတ်ပြီး အားနည်းသော profit factor ကို အမှတ်အသားပြုပါ။

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"လအစမှ: အရောင်းအဝယ်={s.trades} PF={s.profit_factor:.2f} "
          f"ရလဒ်={s.summary.month_profit:+,.2f} -> {'ကောင်း' if ok else 'အားနည်း'}")
    return ok
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **မှတ်တမ်း ဗလာ။** ပိတ်ပြီးသော အရောင်းအဝယ် မရှိသော အကောင့်အသစ်သည် သုညစာရင်းအင်းကို ပြန်ပေးသည် — စားခြင်းကို စစ်ဆေးပါ (ဥပမာ `trades == 0` ဖြစ်လျှင် `profit_factor` ကို မယုံပါနှင့်)။
* **လေးလံနိုင်သည်။** `markets` စာရင်းသည် ရောင်းဝယ်သော သင်္ကေတအရေအတွက်နှင့်အတူ ကြီးထွားသည်၊ အားလုံးပရင့်ထုတ်ခြင်းထက် အကျဉ်းချုပ်ခြင်းက သင့်လျော်သည်။
* **စာလုံးပေါင်း ထူးခြားချက်များ။** `comissions`၊ `tiket`၊ `won_persent` သည် အမှန်တကယ် field အမည်များ ဖြစ်သည် — စာလုံးပေါင်းမှားပုံရသော attribute ဝင်ရောက်မှုသည် မှန်ကန်သည်။
* **အတိုင်းအတာ သတိပြုခြင်း။** ကိန်းဂဏန်းများသည် `from_time` ဝင်းဒိုးကို ထင်ဟပ်သည် (ချန်လှပ်လျှင် မှတ်တမ်းအားလုံး) — လအလိုက် ခေါ်ဆိုမှုကို အချိန်အားလုံး ခေါ်ဆိုမှုနှင့် မနှိုင်းယှဉ်ပါနှင့်။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ပုံမှန်လမ်းကြောင်း (မှတ်တမ်းရှိသော demo)။** `trades > 0`၊ `profit_factor` သည် အကန့်အသတ်ရှိ၊ `len(markets) >= 1`။
* **အကောင့်အသစ်။** ပိတ်ပြီးသော အရောင်းအဝယ် မရှိလျှင် ခေါ်ဆိုမှု အောင်မြင်ဆဲဖြစ်ကြောင်းနှင့် သင့်အစီရင်ခံစာသည် သုညဖြင့် မစားဘဲ သုညများကို ကိုင်တွယ်ကြောင်း အတည်ပြုပါ။
* **ဝင်းဒိုးကန့်သတ်ခြင်း။** ယနေ့ `from_time` နှင့် တစ်နှစ်အကြာက `from_time` သည် `trades` အရေအတွက် မတူညီစွာ ပြန်ပေးသည်၊ ကန့်သတ်ထားသော အရေအတွက် ≤ အပြည့်အစုံ အရေအတွက် ဖြစ်ကြောင်း အတည်ပြုပါ။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [အကောင့်အကျဉ်းချုပ်](account_summary.md)
* [မရရှိသေးသော P/L အစွန်းတန်ဖိုးများ](trade_unrealized_pl.md)
* [Equity မျဉ်းကွေး](equity_history.md)
* [စာရင်းအင်း + Equity + အရောင်းအဝယ်များ](trade_stats_equity_history.md)

* **ပြန်သွားရန်:** [အကောင့်အချက်အလက် — ခြုံငုံသုံးသပ်ချက်](Account_Information.Overview.md) · [MT4Account — အဓိကခြုံငုံသုံးသပ်ချက်](../MT4Account.Master.Overview.md)
