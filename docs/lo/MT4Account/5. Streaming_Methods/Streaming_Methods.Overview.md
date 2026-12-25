# MT4Account — method Streaming — ພາບລວມ

> async generator ແບບເວລາຈິງ: tick, ເຫດການເທຣດ, ລາຍການ ticket ແລະກຳໄລຂອງ order ທີ່ເປີດຢູ່.

## 📁 ສິ່ງທີ່ຢູ່ໃນນີ້

* **[stream tick ຂອງ symbol](on_symbol_tick.md)** — ສະໝັກຮັບອັບເດດ tick (bid/ask) ແບບເວລາຈິງສຳລັບ symbol ໜຶ່ງ ຫຼື ຫຼາຍຕົວ.
* **[stream ເຫດການເທຣດ](on_trade.md)** — ສະໝັກຮັບເຫດການເທຣດ (order ຖືກເປີດ, ອັບເດດ, ຖືກລຶບ).
* **[stream ticket ຂອງ order ທີ່ເປີດຢູ່](on_opened_orders_tickets.md)** — stream ແບບສຳຫຼວດລາຍການ ticket ສົດຂອງ position ທີ່ເປີດຢູ່ ແລະ pending order.
* **[stream ກຳໄລ order ທີ່ເປີດຢູ່](on_opened_orders_profit.md)** — stream ອັບເດດກຳໄລ/ຂາດທຶນຂອງ order ທີ່ເປີດຢູ່ (ພ້ອມພາບລວມບັນຊີ).
* **[stream ສະຖານະການເຊື່ອມຕໍ່](on_connect_state.md)** — ສະໝັກຮັບການປ່ຽນແປງສະຖານະການເຊື່ອມຕໍ່ຂອງ terminal.

---

## ເລືອກໄວ

| method | ສິ່ງທີ່ມັນເຮັດ |
|--------|--------------|
| `on_symbol_tick` | ສະໝັກຮັບອັບເດດ tick (bid/ask) ແບບເວລາຈິງສຳລັບ symbol ໜຶ່ງ ຫຼື ຫຼາຍຕົວ. |
| `on_trade` | ສະໝັກຮັບເຫດການເທຣດ (order ຖືກເປີດ, ອັບເດດ, ຖືກລຶບ). |
| `on_opened_orders_tickets` | stream ແບບສຳຫຼວດລາຍການ ticket ສົດຂອງ position ທີ່ເປີດຢູ່ ແລະ pending order. |
| `on_opened_orders_profit` | stream ອັບເດດກຳໄລ/ຂາດທຶນຂອງ order ທີ່ເປີດຢູ່ (ພ້ອມພາບລວມບັນຊີ). |
| `on_connect_state` | ສະໝັກຮັບການປ່ຽນແປງສະຖານະການເຊື່ອມຕໍ່ຂອງ terminal. |

---

* **ກັບໄປທີ່:** [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
