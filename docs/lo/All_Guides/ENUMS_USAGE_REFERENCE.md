# ເອກະສານອ້າງອີງການໃຊ້ ENUM — MT4Account (Python)

> ຕາຕະລາງຄົ້ນຫາວ່າ method ລະດັບຕ່ຳຂອງ MT4Account ໃດໃຊ້ ENUM.
> method, ຊື່ enum ແລະຈຳນວນຄ່າດ້ານລຸ່ມ ນຳມາໂດຍກົງຈາກ
> ນິຍາມ protobuf ຂອງ `MetaRpcMT4`.

---

## ✅ ສະຖິຕິສະຫຼຸບ

| ກຸ່ມ method | ໃຊ້ ENUM | ທັງໝົດ | ອັດຕາສ່ວນ |
|--------------|------------|-------|------------|
| **ຂໍ້ມູນບັນຊີ** | 1 | 1 | 100% |
| **order ແລະປະຫວັດ** | 2 | 3 | 67% |
| **ສັນຍາລັກ ແລະລາຄາ** | 2 | 6 | 33% |
| **ການດຳເນີນການເທຣດ** | 2 | 4 | 50% |
| **method ສະຕຣີມ** | 2 | 4 | 50% |
| **ລວມ** | **9** | **18** | **50%** |

> MT4 ມີລາຍການ order ດຽວ (ບໍ່ແຍກ positions/deals ແບບ MT5) ແລະ
> ບໍ່ມີ Depth-of-Market, `order_check` ຫຼື method `order_calc_*` — ສິ່ງເຫຼົ່ານັ້ນມີສະເພາະໃນ MT5.

---

## 👤 1. ຂໍ້ມູນບັນຊີ (1 method)

### 1/1 method ໃຊ້ ENUM (100%)

| Method | ຈຳນວນ ENUM | ຄຳອະທິບາຍ | ENUM ຂາເຂົ້າ | ENUM ຂາອອກ |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 2]**<br>ລວມ: 2 ENUM | ດຶງຂໍ້ມູນບັນຊີທັງໝົດໃນການເອີ້ນຄັ້ງດຽວ (ແນະນຳ) | - | `EnumAccountTradeMode` (3 ຄ່າ) - ປະເພດບັນຊີ: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 ຄ່າ) - ໂໝດຄຳນວນ margin |

---

## 📋 2. order ແລະປະຫວັດ (3 method)

### 2/3 method ໃຊ້ ENUM (67%)

| Method | ຈຳນວນ ENUM | ຄຳອະທິບາຍ | ENUM ຂາເຂົ້າ | ENUM ຂາອອກ |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[ຂາເຂົ້າ: 1, ຂາອອກ: 1]**<br>ລວມ: 2 ENUM | ດຶງ order ທີ່ເປີດຢູ່ທັງໝົດ (ຕະຫຼາດ + pending) | `EnumOpenedOrderSortType` (4 ຄ່າ) - ໂໝດຈັດລຽງ | `OpenedOrderType` (8 ຄ່າ) - ການດຳເນີນການ order: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ດຶງສະເພາະເລກ ticket (ແບບເບົາ) | - | - |
| **orders_history** | **[ຂາເຂົ້າ: 1, ຂາອອກ: 1]**<br>ລວມ: 2 ENUM | ດຶງ order ປະຫວັດ (ທີ່ປິດແລ້ວ) ແບບແບ່ງໜ້າ | `EnumOrderHistorySortType` (6 ຄ່າ) - ໂໝດຈັດລຽງ | `OpenedOrderType` (8 ຄ່າ) - ປະເພດການດຳເນີນການ order |

---

## 📊 3. ສັນຍາລັກ ແລະລາຄາ (6 method)

### 2/6 method ໃຊ້ ENUM (33%)

| Method | ຈຳນວນ ENUM | ຄຳອະທິບາຍ | ENUM ຂາເຂົ້າ | ENUM ຂາອອກ |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ສະແດງສັນຍາລັກທັງໝົດທີ່ມີໃນບັນຊີ | - | - |
| **quote** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ດຶງລາຄາສັນຍາລັກດຽວ (Bid/Ask) | - | - |
| **quote_many** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ດຶງລາຄາຫຼາຍສັນຍາລັກໃນຄັ້ງດຽວ | - | - |
| **quote_history** | **[ຂາເຂົ້າ: 1, ຂາອອກ: 0]**<br>ລວມ: 1 ENUM (9 ຄ່າ) | ດຶງປະຫວັດແທ່ງ OHLC ຂອງສັນຍາລັກ | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 ຄ່າ) - ຊ່ວງເວລາ: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 3]**<br>ລວມ: 3 ENUM | ດຶງພາຣາມິເຕີລະອຽດຂອງຫຼາຍສັນຍາລັກ | - | **3 ENUM ໃນ SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 ຄ່າ) - ໂໝດຄຳນວນ margin<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 ຄ່າ) - ສິດເທຣດ<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 ຄ່າ) - ໂໝດປະຕິບັດ |
| **tick_value_with_size** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ດຶງ tick value / tick size / contract size | - | - |

---

## 💰 4. ການດຳເນີນການເທຣດ (4 method)

### 2/4 method ໃຊ້ ENUM (50%)

| Method | ຈຳນວນ ENUM | ຄຳອະທິບາຍ | ENUM ຂາເຂົ້າ | ENUM ຂາອອກ |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[ຂາເຂົ້າ: 1, ຂາອອກ: 0]**<br>ລວມ: 1 ENUM (6 ຄ່າ) | ສົ່ງ order ຕະຫຼາດ ຫຼື pending | `OrderSendOperationType` (6 ຄ່າ) - ການດຳເນີນການ: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ແກ້ SL/TP/ລາຄາ ຂອງ order ທີ່ມີຢູ່ | - | - |
| **order_close_delete** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 1]**<br>ລວມ: 1 ENUM (2 ຄ່າ) | ປິດ order ຕະຫຼາດ ຫຼືລຶບ pending | - | `OrderCloseDeleteMode` (2 ຄ່າ): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ປິດ order ດ້ວຍ order ທີ່ກົງກັນຂ້າມ | - | - |

---

## 📡 5. method ສະຕຣີມ (4 method)

### 2/4 method ໃຊ້ ENUM (50%)

| Method | ຈຳນວນ ENUM | ຄຳອະທິບາຍ | ENUM ຂາເຂົ້າ | ENUM ຂາອອກ |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ສະຕຣີມຂໍ້ມູນ tick (ການອັບເດດ Bid/Ask) | - | - |
| **on_trade** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 2]**<br>ລວມ: 2 ENUM | ສະຕຣີມເຫດການເທຣດ (order ໃໝ່/ທີ່ອັບເດດ) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 ຄ່າ) - ກຸ່ມເຫດການ: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 ຄ່າ) - ການດຳເນີນການ order ໃນ payload ຂອງເຫດການ |
| **on_opened_orders_tickets** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 0]**<br>ລວມ: 0 ENUM | ສະຕຣີມການປ່ຽນແປງລາຍການ ticket | - | - |
| **on_opened_orders_profit** | **[ຂາເຂົ້າ: 0, ຂາອອກ: 2]**<br>ລວມ: 2 ENUM | ສະຕຣີມການອັບເດດ P&L ຂອງ order ທີ່ເປີດຢູ່ | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 ຄ່າ) - ກຸ່ມເຫດການ<br>`SUB_ORDER_OPERATION_TYPE` (6 ຄ່າ) - ການດຳເນີນການ order ໃນ payload |

---

## 🗂 ປະເພດ ENUM ທັງໝົດໃນພາບດຽວ

| ENUM | ຄ່າ | ໂມດູນ | ໃຊ້ໂດຍ |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (in) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (in) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (out) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (out) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (in) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (out) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (in) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |

---

## ໝາຍເຫດສຳຄັນ

### ການເຂົ້າເຖິງ ENUM ໃນ Python

Python ເຂົ້າເຖິງ ENUM ຜ່ານໂມດູນ protobuf `mt4_term_api_*`:

**ຖືກຕ້ອງ:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ໃຊ້ຄ່າ ENUM
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**ຜິດ:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### ກໍລະນີພິເສດ

**1. enum ການດຳເນີນການ order ມີສາມແບບ.**
`OrderSendOperationType` (`OC_OP_*`, ໃຊ້ເພື່ອ *ສົ່ງ* order), `OpenedOrderType`
(`OO_OP_*`, ປະເພດທີ່ລາຍງານກັບມາໃນ order ທີ່ເປີດ/ປະຫວັດ) ແລະ
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, ໃຊ້ໃນເຫດການສະຕຣີມ) ອະທິບາຍ
ການດຳເນີນການຫົກແບບດຽວກັນ ແຕ່ເປັນປະເພດ enum ທີ່ແຕກຕ່າງກັນ — ຢ່າປະສົມຊື່ຄ່າຂອງພວກມັນ.
`OpenedOrderType` ມີລາຍການເພີ່ມສອງລາຍການທີ່ເທຣດບໍ່ໄດ້ ຄື `OO_OP_BALANCE` ແລະ
`OO_OP_CREDIT` ໃຊ້ສຳລັບບັນທຶກປະຫວັດຍອດເງິນ/credit.

**2. ລະຫັດທີ່ສົ່ງຄືນບໍ່ແມ່ນ ENUM.**
ລະຫັດສົ່ງຄືນ/ຂໍ້ຜິດພາດຂອງການດຳເນີນການເທຣດ ເປັນຈຳນວນເຕັມທຳມະດາ ບໍ່ແມ່ນ enum ທີ່ມີປະເພດ. ເບິ່ງ
[ເອກະສານອ້າງອີງລະຫັດສົ່ງຄືນ](RETURN_CODES_REFERENCE.md).

---

## ເບິ່ງເພີ່ມ

- [MT4Account — ເອກະສານອ້າງອີງ API](../MT4Account/MT4Account.Master.Overview.md)
- [ເອກະສານອ້າງອີງລະຫັດສົ່ງຄືນ](RETURN_CODES_REFERENCE.md)
- [ຄູ່ມືເລີ່ມຕົ້ນ](GETTING_STARTED.md)
