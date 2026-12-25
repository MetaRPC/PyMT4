# MT4Account — အဓိက အကျဉ်းချုပ်

> အမြန် လမ်းညွှန်ရန် စာမျက်နှာတစ်ခု: MetaTrader 4 အတွက် အောက်ခြေအလွှာ gRPC client။ ဤနေရာမှ အုပ်စုအကျဉ်းချုပ် သို့မဟုတ် method spec တစ်ခုခုသို့ ခုန်ကူးနိုင်သည်။

`MT4Account` သည် **အလွှာ ၁** ဖြစ်သည် — MT4 terminal gateway သို့ တိုက်ရိုက် gRPC/protobuf ခေါ်ဆိုမှုများ။ `MT4Service` (typed facade) နှင့် `MT4Sugar` (အပေါ်အလွှာ helper များ) သည် ၎င်းအပေါ်တွင် တည်ဆောက်ထားသည်။

၎င်းသည် အုပ်စု ၅ ခုတွင် **အဓိက method ၂၅ ခု** ကို ဖော်ပြသည် (ချိတ်ဆက်မှုနှင့် stream helper များ အပိုပါ)။ MT4 တွင် order စာရင်း တစ်ခုတည်းသာ ရှိသည် — positions/deals ခွဲခြားမှု၊ Depth-of-Market၊ `order_check` သို့မဟုတ် `order_calc_*` မရှိပါ (၎င်းတို့သည် MT5 တွင်သာ ရှိသည်)။

---

## 🚦 ဤနေရာမှ စတင်ပါ — အပိုင်းအကျဉ်းချုပ်များ

* **[1. အကောင့်အချက်အလက် — အကျဉ်းချုပ်](./1.%20Account_Information/Account_Information.Overview.md)**  
  အကောင့် snapshot နှင့် စွမ်းဆောင်ရည်: balance/equity/margin၊ trade စာရင်းအင်း၊ equity မျဉ်းကွေးနှင့် မပြီးသေးသော P/L အစွန်းများ။
* **[2. Order နှင့် မှတ်တမ်း — အကျဉ်းချုပ်](./2.%20Orders_History/Orders_History.Overview.md)**  
  လက်ရှိ ဖွင့်ထားသော order များ (market + pending)၊ ၎င်းတို့၏ ticket စာရင်းများနှင့် ပိတ်ပြီးသော order မှတ်တမ်း။
* **[3. Symbol နှင့် Quote — အကျဉ်းချုပ်](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  Symbol စာရင်း၊ live quote များ၊ OHLC bar မှတ်တမ်း၊ symbol တစ်ခုချင်း ပါရာမီတာများ၊ tick value၊ Market Watch ရွေးချယ်မှုနှင့် server timezone။
* **[4. Trading လုပ်ဆောင်ချက်များ — အကျဉ်းချုပ်](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  Market/pending order ပို့ခြင်း၊ SL/TP/ဈေးနှုန်း ပြင်ခြင်း၊ ပိတ်ခြင်း သို့မဟုတ် ဖျက်ခြင်း၊ နှင့် close-by။
* **[5. Streaming Method များ — အကျဉ်းချုပ်](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  အချိန်နှင့်တစ်ပြေးညီ async generator များ: tick များ၊ trade ဖြစ်ရပ်များ၊ ticket စာရင်းများနှင့် ဖွင့်ထားသော order အမြတ်။

---

## 🧭 Method အုပ်စုများ

| အုပ်စု | Method များ |
|-------|---------|
| အကောင့်အချက်အလက် | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| Order နှင့် မှတ်တမ်း | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Symbol နှင့် Quote | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| Trading လုပ်ဆောင်ချက်များ | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Streaming Method များ | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 အသုံးပြုပုံ (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(summary.account_balance, summary.account_equity)

    await account.channel.close()

asyncio.run(main())
```

> Method တိုင်းသည် `async` ဖြစ်ပြီး `await` လုပ်ရမည်။ အမှားများသည် exception အဖြစ် ပေါ်လာသည်
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — [Return Code ကိုးကားချက်](../All_Guides/RETURN_CODES_REFERENCE.md) ကို ကြည့်ပါ။

---

## ဆက်စပ်ကြည့်ရန်

* [ENUM အသုံးပြုမှု ကိုးကားချက်](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service အကျဉ်းချုပ်](../MT4Service/MT4Service.Overview.md) · [MT4Sugar ကိုးကားချက်](../MT4Sugar/MT4Sugar.Master.Overview.md)
