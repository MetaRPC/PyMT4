# ເສັ້ນ equity

> ຊຸດຂໍ້ມູນຕາມເວລາຂອງຈຸດຍອດເງິນ/equity ພ້ອມ drawdown ທີ່ກຳລັງດຳເນີນຢູ່ — ເສັ້ນ equity ຂອງທ່ານ ພ້ອມວາດກຣາຟ ຫຼືສົ່ງອອກ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.equity_history(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** ລາຍການຈຸດຕາມລຳດັບເວລາ ແຕ່ລະຈຸດມີຍອດເງິນ, equity, drawdown ທີ່ກຳລັງດຳເນີນຢູ່ ແລະກະແສເງິນສົດໃນຊ່ວງນັ້ນ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອວາດເສັ້ນ equity, ວັດ drawdown ສູງສຸດ, ຫຼືສົ່ງອອກຜົນການດຳເນີນງານໄປຍັງຕາຕະລາງ.
* **ໃຊ້ເມື່ອໃດ.** ການລາຍງານ, ການວາດກຣາຟ, ການວິເຄາະ drawdown.

---

## 🎯 ຈຸດປະສົງ

* ຍອດເງິນ ແລະ equity ຕາມເວລາ (ເສັ້ນ)
* Drawdown ຂອງຍອດເງິນ/equity ທີ່ກຳລັງດຳເນີນຢູ່ (ເງິນ ແລະ %)
* P/L ທີ່ຮັບຮູ້ແລ້ວ / ຍັງບໍ່ທັນຮັບຮູ້ ແລະກະແສເງິນສົດຕໍ່ຈຸດ
* ສົ່ງຂໍ້ມູນໃຫ້ກຣາຟ, ການສົ່ງອອກ CSV ແລະລາຍງານຄວາມສ່ຽງ

---

## ລາຍເຊັນ method

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ Request:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ເວລາເລີ່ມ ISO-8601; ວ່າງ = ປະຫວັດທັງໝົດ
  string from_utc = 2;          // ເວລາເລີ່ມ ISO-8601 ເປັນ UTC
  bool exclude_same_bars = 3;   // ລວມຈຸດທີ່ເທົ່າກັນຕິດຕໍ່ກັນ
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // ເປີເຊັນ
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // ເປີເຊັນ
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // ການຝາກ/ຖອນທີ່ຈຸດນີ້
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `from_time` | datetime, ທາງເລືອກ | ຈຸດເລີ່ມຂອງຊ່ວງເວລາ; ຖືກ serialize ເປັນສະຕຣິງ ISO-8601. ລະເວັ້ນເພື່ອເອົາປະຫວັດທັງໝົດ. |
| `exclude_same_bars` | bool, ທາງເລືອກ | ລວມຈຸດທີ່ເທົ່າກັນຕິດຕໍ່ກັນ ເພື່ອຫຍໍ້ payload. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກຄຳຮ້ອງຂໍ. |

---

## ⬆️ ຂໍ້ມູນອອກ — `EquityHistoryData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | ຈຸດຂອງເສັ້ນ equity ຕາມລຳດັບເວລາ |

ແຕ່ລະ `EquityPointData`:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | ເວລາຂອງຈຸດ (ເຊີບເວີ / UTC) |
| `balance` | `float` | ຍອດເງິນທີ່ຈຸດນີ້ |
| `equity` | `float` | Equity ທີ່ຈຸດນີ້ |
| `balance_drawdown_raw` / `_relative` | `float` | Drawdown ຂອງຍອດເງິນ (ເງິນ / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Drawdown ຂອງ equity (ເງິນ / %) |
| `realized_pl` | `float` | P/L ທີ່ຮັບຮູ້ແລ້ວຈົນເຖິງຈຸດນີ້ |
| `unrealized_pl` | `float` | P/L ລອຍຕົວທີ່ຈຸດນີ້ |
| `cash_flow` | `float` | ການຝາກ/ຖອນທີ່ນຳໃຊ້ທີ່ຈຸດນີ້ |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **Drawdown ຖືກຄຳນວນໄວ້ລ່ວງໜ້າ.** ທ່ານບໍ່ຕ້ອງຫາຈຸດສູງສຸດທີ່ກຳລັງດຳເນີນຢູ່ເອງ — `equity_drawdown_relative` ແມ່ນ % ທີ່ຕ່ຳກວ່າຈຸດສູງສຸດທີ່ເຄີຍຮອດ ໃນແຕ່ລະຈຸດແລ້ວ.
* **`cash_flow` ແຍກການຝາກອອກຈາກການເທຣດ.** ການເພີ່ມຂຶ້ນຂອງ `balance` ທີ່ກົງກັບ `cash_flow` ແມ່ນການຝາກ/ຖອນ ບໍ່ແມ່ນການເທຣດ — ຍົກເວັ້ນມັນເມື່ອວັດຜົນການເທຣດ.
* **Payload ນີ້ອາດໃຫຍ່.** ບັນຊີທີ່ໃຊ້ມາດົນມີຫຼາຍຈຸດ; ສົ່ງ `from_time` ເພື່ອຈຳກັດຊ່ວງ ແລະ/ຫຼື `exclude_same_bars=True` ເພື່ອຕັດຊ່ວງທີ່ຮາບພຽງ.
* **ເວລາເປັນ protobuf Timestamp** — ແປງດ້ວຍ `.ToDatetime()`.
* **ໃຊ້ຄູ່ກັບ [trade_stats](trade_stats.md).** ໃຊ້ `trade_stats` ສຳລັບອັດຕາສ່ວນຫຼັກ ແລະ `equity_history` ສຳລັບເສັ້ນ, ຫຼື [trade_stats_equity_history](trade_stats_equity_history.md) ເພື່ອດຶງທັງສອງພ້ອມກັນ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ສົ່ງອອກເສັ້ນເປັນ CSV

ສົ່ງອອກເສັ້ນ equity ເພື່ອວາດໃນຕາຕະລາງ ຫຼື notebook.

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"ຂຽນ {len(data.points)} ຈຸດ -> {path}")
```

### 2) Drawdown ສູງສຸດຈາກເສັ້ນ

ຫາການຫຼຸດລົງຂອງ equity ທີ່ເລິກທີ່ສຸດ ແລະເວລາທີ່ມັນເກີດຂຶ້ນ.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("ບໍ່ມີປະຫວັດ equity")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"Drawdown equity ສູງສຸດ: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) ເມື່ອ {when:%Y-%m-%d %H:%M} UTC")
```

### 3) ຜົນຈາກການເທຣດຢ່າງດຽວ (ຕັດການຝາກອອກ)

ແຍກຜົນການເທຣດອອກຈາກການຝາກ/ຖອນ ໂດຍໃຊ້ `cash_flow`.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"ຍອດເງິນ {start:,.2f} -> {end:,.2f} | ຝາກ/ຖອນ {net_cash:+,.2f} "
          f"| P/L ການເທຣດ {trading:+,.2f}")
    return trading
```

---

## ⚠️ ຂໍ້ຄວນລະວັງ

* **Payload ໃຫຍ່.** ປະຫວັດທັງໝົດອາດໃຫຍ່ — ຈຳກັດດ້ວຍ `from_time` ແລະ/ຫຼື `exclude_same_bars=True`; ພິມຈຳນວນ ແທນທີ່ຈະພິມທຸກຈຸດ.
* **ການຝາກເຮັດໃຫ້ສ່ວນຕ່າງຍອດເງິນດິບຜິດເພ້ຍນ.** ໃຊ້ `cash_flow` ເພື່ອແຍກ P/L ການເທຣດອອກຈາກການເຕີມເງິນເຂົ້າບັນຊີ.
* **ປະຫວັດວ່າງ.** ບັນຊີໃໝ່ສົ່ງຄືນລາຍການ `points` ວ່າງ — ກວດກ່ອນເຂົ້າເຖິງ `points[0]` / `points[-1]`.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເສັ້ນທາງປົກກະຕິ (ສາທິດທີ່ມີປະຫວັດ).** `points` ບໍ່ວ່າງ ແລະຮຽງຕາມເວລາ; `equity_drawdown_relative >= 0` ສຳລັບທຸກຈຸດ.
* **`exclude_same_bars`.** ການເອີ້ນແບບລວມຈຸດສົ່ງຄືນຈຳນວນຈຸດບໍ່ເກີນການເອີ້ນແບບເຕັມ.
* **ການຈຳກັດຊ່ວງ.** `from_time` ທີ່ໃກ້ປັດຈຸບັນສົ່ງຄືນຈຳນວນຈຸດໜ້ອຍກວ່າປະຫວັດທັງໝົດ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສະຫຼຸບບັນຊີ](account_summary.md)
* [ສະຖິຕິການເທຣດ](trade_stats.md)
* [ຄ່າສູງສຸດ/ຕ່ຳສຸດຂອງ P/L ທີ່ຍັງບໍ່ທັນຮັບຮູ້](trade_unrealized_pl.md)
* [ສະຖິຕິ + equity + ການເທຣດ](trade_stats_equity_history.md)

* **ກັບໄປທີ່:** [ຂໍ້ມູນບັນຊີ — ພາບລວມ](Account_Information.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
