# ຄຳສັບສະເພາະ PyMT4

> ຄຳສັບ ແລະແນວຄິດສະເພາະຂອງໂຄງການ. ຄຳສັບສະເພາະນີ້ຄອບຄຸມສະຖາປັດຕະຍະກຳ, ອົງປະກອບ ແລະຄຳສັບອັດຕະໂນມັດການເທຣດຂອງ PyMT4 ທີ່ໃຊ້ທົ່ວ codebase.

---

## 🏗️ ຄຳສັບສະຖາປັດຕະຍະກຳ

### ສະຖາປັດຕະຍະກຳສາມຊັ້ນ

ຮູບແບບອອກແບບຫຼັກຂອງ PyMT4 ທີ່ມີສາມລະດັບຂອງການຫຍໍ້ຄວາມ:

- **ຊັ້ນ 1 (MT4Account):** ການສື່ສານ gRPC ລະດັບຕ່ຳກັບ terminal MT4
- **ຊັ້ນ 2 (MT4Service):** facade ທີ່ມີປະເພດຂໍ້ມູນຢູ່ເທິງ MT4Account ພ້ອມຕົວຊ່ວຍການເທຣດທີ່ສະດວກ
- **ຊັ້ນ 3 (MT4Sugar):** API ລະດັບສູງແບບແຖວດຽວ ພ້ອມຮູບແບບທີ່ພ້ອມໃຊ້

---

### MT4Account

**🔹 ຊັ້ນ 1 - API ລະດັບຕ່ຳ**

ຊັ້ນພື້ນຖານທີ່ໃຫ້ການເຂົ້າເຖິງ terminal MT4 ໂດຍກົງຜ່ານໂປຣໂຕຄອນ gRPC.

**ລັກສະນະຫຼັກ:**

- ການເອີ້ນ gRPC ແບບດິບໄປຫາ terminal MT4
- ຄວາມທົນທານຂອງການເຊື່ອມຕໍ່ໃນຕົວ ພ້ອມການເຊື່ອມຕໍ່ໃໝ່ອັດຕະໂນມັດ (`execute_with_reconnect`)
- ເຮັດວຽກກັບວັດຖຸ protobuf Request/Response
- ຄວບຄຸມໄດ້ເຕັມທີ່, ຄວາມຊັບຊ້ອນສູງສຸດ
- **18 method API ຫຼັກ** (ບັນຊີ, order, ປະຫວັດ, ສັນຍາລັກ/ລາຄາ, ການເທຣດ, ການສົ່ງແບບສະຕຣີມ) ບວກກັບຕົວຊ່ວຍການເຊື່ອມຕໍ່ ແລະສະຕຣີມ
- ສົ່ງຄືນວັດຖຸ protobuf Data
- ຈັດການ session ຜ່ານ GUID ຂອງ terminal session (`terminalInstanceGuid`)

**ເມື່ອໃດຄວນໃຊ້:** ຜູ້ໃຊ້ລະດັບສູງທີ່ຕ້ອງການຄວບຄຸມລະອຽດ, ການເຊື່ອມຕໍ່ແບບກຳນົດເອງ, ການສ້າງ wrapper ແບບກຳນົດເອງ.

**ທີ່ຢູ່:** `package/MetaRpcMT4/mt4_account.py` (~1200 ແຖວ)

**ເອກະສານ:** [ເອກະສານອ້າງອີງ API MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 ຊັ້ນ 2 - Facade ທີ່ມີປະເພດຂໍ້ມູນ**

ຊັ້ນກາງທີ່ໃຫ້ລາຍເຊັນ method ແບບງ່າຍ ໂດຍບໍ່ຕ້ອງໃຊ້ proto boilerplate.

**ລັກສະນະຫຼັກ:**

- ຫໍ່ **ການດຳເນີນງານ MT4Account ທັງ 18 ລາຍການ** ແບບໜຶ່ງຕໍ່ໜຶ່ງ (ຊື່ດຽວກັນ: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- ເພີ່ມ **ຕົວຊ່ວຍການເທຣດ** ທີ່ສະດວກ: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` ສຳລັບຄ່າ default ຂອງ order ທີ່ໃຊ້ຮ່ວມກັນ
- ເປີດຊັ້ນລະດັບສູງຜ່ານຄຸນສົມບັດ `service.sugar`
- ຈຸດປະສົງຫຼັກ: ຊັ້ນ middleware ທາງສະຖາປັດຕະຍະກຳທີ່ MT4Sugar ຖືກສ້າງຂຶ້ນຢູ່ເທິງ

**ເມື່ອໃດຄວນໃຊ້:** ການສ້າງ strategy ແບບກຳນົດເອງທີ່ຕ້ອງການຄວບຄຸມຫຼາຍກວ່າ Sugar ແຕ່ໃຊ້ boilerplate ໜ້ອຍກວ່າ MT4Account.

**ທີ່ຢູ່:** `app/MT4Service.py` (~985 ແຖວ)

**ເອກະສານ:** [ພາບລວມ MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 ຊັ້ນ 3 - API ອຳນວຍຄວາມສະດວກ**

API ລະດັບສູງສຳລັບການດຳເນີນງານເທຣດທົ່ວໄປ.

**ລັກສະນະຫຼັກ:**

- ຮອງຮັບ async context-manager (`async with MT4Sugar(service) as sugar`)
- ຕົວຊ່ວຍທີ່ໃຊ້ pips ເປັນຫຼັກ (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- ຈຸດເຂົ້າ order ແບບລວມ (`place_order`) ພ້ອມຄ່າ default ທີ່ສະຫຼາດ (`set_defaults` / `with_defaults`)
- ການດຳເນີນງານແບບແຖວດຽວ ແລະຕົວເຝົ້າດູພື້ນຫຼັງ
- ມີ type hint ທຸກບ່ອນ
- **~60 method ລະດັບສູງ**
- **ຈຸດເລີ່ມຕົ້ນທີ່ດີທີ່ສຸດ** ສຳລັບກໍລະນີການໃຊ້ສ່ວນໃຫຍ່

**ຄຸນສົມບັດຫຼັກ:**

- `buy_market(symbol, lots=...)` - ແຖວດຽວເພື່ອເປີດ market order
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - ຄຳນວນຂະໜາດ lot ອັດຕະໂນມັດຕາມຄວາມສ່ຽງ
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - ເປີດພ້ອມ SL/TP ເປັນ pips
- `set_trailing_stop(ticket, distance_pips=...)` - trailing ແບບຝັ່ງເຊີບເວີ
- `close_all(symbol=...)` - ປິດເປັນຊຸດ / ອອກສຸກເສີນ

**ເມື່ອໃດຄວນໃຊ້:** ການພັດທະນາໄວ, ການສ້າງຕົ້ນແບບ, strategy ງ່າຍ, ສະຄຣິບສັ້ນ.

**ທີ່ຢູ່:** `app/MT4Sugar.py` (~2230 ແຖວ)

**ເອກະສານ:** [ເອກະສານອ້າງອີງ MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 ແນວຄິດສະເພາະຂອງ Python

### ຮູບແບບ Async/Await
ແບບຈຳລອງການຂຽນໂປຣແກຣມແບບບໍ່ຊ້ຳກັນທີ່ມີໃນຕົວຂອງ Python.

**method ທັງໝົດໃນ PyMT4 ເປັນ async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ສ້າງ ແລະເຊື່ອມຕໍ່
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # ຕ້ອງໃຊ້ 'await' ສຳລັບການດຳເນີນງານ async ທັງໝົດ
    summary = await account.account_summary()
    print(f"ຍອດເງິນ: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# ຮັນ async function
asyncio.run(main())
```

**ເປັນຫຍັງຕ້ອງໃຊ້ async?**

- I/O ແບບບໍ່ບລັອກສຳລັບການເອີ້ນ gRPC
- ປະສິດທິພາບດີກວ່າສຳລັບການດຳເນີນງານຫຼາຍລາຍການ
- ຈັດການຂໍ້ມູນແບບສະຕຣີມໄດ້ຢ່າງມີປະສິດທິພາບ
- ຮູບແບບມາດຕະຖານຂອງ Python ສຳລັບການດຳເນີນງານເຄືອຂ່າຍ

**ເອກະສານ:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
ພາຊະນະຂໍ້ມູນແບບມີໂຄງສ້າງຂອງ Python.

**ຊັ້ນ Strategy ໃຊ້ preset ແບບ `@dataclass`** ສຳລັບການຕັ້ງຄ່າທີ່ສະອາດ ແລະມີປະເພດ:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> ຂໍ້ມູນບັນຊີ (`account_summary`) ສົ່ງກັບມາເປັນ **ວັດຖຸ protobuf**, ບໍ່ແມ່ນ dataclass.
> ເຂົ້າເຖິງຟິວທີ່ມີປະເພດໄດ້ໂດຍກົງ:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**ຂໍ້ດີຂອງ dataclass:**

- Type hint ສຳລັບການເຕີມອັດຕະໂນມັດຂອງ IDE
- ເຂົ້າເຖິງຄຸນສົມບັດໄດ້ຢ່າງສະອາດ (ບໍ່ຕ້ອງໃຊ້ dict key)
- `__repr__` ແລະ `__eq__` ອັດຕະໂນມັດ

---

### Async Generator
ວິທີຂອງ Python ໃນການສົ່ງຂໍ້ມູນແບບສະຕຣີມຢ່າງບໍ່ຊ້ຳກັນ.

**method ສະຕຣີມລະດັບຕ່ຳສົ່ງຄືນ async generator:**
```python
# ການສະຕຣີມສົ່ງຄືນ async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # ສາມາດອອກໄດ້ທຸກເວລາ
    if some_condition:
        break

# ທຳຄວາມສະອາດອັດຕະໂນມັດເມື່ອ loop ອອກ
```

**ກົດສຳຄັນ:**

- ໃຊ້ `async for` ເພື່ອຮັບຂໍ້ມູນ
- Generator ຢຸດອັດຕະໂນມັດເມື່ອທ່ານ break
- ບໍ່ຕ້ອງທຳຄວາມສະອາດດ້ວຍມື

**ຕົວຢ່າງພ້ອມ timeout:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("ໝົດເວລາການປະມວນຜົນ")
```

---

### ການອ່ານສະຖານະບັນຊີ
MT4Sugar **ບໍ່** ເປີດຍອດເງິນ/equity ເປັນຄຸນສົມບັດ. ສະຖານະບັນຊີມາຈາກ
`account_summary()` (ຜ່ານ Service ຫຼື Account), ເຊິ່ງສົ່ງຄືນວັດຖຸ protobuf:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

ສຳລັບລາຄາສົດ, ໃຊ້ຕົວຊ່ວຍລາຄາຂອງ Sugar:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread ເປັນ pips
```

---

### Context Manager
ຮູບແບບຂອງ Python ສຳລັບການທຳຄວາມສະອາດຊັບພະຍາກອນອັດຕະໂນມັດ.

**MT4Sugar ຮອງຮັບ `async with`:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# ໃຊ້ sugar ກັບ context manager
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# ຍັງແນະນຳໃຫ້ທຳຄວາມສະອາດ channel ດ້ວຍມື
await account.channel.close()
```

**ເປັນຫຍັງຕ້ອງໃຊ້ context manager?**

- ໂຄງສ້າງ code ສະອາດກວ່າ
- ຮູບແບບມາດຕະຖານຂອງ Python
- ການໃຊ້ຊັບພະຍາກອນໃນຂອບເຂດ

**ສຳຄັນ: ການທຳຄວາມສະອາດ channel ດ້ວຍມື**

`account.channel` ແມ່ນການເຊື່ອມຕໍ່ gRPC ໄປຫາ terminal MT4. ເອີ້ນ `await account.channel.close()` ເພື່ອ:

- ປິດການເຊື່ອມຕໍ່ gRPC ທີ່ຄ້າງຢູ່
- ປ່ອຍຊັບພະຍາກອນເຄືອຂ່າຍ
- ປ້ອງກັນການຮົ່ວຂອງການເຊື່ອມຕໍ່

**ຮູບແບບທີ່ແນະນຳ ພ້ອມການທຳຄວາມສະອາດທີ່ຖືກຕ້ອງ:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # ເຮັດວຽກຢູ່ນີ້
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # ທຳຄວາມສະອາດສະເໝີ
```

---

## 📦 ແນວຄິດທາງເທັກນິກ

### ການປັບຄ່າໃຫ້ເປັນມາດຕະຖານ
ການປັບພາຣາມິເຕີການເທຣດໃຫ້ຕົງກັບຂໍ້ກຳນົດຂອງນາຍໜ້າ.

**ສິ່ງທີ່ຖືກປັບ:**

- **ປະລິມານ (lots):** ປັດເປັນຂັ້ນປະລິມານຂອງນາຍໜ້າ (ເຊັ່ນ 0.01)
- **ລາຄາ:** ປັດຕາມຈຳນວນຫຼັກທົດສະນິຍົມ/ຂະໜາດ tick ຂອງສັນຍາລັກ (ເຊັ່ນ 5 ຫຼັກທົດສະນິຍົມສຳລັບ EURUSD)

**ໃນ PyMT4:** MT4Sugar ເປີດຕົວຊ່ວຍທີ່ຊັດເຈນ ເພື່ອບໍ່ໃຫ້ທ່ານຕ້ອງເດົາ:

```python
# ປັດຂະໜາດ lot ໃຫ້ຕົງກັບຂັ້ນປະລິມານຂອງນາຍໜ້າ
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# ປັດລາຄາໃຫ້ຕົງກັບຈຳນວນຫຼັກທົດສະນິຍົມຂອງສັນຍາລັກ
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# ຂະໜາດ point / pip ຂອງສັນຍາລັກ
point = await sugar.point("EURUSD")       # ເຊັ່ນ 0.00001 (ນາຍໜ້າ 5 ຫຼັກ)
pip   = await sugar.pip_size("EURUSD")    # ເຊັ່ນ 0.0001
```

> `buy_market` / `buy_limit` / … ປັບ lots ແລະລາຄາພາຍໃນ, ດັ່ງນັ້ນການປັບດ້ວຍມື
> ຈຳເປັນສະເພາະການຄຳນວນຂອງທ່ານເອງ.

---

### ການຄຳນວນ Lot ຕາມຄວາມສ່ຽງ
ຄຳນວນຂະໜາດຕຳແໜ່ງຕາມຄວາມສ່ຽງຂອງບັນຊີ ແທນທີ່ຈະໃຊ້ຂະໜາດ lot ຄົງທີ່.

**Method (MT4Sugar):**

```python
# ຂະໜາດ lot ສຳລັບ % ຄວາມສ່ຽງ ແລະໄລຍະ SL ເປັນ pips
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# ເປີດໂດຍໃຊ້ lot ທີ່ຄຳນວນຕາມຄວາມສ່ຽງ
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# ຄວາມສ່ຽງເປັນເງິນສຳລັບ lot + ໄລຍະ SL ທີ່ກຳນົດ
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**ກໍລະນີການໃຊ້:** ການຈັດການຄວາມສ່ຽງທີ່ສອດຄ່ອງທົ່ວທຸກການເທຣດ.

---

### Point ກັບ Pip
**Point:** ການເຄື່ອນໄຫວລາຄານ້ອຍທີ່ສຸດຂອງສັນຍາລັກ (1 tick).

**Pip:** ໜ່ວຍ forex ແບບດັ້ງເດີມ (0.0001 ສຳລັບຄູ່ສະກຸນເງິນສ່ວນໃຫຍ່).

**ຄວາມສຳພັນ:**

- **ນາຍໜ້າ 5 ຫຼັກ:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **ນາຍໜ້າ 3 ຫຼັກ:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**ໃນ PyMT4:** MT4Sugar **ໃຊ້ pips ເປັນຫຼັກ** — ແປງດ້ວຍຕົວຊ່ວຍ ແທນການຄຳນວນດ້ວຍມື:

```python
# ຂະໜາດ pip / ຂະໜາດ point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# ແປງ pips <-> ຜົນຕ່າງລາຄາແບບສົມບູນ
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### ການເຂົ້າ Order ແບບອີງ Pip
ເປີດ order ດ້ວຍ SL/TP ທີ່ສະແດງເປັນ pips (ຄຸ້ນເຄີຍສຳລັບນັກເທຣດ forex).

**Method (MT4Sugar):**

```python
# Market order ພ້ອມ SL/TP ເປັນ pips
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Pending order: ລາຄາສົມບູນ + SL/TP ເປັນ pips
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> ທ່ານຍັງສາມາດສົ່ງ `sl_price=` / `tp_price=` ແບບລາຄາສົມບູນ ແທນຮູບແບບ pip ໄດ້.

---

### Trailing Stop
Stop Loss ແບບເຄື່ອນໄຫວທີ່ຕິດຕາມລາຄາໃນທິດທາງກຳໄລ.

**ໃນ PyMT4:** MT4Sugar ຮັນຕົວ trailing ພື້ນຫຼັງໃຫ້ທ່ານ:

```python
# ເລີ່ມ trailing: ຮັກສາ SL ~20 pips ຫຼັງລາຄາ, ອັບເດດເປັນຂັ້ນ 5 pips
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# ຢຸດ trailing ຂອງ ticket ນັ້ນ
await sugar.unset_trailing_stop(ticket)
```

**ກໍລະນີການໃຊ້:** ລັອກກຳໄລໃນຕະຫຼາດທີ່ມີແນວໂນ້ມ.

---

### ຈຸດຄຸ້ມທຶນ
ການຍ້າຍ Stop Loss ໄປຫາ (ຫຼືເກີນ) ລາຄາເຂົ້າ ເພື່ອກຳຈັດຄວາມສ່ຽງ.

**Method (MT4Sugar):**
```python
# ຄຳນວນລາຄາຄຸ້ມທຶນຈາກລາຄາເຂົ້າ (ຕົວຊ່ວຍແບບ sync — ບໍ່ຕ້ອງ await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# ຍ້າຍ SL ໄປຈຸດຄຸ້ມທຶນອັດຕະໂນມັດ ເມື່ອ order ກຳໄລພຽງພໍ
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# ຫຼືຍ້າຍ SL ໄປລາຄາສົມບູນດ້ວຍມື
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### ການປ້ອງກັນຄວາມສ່ຽງ (Hedging)
ການເປີດ order ຝັ່ງກົງກັນຂ້າມ ເພື່ອລັອກລະດັບກຳໄລ/ຂາດທຶນປັດຈຸບັນ.

**ການຈັດຕັ້ງປະຕິບັດ:**
```python
# Order ຫຼັກ
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... ລາຄາເຄື່ອນໄຫວສວນທາງກັບທ່ານ ...

# ປ້ອງກັນຄວາມສ່ຽງ
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**ຄຳເຕືອນ:** ບໍ່ແມ່ນນາຍໜ້າ/ກົດລະບຽບທັງໝົດອະນຸຍາດ hedging. ນາຍໜ້າໃນສະຫະລັດໂດຍທົ່ວໄປບໍ່ຮອງຮັບ.

---

### Pending Order
Order ທີ່ດຳເນີນການອັດຕະໂນມັດເມື່ອລາຄາຮອດລະດັບທີ່ກຳນົດ.

**ປະເພດ:**

- **BUY LIMIT:** ຊື້ໃນລາຄາຕ່ຳກວ່າປັດຈຸບັນ (ຄາດວ່າລາຄາຖອຍກ່ອນ ແລ້ວຂຶ້ນ)
- **SELL LIMIT:** ຂາຍໃນລາຄາສູງກວ່າປັດຈຸບັນ (ຄາດວ່າລາຄາຂຶ້ນກ່ອນ ແລ້ວລົງ)
- **BUY STOP:** ຊື້ໃນລາຄາສູງກວ່າປັດຈຸບັນ (ທະລຸຂຶ້ນ)
- **SELL STOP:** ຂາຍໃນລາຄາຕ່ຳກວ່າປັດຈຸບັນ (ທະລຸລົງ)

**Method (MT4Sugar):**
```python
# Buy limit ໂດຍບໍ່ມີ SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit ພ້ອມ SL/TP ເປັນ pips
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop ພ້ອມ SL/TP ແບບລາຄາສົມບູນ
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# ຍົກເລີກ pending order (ກັ່ນຕອງຕາມສັນຍາລັກ/magic ໄດ້)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 ຄຳສັບ gRPC ແລະໂປຣໂຕຄອນ

### gRPC
ໂຄງຮ່າງ RPC (Remote Procedure Call) ປະສິດທິພາບສູງທີ່ໃຊ້ HTTP/2.

**ໃນ PyMT4:**

- ຊັ້ນ MT4Account ສົ່ງຄຳຮ້ອງ gRPC ໄປຫາ MetaRPC gateway
- ຮູບແບບ Request/Response ສຳລັບການດຳເນີນງານທັງໝົດ
- Async/await ສຳລັບການເອີ້ນແບບບໍ່ບລັອກ

**ການຕັ້ງຄ່າການເຊື່ອມຕໍ່:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**ເອກະສານ:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - ຮູບແບບການ serialize ຂໍ້ມູນທີ່ບໍ່ຂຶ້ນກັບພາສາຂອງ Google.

**ໃນ PyMT4:**

- method ທັງໝົດຂອງ MT4Account ໃຊ້ຂໍ້ຄວາມ protobuf Request/Response
- ຖືກສ້າງເຂົ້າໃນໂມດູນ `MetaRpcMT4.mt4_term_api_*_pb2`
- ການ serialize ແບບ binary ທີ່ມີປະສິດທິພາບ, ໂຄງສ້າງຂໍ້ຄວາມທີ່ປອດໄພດ້ານປະເພດ

**ຕົວຢ່າງ:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ຄ່າ ENUM ຢູ່ໃນໂມດູນ pb2 ທີ່ຖືກສ້າງ
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account ສົ່ງຄືນວັດຖຸ protobuf Data. MT4Service ແລະ MT4Sugar ແຍກສ່ວນທີ່ທ່ານຕ້ອງການ
> ອອກເປັນປະເພດ Python ທຳມະດາ (float, int, dict, ticket ແບບ int).

---

### ລະຫັດສົ່ງຄືນ ແລະຂໍ້ຜິດພາດ
ວິທີທີ່ຄວາມລົ້ມເຫຼວຂອງການເທຣດປາກົດໃນ PyMT4.

- **MT4Account** ຍົກ `ApiExceptionMT4` ເມື່ອເຊີບເວີສົ່ງຂໍ້ຜິດພາດ, ແລະ
  `ConnectExceptionMT4` ຖ້າທ່ານເອີ້ນ method ກ່ອນເຊື່ອມຕໍ່.
- **MT4Sugar** ຍົກ subclass ຂອງ `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) ພ້ອມລາຍລະອຽດແບບມີໂຄງສ້າງ.
- ຕົວຊ່ວຍ order ສົ່ງຄືນ **ເລກ ticket** (`int`) ເມື່ອສຳເລັດ.

**ຕົວຢ່າງ:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ການເທຣດສຳເລັດ! Ticket: {ticket}")
except OrderRejected as e:
    print(f"Order ຖືກປະຕິເສດ: {e}")
except ApiExceptionMT4 as e:
    print(f"ຂໍ້ຜິດພາດຂອງເຊີບເວີ: {e}")
```

**ເອກະສານ:** [ເອກະສານອ້າງອີງລະຫັດສົ່ງຄືນ](RETURN_CODES_REFERENCE.md)

---

### 📡 ຮູບແບບການສະຕຣີມ
ສະຕຣີມຂໍ້ມູນແບບເວລາຈິງ.

**ລະດັບຕ່ຳ (async generator ເທິງ MT4Account):**
```python
# ສະຕຣີມຂໍ້ມູນ tick
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # ທຳຄວາມສະອາດອັດຕະໂນມັດ

# ສະຕຣີມເຫດການການເທຣດ
async for ev in account.on_trade():
    print(f"ປະເພດ: {ev.type}")

# ສະຕຣີມການອັບເດດ P&L ຂອງ order ທີ່ເປີດຢູ່
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**ລະດັບສູງ (callback watcher ເທິງ MT4Sugar):**
```python
# ລົງທະບຽນ callback; ສົ່ງຄືນ watch id
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... ຕໍ່ມາ ...
await sugar.unwatch(watch_id)
```

**ພ້ອມ timeout (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # ສູງສຸດ 60 ວິນາທີ
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**ເອກະສານ:** [ການຈັດການສະຕຣີມ gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ ຄຳສັບການເທຣດ

### ຄຳສັບການເທຣດພື້ນຖານ

ແນວຄິດການເທຣດຫຼັກທີ່ນັກເທຣດທຸກຄົນຕ້ອງເຂົ້າໃຈກ່ອນເຮັດວຽກກັບ MT4.

| ຄຳສັບ | ຄຳອະທິບາຍ | ຕົວຢ່າງ / ລາຍລະອຽດ |
|------|-------------|-------------------|
| **Bid** | ລາຄາທີ່ນາຍໜ້າ **ຊື້** ຈາກທ່ານ (ທ່ານ **ຂາຍ** ທີ່ Bid) | EURUSD Bid: 1.10000 |
| **Ask** | ລາຄາທີ່ນາຍໜ້າ **ຂາຍ** ໃຫ້ທ່ານ (ທ່ານ **ຊື້** ທີ່ Ask) | EURUSD Ask: 1.10002 |
| **Spread** | ຜົນຕ່າງລະຫວ່າງ Ask ແລະ Bid (ຄ່ານາຍໜ້າ) | Ask 1.10002 − Bid 1.10000 = spread 2 pips |
| **Long / Buy** | ການເປີດ order BUY (ກຳໄລເມື່ອລາຄາຂຶ້ນ) | ຊື້ EURUSD ທີ່ 1.10000, ປິດທີ່ 1.10050 = +50 pips |
| **Short / Sell** | ການເປີດ order SELL (ກຳໄລເມື່ອລາຄາລົງ) | ຂາຍ EURUSD ທີ່ 1.10000, ປິດທີ່ 1.09950 = +50 pips |
| **Order** | ການເທຣດໃນບັນຊີ — market ຫຼື pending (MT4 ມີລາຍການ order ດຽວ) | BUY 0.1 lot EURUSD ທີ່ 1.10000 |
| **Market Order** | Order ທີ່ດຳເນີນການທັນທີທີ່ລາຄາປັດຈຸບັນ | BUY EURUSD ທີ່ລາຄາ Ask ປັດຈຸບັນ |
| **Pending Order** | Order ທີ່ກະຕຸ້ນອັດຕະໂນມັດເມື່ອລາຄາຮອດລະດັບ | BUY LIMIT ທີ່ 1.09950 |
| **Lot / Volume** | ຂະໜາດຕຳແໜ່ງ (1 lot = 100,000 ໜ່ວຍຂອງສະກຸນເງິນຫຼັກ) | 0.01 lot = 1,000 ໜ່ວຍ (micro lot) |
| **Stop Loss (SL)** | ລະດັບລາຄາສຳລັບການອອກເພື່ອຈຳກັດຂາດທຶນອັດຕະໂນມັດ | SL ທີ່ 1.09950 ຈຳກັດຂາດທຶນໄວ້ທີ່ 50 pips |
| **Take Profit (TP)** | ລະດັບລາຄາສຳລັບການອອກເພື່ອຮັບກຳໄລອັດຕະໂນມັດ | TP ທີ່ 1.10050 ລັອກກຳໄລ 50 pips |
| **Pip** | ໜ່ວຍມາດຕະຖານຂອງການເຄື່ອນໄຫວລາຄາ (0.0001 ສຳລັບ forex ສ່ວນໃຫຍ່) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | ການເຄື່ອນໄຫວລາຄານ້ອຍທີ່ສຸດ (1 tick) | ສຳລັບນາຍໜ້າ 5 ຫຼັກ: 1 pip = 10 points |
| **Leverage** | ທຶນທີ່ຢືມຈາກນາຍໜ້າ (ເຊັ່ນ 1:100) | ດ້ວຍ 1:100, ຄວບຄຸມ $100,000 ດ້ວຍ margin $1,000 |
| **Margin** | ເງິນທີ່ຖືກລັອກເປັນຫຼັກປະກັນສຳລັບ order ທີ່ເປີດຢູ່ | 1 lot EURUSD ທີ່ 1:100 ≈ margin $1,000 |
| **Free Margin** | ເງິນທີ່ມີສຳລັບເປີດ order ໃໝ່ | Equity − Margin |
| **Balance** | ເງິນໃນບັນຊີໂດຍບໍ່ຄິດ order ທີ່ເປີດຢູ່ | ເງິນຝາກເລີ່ມຕົ້ນ + P/L ຂອງການເທຣດທີ່ປິດແລ້ວ |
| **Equity** | ມູນຄ່າບັນຊີປັດຈຸບັນ (Balance ± P/L ແບບລອຍ) | Balance $10,000 + ລອຍ $500 = Equity $10,500 |
| **Floating P/L** | ກຳໄລ/ຂາດທຶນທີ່ຍັງບໍ່ໄດ້ຮັບຮູ້ຂອງ order ທີ່ເປີດຢູ່ | Order ປັດຈຸບັນ +$50 (ຍັງບໍ່ປິດ) |
| **Margin Level** | ອັດຕາສ່ວນຂອງ Equity ຕໍ່ Margin (%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | ຄຳເຕືອນເມື່ອ Margin Level ຕົກຕ່ຳກວ່າເກນ | ນາຍໜ້າເຕືອນທີ່ Margin Level 100% |
| **Stop Out** | ການປິດບັງຄັບເມື່ອ Margin Level ຕ່ຳຫຼາຍ | ນາຍໜ້າປິດ order ທີ່ Margin Level ~50% |
| **Drawdown** | ການຫຼຸດລົງຈາກຍອດເງິນ/equity ສູງສຸດ | ສູງສຸດ $11,000 → $10,000 = drawdown $1,000 |
| **Slippage** | ຜົນຕ່າງລະຫວ່າງລາຄາທີ່ຄາດໄວ້ ແລະລາຄາທີ່ດຳເນີນການ | ຂໍ 1.10000, ໄດ້ 1.10003 = slippage 3 pts |

**ສຳຄັນສຳລັບການໃຊ້ API:**

```python
# ລາຄາ
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# ສະຖານະບັນຊີ
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# Order ທີ່ເປີດ
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# ປິດ order
await sugar.close(buy_ticket)

# ແກ້ໄຂ SL/TP (ລາຄາສົມບູນ)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### ຈຳນວນຄວາມສ່ຽງ
ຈຳນວນເງິນໃນບັນຊີທີ່ທ່ານຍອມສ່ຽງຖ້າ Stop Loss ຖືກກະຕຸ້ນ.

**ໃຊ້ໃນ:**

```python
# ຂະໜາດ lot ສຳລັບຄວາມສ່ຽງ 2% ພ້ອມ SL 50 pips
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# ເປີດດ້ວຍ lot ທີ່ຄຳນວນຕາມຄວາມສ່ຽງ
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### ການເທຣດແບບຕາຂ່າຍ
Strategy ທີ່ວາງ pending order ຫຼາຍລາຍການໃນໄລຍະເທົ່າກັນຮອບລາຄາປັດຈຸບັນ.

**ວິທີເຮັດວຽກ:**

1. ວາງ order Buy Limit ຕ່ຳກວ່າລາຄາປັດຈຸບັນ (ເຊັ່ນ ທຸກ 20 pips)
2. ວາງ order Sell Limit ສູງກວ່າລາຄາປັດຈຸບັນ (ເຊັ່ນ ທຸກ 20 pips)
3. ເມື່ອລາຄາແກວ່ງ, order ຖືກກະຕຸ້ນ ແລະປິດທີ່ TP
4. ເຮັດວຽກດີທີ່ສຸດໃນຕະຫຼາດທີ່ລາຄາແກວ່ງໃນຊ່ວງ

**ການຈັດຕັ້ງປະຕິບັດ:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit ຕ່ຳກວ່າ Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit ສູງກວ່າ Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> ໂຄງການມີ orchestrator `grid_dca` ພ້ອມໃຊ້ — ເບິ່ງເອກະສານ Strategies.

**ຄຳເຕືອນ:** ຄວາມຜັນຜວນສູງອາດກະຕຸ້ນ order ຫຼາຍລາຍການ, ເຮັດໃຫ້ການສຳຜັດຄວາມສ່ຽງເພີ່ມຂຶ້ນ.

---

### Scalping
Strategy ໄວທີ່ມີກຳໄລນ້ອຍ (5–25 pips) ແລະ stop ແຄບ (10–20 pips).

**ການຈັດຕັ້ງປະຕິບັດ:**
```python
# Scalp ດ້ວຍ SL 10 pips, TP 15 pips
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### ການເທຣດຂ່າວ (OCO Straddle)
ການວາງ stop order ທັງສອງດ້ານຂອງລາຄາກ່ອນເຫດການຂ່າວສຳຄັນ.

**ການຈັດຕັ້ງປະຕິບັດ:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... ຫຼັງຈາກດ້ານໜຶ່ງຖືກກະຕຸ້ນ, ລຶບ pending order ທີ່ເຫຼືອ ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> ໂຄງການມີ orchestrator `oco_straddle` ພ້ອມໃຊ້ — ເບິ່ງເອກະສານ Strategies.

**ຄຳເຕືອນ:** Slippage ໃນຊ່ວງຂ່າວອາດກະຕຸ້ນ order ທັງສອງດ້ານ.

---

### ຂີດຈຳກັດປະລິມານ
ຂໍ້ຈຳກັດຂອງນາຍໜ້າຕໍ່ຂະໜາດ order (ຕ່ຳສຸດ / ສູງສຸດ / ຂັ້ນ).

**ໃນ PyMT4:** `normalize_lot` ປັບຄ່າໃດກໍໄດ້ໃຫ້ຢູ່ໃນຊ່ວງ ແລະຂັ້ນທີ່ນາຍໜ້າອະນຸຍາດ:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (ຂັ້ນ 0.01)
```

ຄ່າຕ່ຳສຸດ/ສູງສຸດ/ຂັ້ນແບບດິບມາຈາກ `symbol_params_many` ໃນລະດັບ MT4Account ຖ້າທ່ານ
ຕ້ອງການໃຊ້ຢ່າງຊັດເຈນ.

---

## 🔑 ຄຳສັບການຕັ້ງຄ່າ

### ໄຟລ໌ການຕັ້ງຄ່າ
ຕົວຢ່າງອ່ານການຕັ້ງຄ່າການເຊື່ອມຕໍ່ຈາກ `examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` ໂຫຼດໄຟລ໌ນີ້ ແລະຍັງຮັບຮູ້ສອງຕົວແປສະພາບແວດລ້ອມ
ທີ່ຈະທົດແທນຄ່າໃນໄຟລ໌ເມື່ອຖືກຕັ້ງ:

```bash
MRPC_API_KEY=mrpc_live_...        # ທົດແທນ api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # ທົດແທນ grpc_server
```

**ໂຫຼດໃນ Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **ຫ້າມ commit ຂໍ້ມູນຢືນຢັນຕົວຕົນຈິງ.** `settings.json` ທີ່ commit ມາພ້ອມ
> ຄ່າຕົວແທນ; `.terminal_id` ຖືກ git-ignore.

---

## ຄຳສັບຂ້າມອົງປະກອບ

### ການດຳເນີນງານເປັນຊຸດ
ການດຳເນີນການໜຶ່ງຢ່າງກັບ order ຫຼາຍລາຍການພ້ອມກັນ.

**Method (MT4Sugar):**
```python
# ປິດ order ທີ່ເປີດຢູ່ທັງໝົດ (ກັ່ນຕອງໄດ້)
await sugar.close_all()                    # ທັງໝົດ
await sugar.close_all(symbol="EURUSD")     # ຕາມສັນຍາລັກ
await sugar.close_all(only_profit=True)    # ສະເພາະທີ່ກຳໄລ

# ຍົກເລີກ pending order
await sugar.cancel_pendings(symbol="EURUSD")
```

**ກໍລະນີການໃຊ້:** ການອອກສຸກເສີນ, ການທຳຄວາມສະອາດທ້າຍ session, ການຣີເຊັດ strategy.

---

### 📝 ການສອບຖາມປະຫວັດ
ການດຶງ order ໃນອະດີດເພື່ອວິເຄາະ.

**ລະດັບຕ່ຳ (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**ລະດັບສູງ (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**ກໍລະນີການໃຊ້:** ການວິເຄາະຜົນງານ, ບັນທຶກການເທຣດ, ການຢືນຢັນ strategy.

---

### ໂຄງການສຳລັບການຮຽນຮູ້

ຕົວຢ່າງ ແລະຕົວຊ່ວຍຂອງ PyMT4 ເປັນສື່ການຮຽນຮູ້ ແລະການສາທິດ API, ບໍ່ແມ່ນລະບົບເທຣດສຳລັບໃຊ້ຈິງ.

**ຜົນຕາມມາ:**

- ສຶກສາ code ແລະຮູບແບບ ✅
- ແກ້ໄຂຕາມຄວາມຕ້ອງການຂອງທ່ານ ✅
- ທົດສອບໃນບັນຊີສາທິດ ✅
- ໃຊ້ເປັນແມ່ແບບສຳລັບ strategy ຂອງທ່ານ ✅
- ຫ້າມໃຊ້ຕາມທີ່ມີກັບເງິນຈິງ ❌
- ຢ່າຄາດຫວັງການຈັດການຄວາມສ່ຽງລະດັບໃຊ້ຈິງ ❌

**ຈື່ໄວ້:** ເຫຼົ່ານີ້ເປັນຕົວຢ່າງສຳລັບການຮຽນຮູ້, ບໍ່ແມ່ນລະບົບໃຊ້ຈິງທີ່ຜ່ານການທົດສອບໃນສະໜາມ.

---

## ຮູບແບບສະເພາະຂອງ Python

### ການຈັດການ Exception
ກົນໄກຈັດການຂໍ້ຜິດພາດຂອງ Python ສຳລັບຂໍ້ຜິດພາດຂອງ API.

**Exception ຂອງການເຊື່ອມຕໍ່ / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"ການເຊື່ອມຕໍ່ລົ້ມເຫຼວ: {e}")
except ApiExceptionMT4 as e:
    print(f"ຂໍ້ຜິດພາດ API: {e}")
```

**ຂໍ້ຜິດພາດຂອງການດຳເນີນງານເທຣດ (ຊັ້ນ Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order ເປີດແລ້ວ: ticket {ticket}")
except OrderRejected as e:
    print(f"Order ຖືກປະຕິເສດ: {e}")
except MT4Error as e:
    print(f"ຂໍ້ຜິດພາດ SDK: {e}")
```

---

### Type Hint
ການກຳນົດປະເພດແບບສະຖິດແບບເລືອກໄດ້ຂອງ Python ສຳລັບການສະໜັບສະໜູນ IDE ທີ່ດີຂຶ້ນ.

**code ທັງໝົດຂອງ PyMT4 ໃຊ້ type hint:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """ເປີດ market order BUY. ສົ່ງຄືນເລກ ticket."""
    ...
```

**ຂໍ້ດີ:**

- ການເຕີມອັດຕະໂນມັດຂອງ IDE
- ການກວດປະເພດແບບສະຖິດ (mypy)
- ຈັບຂໍ້ຜິດພາດກ່ອນເວລາຮັນ

---

### 🧱 Enum
ຄ່າຄົງທີ່ທີ່ມີຊື່ສຳລັບຄ່າ protobuf.

**Enum ຂອງ PyMT4 ຢູ່ໃນໂມດູນ `mt4_term_api_*_pb2` ທີ່ຖືກສ້າງ:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# ການດຳເນີນງານ order (ໃຊ້ໂດຍ order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# ໂໝດການຈັດຮຽງປະຫວັດ
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> ໃນລະດັບ Sugar ທ່ານແທບບໍ່ຕ້ອງສຳຜັດ enum ໂດຍກົງ — ທ່ານສົ່ງ `"buy"` / `"sell"`,
> ໄລຍະ pip ແລະລາຄາ, ແລະ SDK ຈະແມັບໄປຫາຄ່າ enum ທີ່ຖືກຕ້ອງ.

**ເອກະສານ:** [ເອກະສານອ້າງອີງການໃຊ້ Enum](ENUMS_USAGE_REFERENCE.md)

---

## ເບິ່ງເພີ່ມ

- **[ເອກະສານອ້າງອີງ API MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - ເອກະສານອ້າງອີງ API ລະດັບຕ່ຳ
- **[ພາບລວມ MT4Service](../MT4Service/MT4Service.Overview.md)** - API facade ທີ່ມີປະເພດຂໍ້ມູນ
- **[ເອກະສານອ້າງອີງ MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - API Sugar ລະດັບສູງ
- **[ການຈັດການສະຕຣີມ gRPC](GRPC_STREAM_MANAGEMENT.md)** - ຄູ່ມືການສະໝັກຮັບສະຕຣີມ
- **[ເອກະສານອ້າງອີງລະຫັດສົ່ງຄືນ](RETURN_CODES_REFERENCE.md)** - ເອກະສານອ້າງອີງລະຫັດສົ່ງຄືນ
- **[ຄູ່ມື Sandbox ຂອງ code ຜູ້ໃຊ້](USERCODE_SANDBOX_GUIDE.md)** - ວິທີຂຽນ code ແບບກຳນົດເອງ
- **[ໂຄງການທຳອິດຂອງທ່ານ](Your_First_Project.md)** - ຄູ່ມືຕັ້ງຄ່າ ແລະເລີ່ມໄວ
- **[ເອກະສານອ້າງອີງການໃຊ້ Enum](ENUMS_USAGE_REFERENCE.md)** - enum ທັງໝົດທີ່ມີ
- **[ຄູ່ມື Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - ສຳຫຼວດປະເພດ protobuf

---

"ເທຣດຢ່າງປອດໄພ, ຂຽນ code ໃຫ້ສະອາດ, ແລະຂໍໃຫ້ async function ຂອງທ່ານ await ໄດ້ຢ່າງສະຫງ່າງາມສະເໝີ."
