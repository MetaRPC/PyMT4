# MT4Account — Streaming முறைகள் — மேலோட்டம்

> நேரடி async generator-கள்: tick-கள், வர்த்தக நிகழ்வுகள், ticket பட்டியல்கள் மற்றும் திறந்த order லாபம்.

## 📁 இங்கு என்ன உள்ளது

* **[Symbol-இன் Tick Stream](on_symbol_tick.md)** — ஒன்று அல்லது பல symbol-களுக்கான நேரடி tick (bid/ask) புதுப்பிப்புகளுக்கு subscribe செய்யுங்கள்.
* **[வர்த்தக நிகழ்வு Stream](on_trade.md)** — வர்த்தக நிகழ்வுகளுக்கு subscribe செய்யுங்கள் (order-கள் திறக்கப்பட்டன, புதுப்பிக்கப்பட்டன, நீக்கப்பட்டன).
* **[திறந்த Order Ticket Stream](on_opened_orders_tickets.md)** — திறந்த position மற்றும் pending-order ticket-களின் நேரடிப் பட்டியல்களை poll-stream செய்யுங்கள்.
* **[திறந்த Order லாப Stream](on_opened_orders_profit.md)** — திறந்த order லாப/நஷ்ட புதுப்பிப்புகளை stream செய்யுங்கள் (மேலும் ஒரு கணக்கு snapshot).
* **[இணைப்பு நிலை Stream](on_connect_state.md)** — terminal இணைப்பு-நிலை மாற்றங்களுக்கு subscribe செய்யுங்கள்.

---

## விரைவுத் தேர்வு

| Method | என்ன செய்கிறது |
|--------|--------------|
| `on_symbol_tick` | ஒன்று அல்லது பல symbol-களுக்கான நேரடி tick (bid/ask) புதுப்பிப்புகளுக்கு subscribe செய்யுங்கள். |
| `on_trade` | வர்த்தக நிகழ்வுகளுக்கு subscribe செய்யுங்கள் (order-கள் திறக்கப்பட்டன, புதுப்பிக்கப்பட்டன, நீக்கப்பட்டன). |
| `on_opened_orders_tickets` | திறந்த position மற்றும் pending-order ticket-களின் நேரடிப் பட்டியல்களை poll-stream செய்யுங்கள். |
| `on_opened_orders_profit` | திறந்த order லாப/நஷ்ட புதுப்பிப்புகளை stream செய்யுங்கள் (மேலும் ஒரு கணக்கு snapshot). |
| `on_connect_state` | Terminal இணைப்பு-நிலை மாற்றங்களுக்கு subscribe செய்யுங்கள். |

---

* **திரும்ப:** [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
