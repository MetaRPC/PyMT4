# ສະຖິຕິ + equity + ການເທຣດ

> ສະຖິຕິ, ເສັ້ນ equity **ແລະ** ລາຍການການເທຣດ — ທຸກສິ່ງທີ່ລາຍງານຜົນຕ້ອງການ ໃນການເອີ້ນຄັ້ງດຽວ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.trade_stats_equity_history(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** Payload ລວມ: `StatsData` ດຽວກັນກັບ [trade_stats](trade_stats.md), `charts` ຂອງ equity (ຈຸດດຽວກັນກັບ [equity_history](equity_history.md)), ພ້ອມລາຍການການເທຣດທີ່ປິດແລ້ວ ແລະທີ່ເປີດຢູ່.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ສ້າງລາຍງານເຕັມ (ຕົວເລກ + ເສັ້ນ + ການເທຣດ) ໂດຍບໍ່ຕ້ອງເອີ້ນແຍກສາມຄັ້ງ.
* **ໃຊ້ເມື່ອໃດ.** ໜ້າຈໍລາຍງານ/ສົ່ງອອກ ທີ່ຕ້ອງການຂໍ້ມູນສອດຄ່ອງ ແລະໄດ້ຄັ້ງດຽວ.

---

## 🎯 ຈຸດປະສົງ

* ສະຖິຕິຫຼັກ (`stats`)
* ຈຸດຂອງເສັ້ນ equity (`charts`)
* ການເທຣດທີ່ປິດແລ້ວ (`trades`) ແລະການເທຣດທີ່ເປີດຢູ່ປັດຈຸບັນ (`open_trades`)
* ການເອີ້ນຄັ້ງດຽວສຳລັບລາຍງານຄົບຖ້ວນ

---

## ລາຍເຊັນ method

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ Request:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ເວລາເລີ່ມ ISO-8601; ວ່າງ = ປະຫວັດທັງໝົດ
  string from_utc = 2;          // ເວລາເລີ່ມ ISO-8601 ເປັນ UTC
  bool exclude_same_bars = 3;   // ລວມຈຸດ equity ທີ່ເທົ່າກັນຕິດຕໍ່ກັນ
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // ເບິ່ງ trade_stats
  repeated EquityPointData charts = 2;         // ເບິ່ງ equity_history
  repeated TradeHistoryItemData trades = 3;    // ການເທຣດທີ່ປິດແລ້ວ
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

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `from_time` | datetime, ທາງເລືອກ | ຈຸດເລີ່ມຂອງຊ່ວງເວລາ; ຖືກ serialize ເປັນສະຕຣິງ ISO-8601. ລະເວັ້ນເພື່ອເອົາປະຫວັດທັງໝົດ. |
| `exclude_same_bars` | bool, ທາງເລືອກ | ລວມຈຸດ equity ທີ່ເທົ່າກັນຕິດຕໍ່ກັນ ເພື່ອຫຍໍ້ `charts`. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກຄຳຮ້ອງຂໍ. |

---

## ⬆️ ຂໍ້ມູນອອກ — `StatsWithChartsData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `stats` | `StatsData` | ສະຖິຕິຫຼັກ — ເບິ່ງ [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | ຈຸດຂອງເສັ້ນ equity — ເບິ່ງ [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | ການເທຣດທີ່ປິດແລ້ວ |
| `open_trades` | `list[TradeHistoryItemData]` | ການເທຣດທີ່ເປີດຢູ່ປັດຈຸບັນ |

ແຕ່ລະ `TradeHistoryItemData`:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ຂອງການເທຣດ |
| `symbol` | `str` | ສັນຍາລັກ |
| `is_buy` | `bool` | True = ຊື້, False = ຂາຍ |
| `lots` | `float` | ປະລິມານ |
| `open_price` / `close_price` | `float` | ລາຄາເຂົ້າ / ອອກ |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | ເວລາເຂົ້າ / ອອກ |
| `profit` | `float` | ກຳໄລການເທຣດ (ບໍ່ລວມ commission/swap) |
| `commission` / `swap` | `float` | ຕົ້ນທຶນ |
| `comment` | `str` | ຄຳເຫັນຂອງ order |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ການເອີ້ນຄັ້ງດຽວ, ສາມມຸມມອງ.** `stats` ແມ່ນສະຫຼຸບ, `charts` ແມ່ນເສັ້ນ, `trades`/`open_trades` ແມ່ນແຖວດິບ — ທຸກຢ່າງສອດຄ່ອງກັນ ເພາະເປັນພາບຖ່າຍດຽວ.
* **ຜົນສຸດທິຕໍ່ການເທຣດ** ແມ່ນ `profit + commission + swap` (commission ແລະ swap ມັກເປັນຄ່າລົບ). ຢ່າລືມຕົ້ນທຶນເມື່ອລວມຍອດ.
* **`is_buy` ແມ່ນດ້ານ** — ບໍ່ມີ enum ປະເພດ order ແຍກຢູ່ນີ້; `True` = long, `False` = short.
* **ອາດໃຫຍ່.** `charts` ແລະ `trades` ເຕີບຕາມອາຍຸບັນຊີ — ຈຳກັດດ້ວຍ `from_time` ແລະ `exclude_same_bars=True` ສຳລັບເສັ້ນ.
* **ໃຊ້ວິທີນີ້ແທນການເອີ້ນສາມຄັ້ງ** ເມື່ອຕ້ອງການທັງສາມພ້ອມກັນ; ໃຊ້ method ແຍກເມື່ອຕ້ອງການພຽງອັນດຽວ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ລາຍງານເຕັມໃນການເອີ້ນຄັ້ງດຽວ

ດຶງທຸກຢ່າງ ແລະພິມຫົວລາຍງານແບບກະທັດຮັດ.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── ລາຍງານ ───────────────────────────────────")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" ການເທຣດ        : {s.trades}  (ເປີດຢູ່ຕອນນີ້: {len(r.open_trades)})")
    print(f" ການເຕີບໂຕ        : {s.growth_percent:+.2f}%")
    print(f" ຈຸດ equity : {len(r.charts)}")
    print(f" ການເທຣດທີ່ປິດແລ້ວ : {len(r.trades)}")
```

### 2) ຕາຕະລາງການເທຣດທີ່ປິດຫຼ້າສຸດ

ສະແດງການເທຣດທີ່ປິດຫຼ້າສຸດສອງສາມລາຍການ ພ້ອມດ້ານ, ຂະໜາດ ແລະຜົນສຸດທິ.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Ticket':>10} {'ສັນຍາລັກ':<8} {'ດ້ານ':<5} {'Lots':>6} {'ສຸດທິ':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) ຄວາມສ່ຽງທີ່ເປີດຢູ່ຕອນນີ້

ສະຫຼຸບການເທຣດທີ່ເປີດຢູ່ປັດຈຸບັນ (ຈຳນວນ, lots, P/L ລອຍຕົວ) ໂດຍກົງຈາກ `open_trades`.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"ການເທຣດທີ່ເປີດຢູ່: {len(r.open_trades)} | lots: {lots:.2f} | ລອຍຕົວ: {floating:+.2f}")
```

---

## ⚠️ ຂໍ້ຄວນລະວັງ

* **ການເອີ້ນທີ່ໜັກທີ່ສຸດໃນກຸ່ມ.** ມັນສົ່ງຄືນສະຖິຕິ + ເສັ້ນ + ທຸກການເທຣດ — ຈຳກັດມັນ (`from_time`, `exclude_same_bars`) ແລະສະຫຼຸບ ແທນທີ່ຈະຖອກທຸກແຖວ.
* **ຕົ້ນທຶນແຍກຢູ່.** `profit` ບໍ່ລວມ `commission` ແລະ `swap`; ບວກພວກມັນເພື່ອໄດ້ຜົນສຸດທິທີ່ແທ້ຈິງ.
* **ບັນຊີວ່າງ.** `trades`, `open_trades` ແລະ `charts` ອາດວ່າງທັງໝົດ — ກວດກ່ອນເຂົ້າເຖິງດັດຊະນີ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເສັ້ນທາງປົກກະຕິ (ສາທິດທີ່ມີປະຫວັດ).** `stats.trades` ເທົ່າກັບ `len(r.trades)` ສຳລັບຊ່ວງດຽວກັນ; `charts` ບໍ່ວ່າງ.
* **ເປີດ ກັບ ປິດ.** `len(open_trades)` ກົງກັບສິ່ງທີ່ [opened_orders](../2. Orders_History/opened_orders.md) ລາຍງານ.
* **ຄວາມສອດຄ່ອງ.** `stats` ຢູ່ນີ້ເທົ່າກັບການເອີ້ນ [trade_stats](trade_stats.md) ແຍກ ດ້ວຍ `from_time` ດຽວກັນ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສະຫຼຸບບັນຊີ](account_summary.md)
* [ສະຖິຕິການເທຣດ](trade_stats.md)
* [ຄ່າສູງສຸດ/ຕ່ຳສຸດຂອງ P/L ທີ່ຍັງບໍ່ທັນຮັບຮູ້](trade_unrealized_pl.md)
* [ເສັ້ນ equity](equity_history.md)

* **ກັບໄປທີ່:** [ຂໍ້ມູນບັນຊີ — ພາບລວມ](Account_Information.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
