# အကောင့်အကျဉ်းချုပ် (အကြံပြုသည်)

> တစ်ကြိမ်ခေါ်ဆိုမှုဖြင့် အကောင့် snapshot အပြည့်အစုံ (balance၊ equity၊ margin၊ leverage၊ ငွေကြေး၊ ဆာဗာအချိန်)။

**API အချက်အလက်:**

* **အောက်ခြေအဆင့် API:** `MT4Account.account_summary(...)` (`package/MetaRpcMT4/mt4_account.py` တွင် သတ်မှတ်ထားသည်)
* **gRPC ဝန်ဆောင်မှု:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 အဓိကအချက်များ

* **ဘာလဲ။** အဓိကအကောင့်ဂုဏ်သတ္တိအားလုံးကို ပြန်ပေးသော ခေါ်ဆိုမှုတစ်ခု။
* **ဘာကြောင့် လိုအပ်သလဲ။** balance/equity/margin ကို တစ်ပြိုင်နက် ဖတ်ရန် အထိရောက်ဆုံးနည်း — field တစ်ခုချင်း ခေါ်ဆိုမှုများစွာအစား အသွားအပြန်တစ်ကြိမ်သာ။
* **ဘယ်အချိန် သုံးမလဲ။** session စတင်ချိန် (banner / အခြေအနေစစ်ဆေးခြင်း) နှင့် risk ဆုံးဖြတ်ချက် သို့မဟုတ် order မတင်မီ။

---

## 🎯 ရည်ရွယ်ချက်

* အကောင့်အခြေအနေကို ဖတ်ရန် အကြံပြုနည်း
* balance၊ equity၊ credit ကို အသွားအပြန်တစ်ကြိမ်တည်း
* Login၊ အမည်၊ ဆာဗာ၊ ကုမ္ပဏီ
* Leverage နှင့် အရောင်းအဝယ်မုဒ် (DEMO/REAL)
* ငွေကြေးနှင့် ဆာဗာအချိန်

---

## Method လက်မှတ်

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request မက်ဆေ့ချ်:**

```protobuf
message AccountSummaryRequest {
}
```

**Payload မက်ဆေ့ချ်:**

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

## 🔽 ထည့်သွင်းမှု

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `deadline` | datetime၊ ရွေးချယ်နိုင် | gRPC ခေါ်ဆိုမှုအတွက် ပကတိ UTC နောက်ဆုံးအချိန်။ |
| `cancellation_event` | asyncio.Event၊ ရွေးချယ်နိုင် | request ကို ရပ်တန့်ရန် သတ်မှတ်ပါ။ |

---

## ⬆️ ထုတ်ပေးမှု — `AccountSummaryData`

| အကွက် | Proto အမျိုးအစား | Python အမျိုးအစား | ဖော်ပြချက် |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | အကောင့်နံပါတ် |
| `account_balance` | double | `float` | အပ်ငွေငွေကြေးဖြင့် balance (floating P/L မပါ) |
| `account_equity` | double | `float` | Equity = balance + ဖွင့်ထားသော order များ၏ floating P/L |
| `account_user_name` | string | `str` | အကောင့်ပိုင်ရှင် |
| `account_leverage` | int64 | `int` | Leverage (ဥပမာ 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | ပွဲစားအမည် |
| `account_currency` | string | `str` | အပ်ငွေငွေကြေး (ဥပမာ USD) |
| `server_time` | Timestamp | `datetime` | လက်ရှိဆာဗာအချိန် |
| `server_time_utc` | Timestamp | `datetime` | UTC ဖြင့် လက်ရှိဆာဗာအချိန် |
| `account_credit` | double | `float` | အပ်ငွေငွေကြေးဖြင့် credit |
| `is_investor` | bool | `bool` | investor (ဖတ်ရန်သာ) စကားဝှက်ဖြင့် ချိတ်ဆက်ထားလျှင် True |
| `utc_server_time_shift_minutes` | int32 | `int` | UTC မှ ဆာဗာအချိန် ရွှေ့မှု၊ မိနစ် |
| `server_utc_offset_seconds` | int32 | `int` | ဆာဗာ UTC offset၊ စက္ကန့် |
| `account_margin` | double | `float` | ဖွင့်ထားသော order များက လက်ရှိသုံးနေသော margin |
| `account_margin_free` | double | `float` | order အသစ်များအတွက် ရရှိနိုင်သော free margin |
| `account_margin_level` | double | `float` | Margin level % = equity / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | Margin တွက်ချက်မှုမုဒ် |
| `account_trade_allowed` | bool | `bool` | အကောင့်တွင် အရောင်းအဝယ် ခွင့်ပြုထားခြင်း |
| `account_trade_expert` | bool | `bool` | Expert/အလိုအလျောက် အရောင်းအဝယ် ခွင့်ပြုထားခြင်း |

---

## 🧱 ဆက်စပ် enum များ (proto မှ)

### `EnumAccountTradeMode`

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | Demo / လေ့ကျင့်ရေးအကောင့် |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | ပြိုင်ပွဲအကောင့် |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | အစစ် (live) အကောင့် |

### `EnumAccountMarginMode`

| ကိန်းသေ | တန်ဖိုး | အဓိပ္ပာယ် |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | Retail၊ netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | Exchange margin ပုံစံ |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | Retail၊ hedging (MT4 တွင် ပုံမှန်) |

> Python တွင် တန်ဖိုးများကို pb2 module မှတစ်ဆင့် ဝင်ရောက်ပါ၊ ဥပမာ `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`။

---

## 🧩 မှတ်ချက်နှင့် အကြံပြုချက်များ

* **တစ်ကြိမ်ခေါ်ဆိုမှုက အများအပြားထက် ပိုကောင်းသည်။** `account_summary()` သည် balance၊ equity၊ margin၊ free margin နှင့် margin level ကို အတူတကွ ပြန်ပေးသည် — ဤအရာများအတွက် ခေါ်ဆိုမှုများစွာသို့ မခွဲပါနှင့်။
* **`balance` နှင့် `equity`။** Balance သည် ဖွင့်ထားသော order များကို လျစ်လျူရှုသည်၊ equity သည် ၎င်းတို့၏ floating P/L ကို ထည့်သွင်းသည်။ order မဖွင့်ထားသော အကောင့်တွင် တူညီသည်၊ order ဖွင့်ထားလျှင် `equity − balance` သည် လက်ရှိ floating P/L ဖြစ်သည်။
* **ငွေပမာဏသည် အပ်ငွေငွေကြေးဖြင့် ဖြစ်သည်။** ငွေကြေးဆိုင်ရာ field တိုင်းသည် `account_currency` ဖြင့် ဖြစ်သည်။ ပြောင်းလဲခြင်းမပြုဘဲ ကိရိယာ၏ quote ငွေကြေးနှင့် မရောပါနှင့်။
* **order မဖွင့်ထားလျှင် `margin_level` သည် 0 ဖြစ်သည်** (margin သုညဖြင့် စားခြင်းကို 0 အဖြစ် အစီရင်ခံသည်)၊ ထို့ကြောင့် stop-out အဆင့်နှင့် မနှိုင်းယှဉ်မီ စစ်ဆေးပါ။
* **ဆာဗာအချိန်။** `server_time` / `server_time_utc` သည် protobuf Timestamp များ ဖြစ်သည် — `.ToDatetime()` ကို သုံးပါ၊ `server_utc_offset_seconds` သည် ပွဲစား၏ offset ကို ပြောပြသည်။
* **ဖတ်ရန်သာ session များ။** `is_investor` သည် true ဖြစ်လျှင် (investor စကားဝှက်) သို့မဟုတ် `account_trade_allowed` သည် false ဖြစ်လျှင် အရောင်းအဝယ်ခေါ်ဆိုမှုများကို ငြင်းပယ်မည် — order မတင်မီ ဤအရာများကို စစ်ဆေးပါ။

---

## 🔗 အသုံးပြုပုံ ဥပမာများ

### 1) Session စတင်ချိန် banner

bot ချိတ်ဆက်သောအခါ ရှင်းလင်းသော အကောင့် banner ကို ပရင့်ထုတ်ပါ — log များနှင့် အခြေအနေစစ်ဆေးမှုအတွက် အဆင်ပြေသည်။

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
    print(f" အကောင့် #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" ပွဲစား : {s.account_company_name}")
    print(f" လက်ကျန်: {s.account_balance:,.2f} {s.account_currency}")
    print(f" Equity : {s.account_equity:,.2f}  (floating {floating:+,.2f})")
    print(f" Margin : သုံးထား {s.account_margin:,.2f} / လွတ် {s.account_margin_free:,.2f}")
    print(f" Leverage 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) အရောင်းအဝယ်မတိုင်မီ risk တံခါး

အကောင့်က အမှန်တကယ် လက်ခံနိုင်မှသာ order အသစ် ဖွင့်ပါ — ဝင်ရောက်မှုတိုင်းမတိုင်မီ ခေါ်သည့် အကာအကွယ်။

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("ဤအကောင့်တွင် အရောင်းအဝယ် ခွင့်မပြုပါ (ဖတ်ရန်သာ / ပိတ်ထားသည်)။")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Free margin နည်းလွန်းသည်: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # ဘာမှ မဖွင့်ထားလျှင် margin_level သည် 0 ဖြစ်သည် — margin သုံးနေမှသာ စည်းကမ်းသတ်မှတ်ပါ
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Margin level နည်းလွန်းသည်: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# အသုံးပြုပုံ:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) Equity / drawdown စောင့်ကြည့်မှု

အချိန်ပိုင်းအလိုက် equity ကို စစ်ဆေးပြီး session အမြင့်ဆုံးမှ drawdown သည် ကန့်သတ်ချက်ကို ကျော်လျှင် သတိပေးပါ။

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"equity={eq:,.2f} အမြင့်ဆုံး={peak:,.2f} drawdown={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] drawdown {dd:.2f}% ≥ {max_dd_percent}% — risk လျှော့ရန် စဉ်းစားပါ")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ သတိထားရမည့်အချက်များ

* **Snapshot ဖြစ်ပြီး stream မဟုတ်။** Equity/margin သည် အချိန်တစ်ခု၏ ဖတ်ချက် ဖြစ်သည် — risk စစ်ဆေးမှု သို့မဟုတ် order မတိုင်မီ ပြန်မေးပါ၊ အချိန်ကြာ cache မလုပ်ပါနှင့်။
* **ဘာမှ မဖွင့်ထားလျှင် `margin_level` == 0။** အဆင့်ကို stop-out/ဝင်ရောက်မှု အဆင့်နှင့် မနှိုင်းယှဉ်မီ `account_margin > 0` ကို စစ်ဆေးပါ။
* **ငွေကြေး မကိုက်ညီခြင်း။** ငွေကြေး field အားလုံးသည် `account_currency` ဖြင့် ဖြစ်သည်၊ ကိရိယာ P/L ကို အကောင့်ငွေကြေးသို့ ပြောင်းခြင်းသည် သင့်တာဝန် ဖြစ်သည်။
* **ဖတ်ရန်သာ / ပိတ်ထားသော အကောင့်များ။** `is_investor` သို့မဟုတ် `account_trade_allowed == False` ဆိုသည်မှာ ဤခေါ်ဆိုမှု အောင်မြင်သော်လည်း order များကို ငြင်းပယ်မည်ဟု ဆိုလိုသည်။

---

## 🧪 စမ်းသပ်ရန် အကြံပြုချက်များ

* **ပုံမှန်လမ်းကြောင်း (demo)။** Field များ ဖြည့်ထားသည်၊ `account_currency` ဗလာမဟုတ်၊ order မဖွင့်ထားသော အကောင့်တွင် `equity == balance` နှင့် `account_margin == 0`။
* **Order ဖွင့်ထားလျှင်။** `equity != balance`၊ `account_margin > 0`၊ နှင့် `account_margin_level` သည် သင့်လျော်သော ရာခိုင်နှုန်း ဖြစ်သည်။
* **Risk တံခါး။** ပုံစံတူ အကျဉ်းချုပ်များ (free margin နည်းခြင်း၊ investor session၊ အရောင်းအဝယ် ပိတ်ထားခြင်း) ဖြင့် `can_open()` ကို unit-test လုပ်ပြီး ငြင်းပယ်ကြောင်း အတည်ပြုပါ။

---

## 📚 ဆက်စပ်ကြည့်ရန်

* [အရောင်းအဝယ်စာရင်းအင်း](trade_stats.md)
* [မရရှိသေးသော P/L အစွန်းတန်ဖိုးများ](trade_unrealized_pl.md)
* [Equity မျဉ်းကွေး](equity_history.md)
* [စာရင်းအင်း + Equity + အရောင်းအဝယ်များ](trade_stats_equity_history.md)

* **ပြန်သွားရန်:** [အကောင့်အချက်အလက် — ခြုံငုံသုံးသပ်ချက်](Account_Information.Overview.md) · [MT4Account — အဓိကခြုံငုံသုံးသပ်ချက်](../MT4Account.Master.Overview.md)
