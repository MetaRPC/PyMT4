# ຄ່າສູງສຸດ/ຕ່ຳສຸດຂອງ P/L ທີ່ຍັງບໍ່ທັນຮັບຮູ້

> ສຳລັບແຕ່ລະ order ທີ່ເປີດຢູ່, **P/L ລອຍຕົວທີ່ດີທີ່ສຸດ ແລະແຍ່ທີ່ສຸດ** ທີ່ມັນເຄີຍຮອດ (ພ້ອມເວລາ) — ຂໍ້ມູນການເຄື່ອນໄຫວ MFE / MAE ແບບດັ້ງເດີມ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.trade_unrealized_pl(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** ຕໍ່ order ທີ່ເປີດຢູ່, P/L ລອຍຕົວທີ່ເອື້ອອຳນວຍສູງສຸດ (`max_unrealized_pl`) ແລະທີ່ບໍ່ເອື້ອອຳນວຍສູງສຸດ (`min_unrealized_pl`) ທີ່ຮອດນັບແຕ່ເປີດ, ແຕ່ລະຄ່າພ້ອມເວລາ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ການວິເຄາະ MFE/MAE — ການເທຣດແລ່ນໄປທາງທີ່ເອື້ອທ່ານໄກເທົ່າໃດກ່ອນອອກ, ແລະຫຼຸດລົງເລິກເທົ່າໃດກ່ອນຟື້ນຕົວ.
* **ໃຊ້ເມື່ອໃດ.** ປັບຕຳແໜ່ງ stop-loss / take-profit ແລະຕັກກະ trailing ຈາກພຶດຕິກຳຈິງ.

---

## 🎯 ຈຸດປະສົງ

* ເບິ່ງກຳໄລສູງສຸດທີ່ແຕ່ລະ order ເປີດຢູ່ເຄີຍຮອດ (MFE)
* ເບິ່ງ drawdown ເລິກທີ່ສຸດທີ່ແຕ່ລະ order ເປີດຢູ່ຜ່ານມາໄດ້ (MAE)
* ເວລາຂອງທັງສອງຄ່າສູງສຸດ/ຕ່ຳສຸດ (ເຊີບເວີ ແລະ UTC)
* ຂັບເຄື່ອນການຕັດສິນໃຈ SL/TP ແລະ trailing ຈາກຂໍ້ມູນ

---

## ລາຍເຊັນ method

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ Request:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ເວລາເລີ່ມ ISO-8601; ວ່າງ = ປະຫວັດທັງໝົດ
  string from_utc = 2;   // ເວລາເລີ່ມ ISO-8601 ເປັນ UTC
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // ເວລາທີ່ກຳໄລຮອດຈຸດສູງສຸດ
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — P/L ລອຍຕົວທີ່ດີທີ່ສຸດ
  Timestamp min_unrealized_time = 6;      // ເວລາທີ່ຂາດທຶນຮອດຈຸດເລິກທີ່ສຸດ
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — P/L ລອຍຕົວທີ່ແຍ່ທີ່ສຸດ
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `from_time` | datetime, ທາງເລືອກ | ຈຸດເລີ່ມຂອງຊ່ວງເວລາ; ຖືກ serialize ເປັນສະຕຣິງ ISO-8601. ລະເວັ້ນເພື່ອເອົາປະຫວັດທັງໝົດ. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກຄຳຮ້ອງຂໍ. |

---

## ⬆️ ຂໍ້ມູນອອກ — `TradeUnrealizedPLData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | ໜຶ່ງລາຍການຕໍ່ order ທີ່ມີຂໍ້ມູນການເຄື່ອນໄຫວ |

ແຕ່ລະ `TradeUnrealizedExtremaData`:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ຂອງ order |
| `symbol` | `str` | ສັນຍາລັກ |
| `max_unrealized_pl` | `float` | **MFE** — P/L ລອຍຕົວສູງສຸດທີ່ຮອດ |
| `max_unrealized_time` / `_utc` | `datetime` | ເວລາທີ່ MFE ເກີດຂຶ້ນ (ເຊີບເວີ / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — P/L ລອຍຕົວຕ່ຳສຸດທີ່ຮອດ |
| `min_unrealized_time` / `_utc` | `datetime` | ເວລາທີ່ MAE ເກີດຂຶ້ນ (ເຊີບເວີ / UTC) |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **MFE ກັບ MAE.** `max_unrealized_pl` ແມ່ນວ່າການເທຣດດີຂຶ້ນໄດ້ເທົ່າໃດ (Maximum Favorable Excursion); `min_unrealized_pl` ແມ່ນວ່າມັນແຍ່ລົງໄດ້ເທົ່າໃດ (Maximum Adverse Excursion). ທັງສອງເປັນຄ່າ*ລອຍຕົວ*ທີ່ເຫັນຂະນະ order ເປີດຢູ່, ບໍ່ແມ່ນຜົນທີ່ຮັບຮູ້ແລ້ວ.
* **ໃຊ້ເພື່ອກຳນົດຂະໜາດ stop.** ຖ້າຕົວຊະນະມັກຫຼຸດໄປທີ່ −15 pips (MAE) ກ່ອນແລ່ນຕໍ່, stop −10 pip ແຄບເກີນໄປ. ຖ້າ MFE ສູງກວ່າຈຸດອອກຈິງຫຼາຍ, TP ຂອງທ່ານກຳລັງປະເງິນໄວ້ເທິງໂຕະ.
* **ເຄື່ອງໝາຍສຳຄັນ.** `max_unrealized_pl` ມັກ ≥ 0 ແລະ `min_unrealized_pl` ມັກ ≤ 0, ແຕ່ການເທຣດທີ່ບໍ່ເຄີຍມີກຳໄລອາດມີ MFE ເປັນລົບ — ຢ່າສົມມຸດວ່າເປັນບວກ.
* **ເວລາເປັນ protobuf Timestamp** — ແປງດ້ວຍ `.ToDatetime()`.
* **`from_time` ຈຳກັດຊຸດຂໍ້ມູນ**; ລະເວັ້ນເພື່ອເອົາທຸກຢ່າງທີ່ມີ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ຕາຕະລາງ MFE / MAE

ສະແດງຕໍ່ order ວ່າມັນແລ່ນໄປທາງທີ່ເອື້ອທ່ານໄກເທົ່າໃດ ແລະຫຼຸດລົງເລິກເທົ່າໃດ.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Ticket':>10} {'ສັນຍາລັກ':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) stop ຂອງຂ້ອຍແຄບເກີນໄປບໍ?

ຫາຕົວຊະນະທີ່ກ່ອນໜ້ານີ້ຕົກລົງໄປຂາດທຶນ — MAE ຂອງພວກມັນບອກໄລຍະ stop ທີ່ພວກມັນຕ້ອງການຈິງ.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # ເລິກທີ່ສຸດກ່ອນ
    print(f"{len(deep)} order ຫຼຸດຕ່ຳກວ່າ {threshold:.2f} ກ່ອນໜ້ານີ້:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} ເມື່ອ {when:%Y-%m-%d %H:%M}")
```

### 3) ຕົວກວດການຄືນກຳໄລ

ເນັ້ນ order ທີ່ຮອດຈຸດສູງທີ່ແນ່ນອນ — ຜູ້ສະໝັກທີ່ trailing stop ຫຼື TP ກ່ອນໜ້ານີ້ອາດລັອກໄດ້ຫຼາຍກວ່າ.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: ຮອດຈຸດສູງ {e.max_unrealized_pl:.2f} "
                  f"(ແຍ່ທີ່ສຸດ {e.min_unrealized_pl:.2f}) — ທົບທວນການອອກ/trailing")
```

---

## ⚠️ ຂໍ້ຄວນລະວັງ

* **ສະເພາະ order ທີ່ເປີດຢູ່.** ຄ່າສູງສຸດ/ຕ່ຳສຸດເຫຼົ່ານີ້ອະທິບາຍເສັ້ນທາງຈົນປັດຈຸບັນຂອງ order ທີ່ເປີດຢູ່; ສຳລັບຜົນການເທຣດທີ່ປິດແລ້ວ ໃຊ້ [orders_history](../2. Orders_History/orders_history.md) ຫຼື [trade_stats](trade_stats.md).
* **ລອຍຕົວ, ບໍ່ແມ່ນຮັບຮູ້ແລ້ວ.** MFE ສູງບໍ່ໄດ້ໝາຍຄວາມວ່າທ່ານໄດ້ຮັບມັນ — ນັ້ນແມ່ນຈຸດປະສົງຂອງການກວດການຄືນກຳໄລ.
* **ວ່າງເມື່ອບໍ່ມີ order ເປີດ.** ເມື່ອບໍ່ມີ order ເປີດ, `extrema` ວ່າງ — ຈັດກໍລະນີສູນ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ມີ order ເປີດຢູ່.** `extrema` ບໍ່ວ່າງ; ສຳລັບແຕ່ລະລາຍການ `max_unrealized_pl >= min_unrealized_pl`.
* **ບັນຊີບໍ່ມີ order ເປີດ.** ສົ່ງຄືນລາຍການ `extrema` ວ່າງໂດຍບໍ່ມີຂໍ້ຜິດພາດ.
* **ກວດເວລາ.** `min_unrealized_time` / `max_unrealized_time` ແປງເປັນ datetime ທີ່ຢູ່ຫຼັງເວລາເປີດຂອງ order.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສະຫຼຸບບັນຊີ](account_summary.md)
* [ສະຖິຕິການເທຣດ](trade_stats.md)
* [ເສັ້ນ equity](equity_history.md)
* [ສະຖິຕິ + equity + ການເທຣດ](trade_stats_equity_history.md)

* **ກັບໄປທີ່:** [ຂໍ້ມູນບັນຊີ — ພາບລວມ](Account_Information.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
