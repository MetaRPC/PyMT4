# ສະຫຼຸບບັນຊີ (ແນະນຳ)

> ພາບຖ່າຍບັນຊີຄົບຖ້ວນ (ຍອດເງິນ, equity, margin, leverage, ສະກຸນເງິນ, ເວລາເຊີບເວີ) ໃນການເອີ້ນຄັ້ງດຽວ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.account_summary(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** ການເອີ້ນຄັ້ງດຽວທີ່ສົ່ງຄືນທຸກຄຸນສົມບັດສຳຄັນຂອງບັນຊີ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ວິທີທີ່ມີປະສິດທິພາບທີ່ສຸດໃນການອ່ານຍອດເງິນ/equity/margin ພ້ອມກັນ — ການເອີ້ນຄັ້ງດຽວ ແທນການເອີ້ນຫຼາຍຄັ້ງສຳລັບແຕ່ລະຟິວ.
* **ໃຊ້ເມື່ອໃດ.** ຕອນເລີ່ມ session (ສະແດງຂໍ້ມູນບັນຊີ / ກວດສອບສະຖານະ), ແລະກ່ອນການຕັດສິນໃຈດ້ານຄວາມສ່ຽງ ຫຼືການສົ່ງ order.

---

## 🎯 ຈຸດປະສົງ

* ວິທີທີ່ແນະນຳໃນການອ່ານສະຖານະບັນຊີ
* ຍອດເງິນ, equity, credit ໃນການເອີ້ນຄັ້ງດຽວ
* ເລກເຂົ້າສູ່ລະບົບ, ຊື່, ເຊີບເວີ, ບໍລິສັດ
* Leverage ແລະໂໝດການເທຣດ (DEMO/REAL)
* ສະກຸນເງິນ ແລະເວລາເຊີບເວີ

---

## ລາຍເຊັນ method

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ Request:**

```protobuf
message AccountSummaryRequest {
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກຄຳຮ້ອງຂໍ. |

---

## ⬆️ ຂໍ້ມູນອອກ — `AccountSummaryData`

| ຟິວ | ປະເພດ Proto | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | ເລກບັນຊີ |
| `account_balance` | double | `float` | ຍອດເງິນໃນສະກຸນເງິນຝາກ (ບໍ່ລວມ P/L ລອຍຕົວ) |
| `account_equity` | double | `float` | Equity = ຍອດເງິນ + P/L ລອຍຕົວຂອງ order ທີ່ເປີດຢູ່ |
| `account_user_name` | string | `str` | ເຈົ້າຂອງບັນຊີ |
| `account_leverage` | int64 | `int` | Leverage (ເຊັ່ນ 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | ຊື່ໂບຣກເກີ |
| `account_currency` | string | `str` | ສະກຸນເງິນຝາກ (ເຊັ່ນ USD) |
| `server_time` | Timestamp | `datetime` | ເວລາເຊີບເວີປັດຈຸບັນ |
| `server_time_utc` | Timestamp | `datetime` | ເວລາເຊີບເວີປັດຈຸບັນເປັນ UTC |
| `account_credit` | double | `float` | Credit ໃນສະກຸນເງິນຝາກ |
| `is_investor` | bool | `bool` | True ຖ້າເຊື່ອມຕໍ່ດ້ວຍລະຫັດ investor (ອ່ານຢ່າງດຽວ) |
| `utc_server_time_shift_minutes` | int32 | `int` | ການເລື່ອນເວລາເຊີບເວີຈາກ UTC, ເປັນນາທີ |
| `server_utc_offset_seconds` | int32 | `int` | ຄ່າເລື່ອນ UTC ຂອງເຊີບເວີ, ເປັນວິນາທີ |
| `account_margin` | double | `float` | Margin ທີ່ order ທີ່ເປີດຢູ່ກຳລັງໃຊ້ |
| `account_margin_free` | double | `float` | Free margin ທີ່ໃຊ້ໄດ້ສຳລັບ order ໃໝ່ |
| `account_margin_level` | double | `float` | Margin level % = equity / margin × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | ໂໝດການຄຳນວນ margin |
| `account_trade_allowed` | bool | `bool` | ອະນຸຍາດໃຫ້ເທຣດໃນບັນຊີ |
| `account_trade_expert` | bool | `bool` | ອະນຸຍາດໃຫ້ເທຣດດ້ວຍ Expert/ອັດຕະໂນມັດ |

---

## 🧱 enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `EnumAccountTradeMode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | ບັນຊີສາທິດ / ຝຶກຊ້ອມ |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | ບັນຊີແຂ່ງຂັນ |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | ບັນຊີຈິງ (live) |

### `EnumAccountMarginMode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | ລູກຄ້າຍ່ອຍ, netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | ແບບຈຳລອງ margin ຂອງຕະຫຼາດຫຼັກຊັບ |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | ລູກຄ້າຍ່ອຍ, hedging (ພົບທົ່ວໄປໃນ MT4) |

> ໃນ Python, ເຂົ້າເຖິງຄ່າຜ່ານໂມດູນ pb2, ເຊັ່ນ `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ການເອີ້ນຄັ້ງດຽວດີກວ່າຫຼາຍຄັ້ງ.** `account_summary()` ສົ່ງຄືນຍອດເງິນ, equity, margin, free margin ແລະ margin level ພ້ອມກັນ — ບໍ່ຕ້ອງແຍກເປັນຫຼາຍການເອີ້ນສຳລັບສິ່ງເຫຼົ່ານີ້.
* **`balance` ກັບ `equity`.** ຍອດເງິນບໍ່ນັບ order ທີ່ເປີດຢູ່; equity ລວມ P/L ລອຍຕົວຂອງພວກມັນ. ເມື່ອບັນຊີບໍ່ມີ order ເປີດ ສອງຄ່ານີ້ເທົ່າກັນ; ເມື່ອມີ order ເປີດ, `equity − balance` ຄື P/L ລອຍຕົວປັດຈຸບັນ.
* **ເງິນຢູ່ໃນສະກຸນເງິນຝາກ.** ທຸກຟິວທີ່ເປັນເງິນຢູ່ໃນ `account_currency`. ຢ່າປະສົມກັບສະກຸນເງິນອ້າງອີງຂອງສິນຄ້າໂດຍບໍ່ແປງ.
* **`margin_level` ເປັນ 0 ເມື່ອບໍ່ມີ order ເປີດ** (ການຫານດ້ວຍ margin ເປັນສູນຖືກລາຍງານເປັນ 0), ຈຶ່ງຄວນກວດກ່ອນປຽບກັບເກນຕັດຂາດທຶນ (stop-out).
* **ເວລາເຊີບເວີ.** `server_time` / `server_time_utc` ເປັນ protobuf Timestamp — ໃຊ້ `.ToDatetime()`; `server_utc_offset_seconds` ບອກຄ່າເລື່ອນຂອງໂບຣກເກີ.
* **session ອ່ານຢ່າງດຽວ.** ຖ້າ `is_investor` ເປັນ true (ລະຫັດ investor) ຫຼື `account_trade_allowed` ເປັນ false, ການເອີ້ນເທຣດຈະຖືກປະຕິເສດ — ກວດສິ່ງເຫຼົ່ານີ້ກ່ອນສົ່ງ order.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ສະແດງຂໍ້ມູນບັນຊີຕອນເລີ່ມ session

ພິມຂໍ້ມູນບັນຊີທີ່ຊັດເຈນເມື່ອ bot ເຊື່ອມຕໍ່ — ສະດວກສຳລັບ log ແລະການກວດສອບສະຖານະ.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" ບັນຊີ #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" ໂບຣກເກີ : {s.account_company_name}")
    print(f" ຍອດເງິນ: {s.account_balance:,.2f} {s.account_currency}")
    print(f" Equity : {s.account_equity:,.2f}  (ລອຍຕົວ {floating:+,.2f})")
    print(f" Margin : ໃຊ້ແລ້ວ {s.account_margin:,.2f} / ວ່າງ {s.account_margin_free:,.2f}")
    print(f" Leverage 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) ປະຕູຄວາມສ່ຽງກ່ອນເທຣດ

ປະຕິເສດການເປີດ order ໃໝ່ ຈົນກວ່າບັນຊີຈະຮັບໄດ້ຈິງ — ຕົວກວດທີ່ທ່ານເອີ້ນກ່ອນທຸກຄັ້ງທີ່ເຂົ້າ.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("ບັນຊີນີ້ບໍ່ອະນຸຍາດໃຫ້ເທຣດ (ອ່ານຢ່າງດຽວ / ຖືກປິດ).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Free margin ຕ່ຳເກີນໄປ: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level ເປັນ 0 ເມື່ອບໍ່ມີຫຍັງເປີດ — ບັງຄັບໃຊ້ກໍຕໍ່ເມື່ອມີ margin ທີ່ກຳລັງໃຊ້
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Margin level ຕ່ຳເກີນໄປ: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# ວິທີໃຊ້:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) ຕິດຕາມ equity / drawdown

ສຳຫຼວດ equity ຕາມຊ່ວງເວລາ ແລະແຈ້ງເຕືອນເມື່ອ drawdown ຈາກຈຸດສູງສຸດຂອງ session ຂ້າມຂີດຈຳກັດ.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"equity={eq:,.2f} ຈຸດສູງສຸດ={peak:,.2f} drawdown={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] drawdown {dd:.2f}% ≥ {max_dd_percent}% — ພິຈາລະນາຫຼຸດຄວາມສ່ຽງ")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ ຂໍ້ຄວນລະວັງ

* **ເປັນພາບຖ່າຍ ບໍ່ແມ່ນ stream.** Equity/margin ເປັນການອ່ານໃນຊ່ວງເວລາໃດໜຶ່ງ — ຖາມໃໝ່ກ່ອນກວດຄວາມສ່ຽງ ຫຼືສົ່ງ order, ຢ່າເກັບ cache ໄວ້ຂ້າມເວລາ.
* **`margin_level` == 0 ເມື່ອບໍ່ມີຫຍັງເປີດ.** ກວດ `account_margin > 0` ກ່ອນປຽບລະດັບກັບເກນ stop-out/ເຂົ້າ.
* **ສະກຸນເງິນບໍ່ກົງກັນ.** ທຸກຟິວເງິນຢູ່ໃນ `account_currency`; ການແປງ P/L ຂອງສິນຄ້າເປັນສະກຸນເງິນບັນຊີແມ່ນໜ້າທີ່ຂອງທ່ານ.
* **ບັນຊີອ່ານຢ່າງດຽວ / ຖືກປິດ.** `is_investor` ຫຼື `account_trade_allowed == False` ໝາຍຄວາມວ່າ order ຈະຖືກປະຕິເສດ ເຖິງແມ່ນການເອີ້ນນີ້ສຳເລັດ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເສັ້ນທາງປົກກະຕິ (ສາທິດ).** ຟິວມີຄ່າ; `account_currency` ບໍ່ວ່າງ; ເມື່ອບັນຊີບໍ່ມີ order ເປີດ `equity == balance` ແລະ `account_margin == 0`.
* **ມີ order ເປີດຢູ່.** `equity != balance`, `account_margin > 0`, ແລະ `account_margin_level` ເປັນເປີເຊັນທີ່ສົມເຫດສົມຜົນ.
* **ປະຕູຄວາມສ່ຽງ.** ທົດສອບໜ່ວຍ `can_open()` ກັບສະຫຼຸບຈຳລອງ (free margin ຕ່ຳ, session investor, ປິດການເທຣດ) ແລະຢືນຢັນວ່າມັນປະຕິເສດ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສະຖິຕິການເທຣດ](trade_stats.md)
* [ຄ່າສູງສຸດ/ຕ່ຳສຸດຂອງ P/L ທີ່ຍັງບໍ່ທັນຮັບຮູ້](trade_unrealized_pl.md)
* [ເສັ້ນ equity](equity_history.md)
* [ສະຖິຕິ + equity + ການເທຣດ](trade_stats_equity_history.md)

* **ກັບໄປທີ່:** [ຂໍ້ມູນບັນຊີ — ພາບລວມ](Account_Information.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
