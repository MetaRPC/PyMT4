# ຄູ່ມືແຊນບັອກໂຄ້ດຜູ້ໃຊ້

## ນີ້ແມ່ນຫຍັງ?

ນີ້ແມ່ນ **ແຊນບັອກຂອງທ່ານ** ສຳລັບຂຽນໂຄ້ດເທຣດ MT4 ແບບກຳນົດເອງໃນ Python. ການຕັ້ງຄ່າການເຊື່ອມຕໍ່ເຮັດແລ້ວ - ທ່ານພຽງແຕ່ເພີ່ມຕັກກະການເທຣດຂອງທ່ານ!

## 🏁 ເລີ່ມໄວ

1. **ເຊື່ອມເຂົ້າ main.py ແລ້ວ**
   - ເປີດ `examples/main.py`
   - ລາຍການ **17** ("ແຊນບັອກຂອງທ່ານ") ພ້ອມໃຊ້ແລ້ວ

2. **ເປີດ `examples/5_usercode/17_usercode.py`**
   - ຂຽນໂຄ້ດຂອງທ່ານ ຫຼື ຍົກເລີກຄຳເຫັນຕົວຢ່າງພາຍໃນ `run_user_code(account, service, sugar)`

3. **ຮັນ:**
   ```bash
   cd examples
   python main.py usercode
   ```

ແລ້ວເລີຍ! ໂຄ້ດຂອງທ່ານຈະຮັນດ້ວຍການເຊື່ອມຕໍ່ MT4 ສົດທີ່ສ້າງໄວ້ແລ້ວ.

## ວິທີໃຊ້

ແຊນບັອກມອບວັດຖຸພ້ອມໃຊ້ສາມຕົວໃຫ້ທ່ານພາຍໃນ `run_user_code(account, service, sugar)`:

- `account` - ໄຄລເອນ gRPC ລະດັບຕ່ຳ (`MT4Account`)
- `service` - facade ທີ່ມີປະເພດ (`MT4Service`)
- `sugar` - ຕົວຊ່ວຍລະດັບສູງ (`MT4Sugar`)

### ທາງເລືອກ 1: ຍົກເລີກຄຳເຫັນຕົວຢ່າງ

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

ພຽງແຕ່ລຶບ `#` ເພື່ອເປີດໃຊ້.

### ທາງເລືອກ 2: ຂຽນໂຄ້ດຂອງທ່ານເອງ

```python
# =================================================================
# ຂຽນໂຄ້ດຂອງທ່ານທີ່ນີ້
# =================================================================

# ຍຸດທະສາດການເທຣດຂອງທ່ານຢູ່ທີ່ນີ້...

# =================================================================
```

## ຄຳສັ່ງທີ່ມີ

```bash
# ຈາກໂຟນເດີ examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## ສິ່ງທີ່ຕັ້ງຄ່າແລ້ວ

+ **ການເຊື່ອມຕໍ່** - ເຊື່ອມຕໍ່ terminal MT4 ຜ່ານ gRPC
+ **ການຕັ້ງຄ່າ** - ໂຫຼດຈາກ `examples/0_common/settings.json`
+ **account** - ໄຄລເອນ gRPC ລະດັບຕ່ຳ (`MT4Account`)
+ **service** - facade ທີ່ມີປະເພດ (`MT4Service`)
+ **sugar** - Sugar API ລະດັບສູງ (`MT4Sugar`)
+ **async/await** - ທຸກ method ເປັນແບບ asynchronous

## 🧩 ຂ້ອຍສາມາດປະສົມລະດັບ API ໄດ້ບໍ?

**ໄດ້!** ວັດຖຸທັງສາມຕົວເວົ້າກັບການເຊື່ອມຕໍ່ດຽວກັນ:

```python
# ລະດັບຕ່ຳ (gRPC protobuf ໂດຍກົງ)
summary = await account.account_summary()
balance_pb = summary.account_balance

# ລະດັບກາງ (MT4Service) - ວັດຖຸ protobuf ດຽວກັນ ຜ່ານ facade
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# ລະດັບສູງ (MT4Sugar) - ຕົວຊ່ວຍອຳນວຍຄວາມສະດວກ
q = await sugar.last_quote("EURUSD")
```

- `account` - ສຳລັບຄວບຄຸມເຕັມທີ່ (gRPC protobuf)
- `service` - facade ທີ່ມີປະເພດຢູ່ເທິງ MT4Account
- `sugar` - ສຳລັບຄຳສັ່ງແຖວດຽວທີ່ງ່າຍທີ່ສຸດ

## ອ້າງອີງດ່ວນ

### ດຶງຂໍ້ມູນບັນຊີ

```python
# ສະຖານະບັນຊີມາຈາກ account_summary() (ວັດຖຸ protobuf)
summary = await service.account_summary()
print(f"ຍອດເງິນ: {summary.account_balance:.2f} {summary.account_currency}")
print(f"ມູນຄ່າສຸດທິ:  {summary.account_equity:.2f}")
print(f"margin ທີ່ໃຊ້ໄດ້: {summary.account_margin_free:.2f}")
```

### ດຶງລາຄາປັດຈຸບັນ

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### ເປີດ market order

```python
# Sugar API (lots ເປັນ keyword-only)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ເປີດ order ແລ້ວ: #{ticket}")
except Exception as e:
    print(f"order ລົ້ມເຫຼວ: {e}")

# ພ້ອມ SL/TP ເປັນ pips
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# ຂະໜາດ lot ຕາມຄວາມສ່ຽງ (2% ພ້ອມ SL 50 pips)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### ວາງ pending order

```python
# Buy Limit ດ້ວຍລາຄາສົມບູນ ແລະ SL/TP ເປັນ pips
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop ດ້ວຍລາຄາສົມບູນ
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit ດ້ວຍລາຄາ SL/TP ສົມບູນ
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### ລາຍການ order ທີ່ເປີດຢູ່

```python
# Sugar API - ສົ່ງຄືນລາຍການຂອງ dict
orders = await sugar.find_orders(symbol="EURUSD")
print(f"order ທີ່ເປີດຢູ່: {len(orders)}")
for o in orders:
    print(o)

# Service API - protobuf ລະດັບຕ່ຳ
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, ກຳໄລ: {o.profit:.2f}")
```

### ປິດ order

```python
# ປິດ order ສະເພາະ (market) ຫຼື ລຶບ pending
await sugar.close(ticket)

# ປິດ order ທັງໝົດຂອງ symbol ໜຶ່ງ
await sugar.close_all(symbol="EURUSD")

# ປິດ order ທັງໝົດ (ທຸກ symbol)
await sugar.close_all()

# ຍົກເລີກ pending order ເທົ່ານັ້ນ
await sugar.cancel_pendings(symbol="EURUSD")
```

### ແກ້ໄຂ order

```python
# ແກ້ໄຂ SL/TP ດ້ວຍລາຄາສົມບູນ
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# ແກ້ໄຂ SL/TP ດ້ວຍ pips ທຽບກັບລາຄາເຂົ້າ
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### ຄຳນວນຂະໜາດ lot

```python
# ຂະໜາດ lot ຕາມຄວາມສ່ຽງ
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"lots ສຳລັບຄວາມສ່ຽງ 2% ພ້ອມ SL 20 pips: {lots:.2f}")

# ຈາກນັ້ນໃຊ້ມັນ
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ ການຈັດການຂໍ້ຜິດພາດ

PyMT4 ສະແດງຄວາມລົ້ມເຫຼວເປັນ **Python exception** (ບໍ່ມີ `returned_code` ແບບ MT5 ໃຫ້ສຳຫຼວດ). ຕົວຊ່ວຍ order ສົ່ງຄືນ **ເລກ ticket** ເມື່ອສຳເລັດ.

- `MT4Account` ຍົກ `ApiExceptionMT4` ເມື່ອເຊີບເວີຜິດພາດ, `ConnectExceptionMT4`
  ຖ້າທ່ານເອີ້ນ method ກ່ອນເຊື່ອມຕໍ່.
- `MT4Sugar` ຍົກ subclass ຂອງ `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### ແບບທີ່ແນະນຳ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] ເປີດ order ແລ້ວ: #{ticket}")
except OrderRejected as e:
    print(f"[X] order ຖືກປະຕິເສດ: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] ຂໍ້ຜິດພາດ: {e}")
```

## 📝 ເອກະສານ

- [ເອກະສານອ້າງອີງ MT4Account API](../MT4Account/MT4Account.Master.Overview.md) - API ລະດັບຕ່ຳ (18 method ຫຼັກ)
- [ພາບລວມ MT4Service](../MT4Service/MT4Service.Overview.md) - facade ທີ່ມີປະເພດ + ຕົວຊ່ວຍການເທຣດ
- [ເອກະສານອ້າງອີງ MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - Sugar API ລະດັບສູງ (~60 method)
- [ເອກະສານອ້າງອີງການໃຊ້ ENUM](ENUMS_USAGE_REFERENCE.md) - ENUM ທັງໝົດໃນບ່ອນດຽວ
- [ເອກະສານອ້າງອີງ return code](RETURN_CODES_REFERENCE.md) - ລະຫັດຂໍ້ຜິດພາດ / return code

## 🔑 ການຕັ້ງຄ່າ

### settings.json

ແກ້ໄຂ `examples/0_common/settings.json`:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### ການທັບດ້ວຍຕົວແປສະພາບແວດລ້ອມ

`examples/0_common/demo_helpers.py` ໃຫ້ຕົວແປສະພາບແວດລ້ອມສອງຕົວທັບໄຟລ໌ເມື່ອຖືກຕັ້ງ (ສະດວກສຳລັບ CI ຫຼື ການປ່ຽນເຊີບເວີໂດຍບໍ່ແກ້ JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## ຄຳແນະນຳ

1. **ເລີ່ມຈາກສິ່ງງ່າຍ** - ຍົກເລີກຄຳເຫັນທີລະຕົວຢ່າງ
2. **ໃຊ້ Sugar API** - `buy_market(..., sl_pips=, tp_pips=)` ແລະ `calc_lot_by_risk()` ງ່າຍກວ່າການເອີ້ນລະດັບຕ່ຳ
3. **ຈັດການ exception** - ຫໍ່ການເອີ້ນການເທຣດດ້ວຍ `try/except`
4. **ທົດສອບໃນບັນຊີສາທິດ** - ໃຫ້ແນ່ໃຈວ່າທ່ານຢູ່ໃນບັນຊີສາທິດກ່ອນ
5. **ອ່ານເອກະສານ** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) ອະທິບາຍລະຫັດຂໍ້ຜິດພາດ
6. **ໃຊ້ async/await** - ທຸກ method ເປັນແບບ asynchronous
7. **Type hints** - ອີງໃສ່ການເຕີມອັດຕະໂນມັດຂອງ IDE
8. **ເບິ່ງຕົວຢ່າງ** - ໂຟນເດີ `examples/` ມີຊຸດຕົວຢ່າງທີ່ໃຊ້ງານໄດ້ຄົບ

## ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

[X] **ລືມໃຊ້ await**
```python
q = sugar.last_quote("EURUSD")  # ຢ່າລືມ await!
```

[+] **ໃຊ້ await ສະເໝີ**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **ສົ່ງ lots ແບບ positional**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots ເປັນ keyword-only!
```

[+] **ສົ່ງ lots ເປັນ keyword**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **ບໍ່ຈັດການ exception**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # ບໍ່ມີ try/except!
```

[+] **ຈັດການ exception ສະເໝີ**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ເປີດ order ແລ້ວ: #{ticket}")
except Exception as e:
    print(f"ຂໍ້ຜິດພາດ: {e}")
```

## ຂໍຄວາມຊ່ວຍເຫຼືອ

- **ປະເພດ Protobuf**: ເບິ່ງໂຟນເດີ `package/MetaRpcMT4/` ສຳລັບນິຍາມ protobuf ທັງໝົດ
- **ລະຫັດຂໍ້ຜິດພາດ**: ເບິ່ງ [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **ຕົວຢ່າງ**: ເບິ່ງໂຟນເດີ `examples/` ສຳລັບໂຄ້ດທີ່ໃຊ້ງານໄດ້
- **ເອກະສານ API**: ເບິ່ງພາກອ້າງອີງ API

## ຕົວຢ່າງ: ຟັງຊັນແຊນບັອກຄົບຊຸດ

ນີ້ສອດຄ່ອງກັບ `run_user_code(account, service, sugar)` ຈິງໃນ
`examples/5_usercode/17_usercode.py` — ການເຊື່ອມຕໍ່ເຮັດໃຫ້ທ່ານແລ້ວ, ດັ່ງນັ້ນທ່ານ
ພຽງແຕ່ເພີ່ມຕັກກະ:

```python
async def run_user_code(account, service, sugar):
    """ແຊນບັອກຂອງທ່ານ. `account`, `service`, `sugar` ເຊື່ອມຕໍ່ ແລະ ພ້ອມແລ້ວ."""

    # ສະຖານະບັນຊີ
    try:
        summary = await service.account_summary()
        print(f"ຍອດເງິນ: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"ຂໍ້ຜິດພາດຍອດເງິນ: {e}")
        return

    # ຂະໜາດ lot ຕາມຄວາມສ່ຽງ (1% ພ້ອມ SL 50 pips)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"ຂໍ້ຜິດພາດຂະໜາດ lot: {e}")
        return

    # ເປີດ market order ພ້ອມ SL/TP ເປັນ pips
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] ເປີດ order ແລ້ວ: #{ticket} ດ້ວຍ {lots:.2f} lot")
    except Exception as e:
        print(f"ຂໍ້ຜິດພາດ order: {e}")
        return

    print("ດຳເນີນຍຸດທະສາດສຳເລັດ!")
```

**ເທຣດໃຫ້ສະບາຍ!**
