# MT4Account — Streaming মেথড — ওভারভিউ

> রিয়েল-টাইম async generator: tick, ট্রেড ইভেন্ট, ticket তালিকা এবং খোলা অর্ডারের লাভ।

## 📁 এখানে কী আছে

* **[Symbol Tick Stream](on_symbol_tick.md)** — এক বা একাধিক symbol-এর রিয়েল-টাইম tick (bid/ask) আপডেটে সাবস্ক্রাইব করুন।
* **[ট্রেড ইভেন্ট Stream](on_trade.md)** — ট্রেড ইভেন্টে সাবস্ক্রাইব করুন (অর্ডার খোলা, আপডেট, সরানো)।
* **[খোলা অর্ডার Tickets Stream](on_opened_orders_tickets.md)** — খোলা পজিশন ও পেন্ডিং-অর্ডার ticket-এর লাইভ তালিকা poll-stream করুন।
* **[খোলা-অর্ডার লাভ Stream](on_opened_orders_profit.md)** — খোলা অর্ডারের লাভ/ক্ষতির আপডেট stream করুন (সঙ্গে অ্যাকাউন্ট স্ন্যাপশট)।
* **[সংযোগ অবস্থা Stream](on_connect_state.md)** — টার্মিনালের সংযোগ-অবস্থা পরিবর্তনে সাবস্ক্রাইব করুন।

---

## দ্রুত বেছে নিন

| মেথড | এটি কী করে |
|--------|--------------|
| `on_symbol_tick` | এক বা একাধিক symbol-এর রিয়েল-টাইম tick (bid/ask) আপডেটে সাবস্ক্রাইব করে। |
| `on_trade` | ট্রেড ইভেন্টে সাবস্ক্রাইব করে (অর্ডার খোলা, আপডেট, সরানো)। |
| `on_opened_orders_tickets` | খোলা পজিশন ও পেন্ডিং-অর্ডার ticket-এর লাইভ তালিকা poll-stream করে। |
| `on_opened_orders_profit` | খোলা অর্ডারের লাভ/ক্ষতির আপডেট stream করে (সঙ্গে অ্যাকাউন্ট স্ন্যাপশট)। |
| `on_connect_state` | টার্মিনালের সংযোগ-অবস্থা পরিবর্তনে সাবস্ক্রাইব করে। |

---

* **ফিরে যান:** [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
