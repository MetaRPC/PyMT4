# MT4Service — အကျဉ်းချုပ်

> **အလယ်အလွှာ facade**: `MT4Account` နှင့် လုပ်ဆောင်ချက်များ တူညီသော်လည်း ပိုမိုအဆင်ပြေသော Python signature များနှင့် ဖြေပြီးသား ရလဒ်များ ပေးသည်။

`MT4Service` သည် **အလွှာ ၂** ဖြစ်သည်။ ချိတ်ဆက်ပြီးသား [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) ကို wrapper လုပ်ပြီး:

* protobuf ကိန်းသေများအစား **string enum** များ (`timeframe="H1"`, `sort="open_desc"`) ကို လက်ခံသည်၊
* protobuf container များကို ရိုးရိုး Python list အဖြစ် **ဖြေသည်**၊
* **အဆင်ပြေသော keyword အမည်များ** (`side`, `lots`, `sl`, `tp`, `magic`) ကို လက်ခံပြီး raw request သို့ map လုပ်သည်၊
* **သင့်လျော်သော default များ** ကို ဖြည့်ပေးသည် (ဥပမာ `quote_history` အတွက် မှတ်တမ်း အချိန်အပိုင်းအခြား)။

အပေါ်အလွှာ တစ်ကြောင်းလုပ်ဆောင်မှုများနှင့် risk sizing သည် တစ်လွှာအထက်ရှိ [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) တွင် ရှိသည် (`service.sugar` ဖြင့် ရောက်နိုင်သည်)။

```
MT4Sugar    (HIGH)   တစ်ကြောင်းလုပ်ဆောင်မှု၊ risk sizing၊ watcher များ
MT4Service  (MID)    အဆင်ပြေသော facade  ← သင် ဤနေရာတွင် ရှိသည်
MT4Account  (LOW)    raw gRPC / protobuf ခေါ်ဆိုမှု
```

---

## 🚦 Method အုပ်စုများ

အုပ်စုတစ်ခုစီကို စာမျက်နှာတစ်ခုတွင် မှတ်တမ်းတင်ထားသည်။ လင့်ခ်များကို လိုက်ပါ။

* **[1. အကောင့်အချက်အလက်](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Order နှင့် မှတ်တမ်း](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Symbol နှင့် Quote](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. Trading လုပ်ဆောင်ချက်များ](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** `MT4ServiceTrade` အကူအညီများ (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Streaming Method များ](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 ချိတ်ဆက်မှုနှင့် အသက်တာစက်ဝန်း

`MT4Service` သည် `MT4Account` ကို wrapper လုပ်သည်။ တစ်ခုခုမှ ချိတ်ဆက်နိုင်သည်။

| Method | ဖော်ပြချက် |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | broker server အမည်ဖြင့် ချိတ်ဆက်သည်။ |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | terminal host/port သို့ ချိတ်ဆက်သည်။ |
| `reconnect()` | session ကို ပြန်တည်ဆောက်သည်။ |
| `disconnect(delete=False)` | session ကို လွှတ်ပေးသည်။ |
| `get_headers()` | လက်ရှိ gRPC metadata header များ။ |

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    s = await service.account_summary()
    print(s.account_balance, s.account_equity)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧩 `sugar` ဂုဏ်သတ္တိ

`service.sugar` သည် ဤ service နှင့် ချိတ်ထားသော အဆင်သင့် [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) ကို ပြန်ပေးသည် — အပေါ်အလွှာ API:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ Trade အကူအညီများ — `MT4ServiceTrade`

အဆင်ပြေသော order အကူအညီများသည် `MT4Service` ပေါ်တွင် တည်ဆောက်ထားသော သေးငယ်သည့် တွဲဖက် class `MT4ServiceTrade` တွင် ရှိသည်:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="ကျွန်ုပ်၏ bot")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

၎င်းတို့ကို [4. Trading လုပ်ဆောင်ချက်များ](./4.%20Trading_Operations.md) တွင် မှတ်တမ်းတင်ထားသည်။

---

## ကြည့်ရန်

* [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar ကိုးကားချက်](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Return Code ကိုးကားချက်](../All_Guides/RETURN_CODES_REFERENCE.md)
