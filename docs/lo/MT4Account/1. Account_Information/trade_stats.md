# ສະຖິຕິການເທຣດ

> ສະຖິຕິການເທຣດແບບສະຫຼຸບ — profit factor, ຊະນະ/ແພ້, drawdown, expectancy ແລະການແຍກຕາມຕະຫຼາດ ໃນການເອີ້ນຄັ້ງດຽວ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.trade_stats(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** ການສະຫຼຸບຜົນການເທຣດຂອງທ່ານ: ອັດຕາສ່ວນຫຼັກ, drawdown, ແລະການແຍກຕາມຕະຫຼາດ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ຕົວເລກທີ່ແດຊບອດ ຫຼືການທົບທວນປະຈຳອາທິດຕ້ອງການ — ໂດຍບໍ່ຕ້ອງຄຳນວນເອງຈາກປະຫວັດດິບ.
* **ໃຊ້ເມື່ອໃດ.** ການລາຍງານ, ການກວດຜົນເປັນໄລຍະ, ໜ້າຈໍ "ຂ້ອຍເຮັດໄດ້ດີປານໃດ?".

---

## 🎯 ຈຸດປະສົງ

* Profit factor, expectancy, Sharpe ratio, GHPR, Z-score
* ຈຳນວນ ແລະເປີເຊັນຊະນະ/ແພ້
* Drawdown ຂອງຍອດເງິນ ແລະ equity (ຄ່າສົມບູນ ແລະສຳພັນ)
* ການແຍກຕາມຕະຫຼາດ (ການເທຣດ, lots, ກຳໄລ, ອັດຕາຊະນະ)
* ຍອດລວມບັນຊີ: ການຝາກ, ການຖອນ, ການເຕີບໂຕ %

---

## ລາຍເຊັນ method

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ Request:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ເວລາເລີ່ມ ISO-8601; ວ່າງ = ປະຫວັດທັງໝົດ
  string from_utc = 2;   // ເວລາເລີ່ມ ISO-8601 ເປັນ UTC
}
```

**ຂໍ້ຄວາມ Payload (ລະດັບເທິງ):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // ກຳໄລທີ່ເປີດຢູ່/ມື້/ອາທິດ/ເດືອນ/ລວມ
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // ເປີເຊັນ
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // ເປີເຊັນ
  repeated MarketTradeCountData markets = 6; // ການແຍກຕາມສັນຍາລັກ
  ProfitabilityData profitability = 7;       // ຈຳນວນ ແລະເປີເຊັນຊະນະ/ແພ້
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pips ແລະເງິນ
  double ghpr = 25;                          // ອັດຕາຜົນຕອບແທນທາງເລຂາຄະນິດຕໍ່ຊ່ວງຖື
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ ຂໍ້ມູນອອກ — `StatsData`

ຄ່າ **scalar** ຫຼັກ:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `profit_factor` | `float` | ກຳໄລລວມ ÷ ຂາດທຶນລວມ (> 1 ແມ່ນມີກຳໄລ) |
| `expectancy` | `ExpectancyData` | ຜົນທີ່ຄາດໄວ້ຕໍ່ການເທຣດ (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | ຜົນຕອບແທນທີ່ປັບຕາມຄວາມສ່ຽງ |
| `ghpr` | `float` | ອັດຕາຜົນຕອບແທນທາງເລຂາຄະນິດຕໍ່ຊ່ວງຖື |
| `standard_deviation` | `float` | ສ່ວນບ່ຽງເບນມາດຕະຖານຂອງຜົນການເທຣດ |
| `pips` / `lots` / `comissions` | `float` | pips ລວມ, lots ທີ່ເທຣດ, ຄ່ານາຍໜ້າ |
| `trades` | `int` | ຈຳນວນການເທຣດທັງໝົດ |
| `growth_percent` | `float` | ການເຕີບໂຕຂອງບັນຊີ, % |
| `deposits` / `withdrawals` | `float` | ຍອດລວມໃນສະກຸນເງິນຝາກ |
| `max_balance_drawdown_raw` | `float` | Drawdown ຍອດເງິນທີ່ແຍ່ທີ່ສຸດ (ເງິນ) |
| `max_balance_drawdown_relative` | `float` | Drawdown ຍອດເງິນທີ່ແຍ່ທີ່ສຸດ (%) |
| `max_equity_drawdown_raw` | `float` | Drawdown equity ທີ່ແຍ່ທີ່ສຸດ (ເງິນ) |
| `max_equity_drawdown_relative` | `float` | Drawdown equity ທີ່ແຍ່ທີ່ສຸດ (%) |
| `average_trade_length` | `str` | ເວລາຖືສະເລ່ຍ |

**ຂໍ້ຄວາມຍ່ອຍ** ທີ່ຊ້ອນຢູ່:

| ຟິວ | ຂໍ້ຄວາມ | ຟິວຫຼັກ |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **`summary` ແມ່ນບລັອກ "ມື້ນີ້/ອາທິດນີ້/ເດືອນນີ້"** — ເໝາະສຳລັບວິດເຈັດ P/L ແບບກະທັດຮັດ, ແຍກຈາກອັດຕາສ່ວນຕະຫຼອດຊີວິດບັນຊີ.
* **Drawdown ມີສອງແບບ:** ຍອດເງິນ ກັບ equity, ແຕ່ລະແບບມີທັງເງິນດິບ ແລະ % ສຳພັນ. Drawdown ຂອງ equity ມັກເປັນຄ່າທີ່ສຳຄັນສຳລັບຄວາມສ່ຽງ.
* **`markets` ແມ່ນການແຍກຜົນຕາມສັນຍາລັກ** — ວົນຊ້ຳເພື່ອເບິ່ງວ່າສິນຄ້າໃດກຳໄລ ຫຼືຂາດທຶນຈິງ.
* **ລະວັງການສະກົດໃນ proto.** ຊື່ຟິວໃຊ້ການສະກົດຂອງເຊີບເວີ: `comissions`, `tiket`, `won_persent` — ໃຊ້ຕາມນັ້ນ.
* **`from_time` ຕັດຊ່ວງເວລາ.** ລະເວັ້ນເພື່ອເອົາປະຫວັດບັນຊີທັງໝົດ; ສົ່ງເຂົ້າເພື່ອຈຳກັດສະຖິຕິໃຫ້ຊ່ວງໃດໜຶ່ງ (ເຊັ່ນ ເດືອນນີ້) — ມັນຖືກສົ່ງເປັນສະຕຣິງ ISO-8601.
* **ໃຊ້ຄູ່ກັບ [equity_history](equity_history.md).** ໃຊ້ `trade_stats` ສຳລັບຕົວເລກ ແລະ `equity_history` ສຳລັບເສັ້ນ, ຫຼື [trade_stats_equity_history](trade_stats_equity_history.md) ເພື່ອໄດ້ທັງສອງໃນການເອີ້ນຄັ້ງດຽວ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ລາຍງານຜົນປະຈຳອາທິດ

ແປງສະຖິຕິເປັນແຖວລາຍງານທີ່ອ່ານງ່າຍ — ແບບທີ່ທ່ານບັນທຶກ log ຫຼືສົ່ງໄປຊ່ອງ.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── ຜົນການດຳເນີນງານ ──────────────────────────────")
    print(f" ການເທຣດ        : {s.trades}  (ຊະນະ {win_rate:.1f}%)")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" Expectancy    : {s.expectancy.dollar:+.2f} / ການເທຣດ")
    print(f" ການເຕີບໂຕ        : {s.growth_percent:+.2f}%")
    print(f" DD ສູງສຸດ (eq)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" ອາທິດນີ້     : {s.summary.week_profit:+,.2f}")
```

### 2) ຕະຫຼາດໃດທີ່ມີກຳໄລ?

ຈັດອັນດັບການແຍກຕາມຕະຫຼາດ ເພື່ອຕັດຕົວທີ່ຂາດທຶນ ແລະເພີ່ມຂະໜາດຕົວທີ່ຊະນະ.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'ສັນຍາລັກ':<10}{'ການເທຣດ':>7}{'ຊະນະ%':>7}{'ກຳໄລ':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"ແຍ່ທີ່ສຸດ: {worst.market_name} ({worst.profit:,.2f}) — ທົບທວນ ຫຼືປິດໃຊ້")
```

### 3) ກວດສຸຂະພາບຕັ້ງແຕ່ຕົ້ນເດືອນ

ຈຳກັດສະຖິຕິໃຫ້ເດືອນປັດຈຸບັນ ແລະຕິດທຸງເມື່ອ profit factor ອ່ອນ.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"ຕົ້ນເດືອນຈົນປັດຈຸບັນ: ການເທຣດ={s.trades} PF={s.profit_factor:.2f} "
          f"ຜົນ={s.summary.month_profit:+,.2f} -> {'ປົກກະຕິ' if ok else 'ອ່ອນ'}")
    return ok
```

---

## ⚠️ ຂໍ້ຄວນລະວັງ

* **ປະຫວັດວ່າງ.** ບັນຊີໃໝ່ທີ່ຍັງບໍ່ມີການເທຣດປິດຈະສົ່ງຄືນສະຖິຕິເປັນສູນ — ກວດການຫານ (ເຊັ່ນ ຢ່າເຊື່ອ `profit_factor` ເມື່ອ `trades == 0`).
* **ອາດໜັກ.** ລາຍການ `markets` ເຕີບຕາມຈຳນວນສັນຍາລັກທີ່ເທຣດ; ສະຫຼຸບແທນທີ່ຈະພິມທັງໝົດກໍໄດ້.
* **ການສະກົດພິເສດ.** `comissions`, `tiket`, `won_persent` ແມ່ນຊື່ຟິວຈິງ — ການເຂົ້າເຖິງ attribute ທີ່ເບິ່ງຄືຜິດສະກົດແມ່ນຖືກຕ້ອງ.
* **ຮູ້ຂອບເຂດ.** ຕົວເລກສະທ້ອນຊ່ວງ `from_time` (ຫຼືປະຫວັດທັງໝົດຖ້າລະເວັ້ນ) — ຢ່າປຽບການເອີ້ນທີ່ຈຳກັດເດືອນກັບການເອີ້ນຕະຫຼອດຊີວິດບັນຊີ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເສັ້ນທາງປົກກະຕິ (ສາທິດທີ່ມີປະຫວັດ).** `trades > 0`, `profit_factor` ເປັນຄ່າຈຳກັດ, `len(markets) >= 1`.
* **ບັນຊີໃໝ່.** ເມື່ອບໍ່ມີການເທຣດປິດ, ຢືນຢັນວ່າການເອີ້ນຍັງສຳເລັດ ແລະລາຍງານຂອງທ່ານຈັດການຄ່າສູນໂດຍບໍ່ຫານດ້ວຍສູນ.
* **ການຈຳກັດຊ່ວງ.** `from_time` ເປັນມື້ນີ້ ກັບ ໜຶ່ງປີກ່ອນ ສົ່ງຄືນຈຳນວນ `trades` ຕ່າງກັນ; ຢືນຢັນວ່າຈຳນວນທີ່ຈຳກັດ ≤ ຈຳນວນເຕັມ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສະຫຼຸບບັນຊີ](account_summary.md)
* [ຄ່າສູງສຸດ/ຕ່ຳສຸດຂອງ P/L ທີ່ຍັງບໍ່ທັນຮັບຮູ້](trade_unrealized_pl.md)
* [ເສັ້ນ equity](equity_history.md)
* [ສະຖິຕິ + equity + ການເທຣດ](trade_stats_equity_history.md)

* **ກັບໄປທີ່:** [ຂໍ້ມູນບັນຊີ — ພາບລວມ](Account_Information.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
