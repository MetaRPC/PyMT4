# MT4Account — Streaming Method များ — အကျဉ်းချုပ်

> အချိန်နှင့်တစ်ပြေးညီ async generator များ: tick များ၊ trade ဖြစ်ရပ်များ၊ ticket စာရင်းများနှင့် ဖွင့်ထားသော order အမြတ်။

## 📁 ဤနေရာတွင် ပါဝင်သည်များ

* **[Symbol Tick စီးကြောင်း](on_symbol_tick.md)** — symbol တစ်ခု သို့မဟုတ် အများအတွက် အချိန်နှင့်တစ်ပြေးညီ tick (bid/ask) အပ်ဒိတ်များကို စာရင်းသွင်းသည်။
* **[Trade ဖြစ်ရပ် Stream](on_trade.md)** — trade ဖြစ်ရပ်များ (order ဖွင့်ခြင်း၊ အပ်ဒိတ်ခြင်း၊ ဖယ်ရှားခြင်း) ကို စာရင်းသွင်းသည်။
* **[ဖွင့်ထားသော Order Ticket Stream](on_opened_orders_tickets.md)** — ဖွင့်ထားသော position နှင့် pending-order ticket စာရင်းများကို poll-stream လုပ်သည်။
* **[ဖွင့်ထားသော Order အမြတ် Stream](on_opened_orders_profit.md)** — ဖွင့်ထားသော order အမြတ်/အရှုံး အပ်ဒိတ်များ (နှင့် အကောင့် snapshot) ကို stream လုပ်သည်။
* **[ချိတ်ဆက်မှုအခြေအနေ Stream](on_connect_state.md)** — terminal ချိတ်ဆက်မှုအခြေအနေ ပြောင်းလဲမှုများကို စာရင်းသွင်းသည်။

---

## အမြန်ရွေးချယ်ရန်

| Method | လုပ်ဆောင်ချက် |
|--------|--------------|
| `on_symbol_tick` | symbol တစ်ခု သို့မဟုတ် အများအတွက် အချိန်နှင့်တစ်ပြေးညီ tick (bid/ask) အပ်ဒိတ်များကို စာရင်းသွင်းသည်။ |
| `on_trade` | trade ဖြစ်ရပ်များ (order ဖွင့်ခြင်း၊ အပ်ဒိတ်ခြင်း၊ ဖယ်ရှားခြင်း) ကို စာရင်းသွင်းသည်။ |
| `on_opened_orders_tickets` | ဖွင့်ထားသော position နှင့် pending-order ticket စာရင်းများကို poll-stream လုပ်သည်။ |
| `on_opened_orders_profit` | ဖွင့်ထားသော order အမြတ်/အရှုံး အပ်ဒိတ်များ (နှင့် အကောင့် snapshot) ကို stream လုပ်သည်။ |
| `on_connect_state` | terminal ချိတ်ဆက်မှုအခြေအနေ ပြောင်းလဲမှုများကို စာရင်းသွင်းသည်။ |

---

* **ပြန်သွားရန်:** [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account.Master.Overview.md)
