# ພາຣາມິເຕີສັນຍາລັກ

> ປຶ້ມກົດຕໍ່ສັນຍາລັກ: digits, ຂີດຈຳກັດ lot, stops level, ມູນຄ່າ tick, ໂໝດເທຣດ ແລະ ອື່ນໆ — ສຳລັບສັນຍາລັກໜຶ່ງ ຫຼື ທັງໝົດ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.symbol_params_many(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ຂໍ້ກຳນົດການເທຣດຂອງສັນຍາລັກ — ຕົວເລກທີ່ຕ້ອງໃຊ້ເພື່ອກຳນົດຂະໜາດ, ປັດເສດ ແລະ ກວດສອບ order.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອປັບປະລິມານ/ລາຄາໃຫ້ຖືກຕ້ອງ, ເຄົາລົບໄລຍະ stop ຕ່ຳສຸດຂອງນາຍໜ້າ, ແລະ ຄຳນວນເງິນຕໍ່ pip.
* **ໃຊ້ເມື່ອໃດ.** ກ່ອນກຳນົດຂະໜາດ ຫຼື ສົ່ງ order; ເກັບຜົນໄວ້ ແລະ ຣີເຟຣຊເປັນຄັ້ງຄາວ.

---

## 🎯 ຈຸດປະສົງ

* ປະລິມານ min / max / step / limit
* Digits ແລະ ຂະໜາດ point (ຄວາມລະອຽດ)
* ລະດັບ stops ແລະ freeze (ໄລຍະ SL/TP ຕ່ຳສຸດ)
* ມູນຄ່າ tick / ຂະໜາດ tick / ຂະໜາດສັນຍາ (ຄຳນວນ P/L)
* ໂໝດເທຣດ, ໂໝດປະຕິບັດ, ໂໝດຄຳນວນ margin
* Swap, margin, ສະກຸນເງິນພື້ນຖານ/ກຳໄລ/margin

---

## ລາຍເຊັນວິທີ

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // ສັນຍາລັກດຽວ; ຂ້າມ/ວ່າງ ເພື່ອດຶງທັງໝົດ
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` ມີ 67 ຟິວ; ຟິວທີ່ກ່ຽວກັບການເທຣດຢູ່ດ້ານລຸ່ມ.

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbol_name` | str, ທາງເລືອກ | ຈຳກັດໃຫ້ສັນຍາລັກດຽວ; ຂ້າມເພື່ອດຶງທຸກສັນຍາລັກ. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `SymbolParamsManyData`

`symbol_infos` — ລາຍການຂອງ `SymbolParamsManyInfo`. ຟິວຫຼັກ (ສັງເກດຊື່ແບບ PascalCase):

**ຕົວຕົນ ແລະ ຄວາມລະອຽດ**

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `SymbolName` | `str` | ຊື່ສັນຍາລັກ |
| `Digits` | `int` | ຈຳນວນຕົວເລກທົດສະນິຍົມຂອງລາຄາ |
| `Point` | `float` | ຂະໜາດ point (ເຊັ່ນ 0.00001) |
| `SymDescription` | `str` | ຄຳອະທິບາຍທີ່ຄົນອ່ານໄດ້ |
| `Path` | `str` | ເສັ້ນທາງ/ໝວດໃນ Market Watch |

**ປະລິມານ (lots)**

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | lots ຕ່ຳສຸດ / ສູງສຸດ ຕໍ່ order |
| `VolumeStep` | `float` | ຂັ້ນເພີ່ມຂອງ lot |
| `VolumeLimit` | `float` | ປະລິມານລວມສູງສຸດຕໍ່ສັນຍາລັກ (0 = ບໍ່ຈຳກັດ) |

**ກົດການເທຣດ**

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | ໄລຍະຕ່ຳສຸດ (points) ຂອງ SL/TP ຈາກລາຄາ |
| `TradeFreezeLevel` | `int` | ໄລຍະ freeze (points) ໃກ້ລາຄາ |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | ສິ່ງທີ່ອະນຸຍາດ (ເຕັມ / ສະເພາະ long / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | ແບບຈຳລອງການປະຕິບັດ |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | ໂໝດຄຳນວນ margin |

**ຄຳນວນ P/L ແລະ ຕົ້ນທຶນ**

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | ເງິນຕໍ່ tick ສຳລັບ 1 lot |
| `TradeTickSize` | `float` | ການປ່ຽນລາຄາຂອງ tick ໜຶ່ງ |
| `TradeContractSize` | `float` | ຫົວໜ່ວຍຕໍ່ lot |
| `SwapLong` / `SwapShort` | `float` | ອັດຕາ swap |
| `MarginInitial` | `float` | margin ເລີ່ມຕົ້ນຕໍ່ lot |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | ສະກຸນເງິນຂອງສັນຍາລັກ |

**ລາຄາ** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) ກໍມີໃຫ້ເພື່ອຄວາມສະດວກ.

---

## 🧱 enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — ຟິວ `TradeMode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | ປິດການເທຣດ |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | ສະເພາະ long |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | ສະເພາະ short |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | ສະເພາະປິດ |
| `SYMBOL_TRADE_MODE_FULL` | 4 | ເຂົ້າເຖິງເຕັມ |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — ຟິວ `TradeExeMode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | ປະຕິບັດແບບ request |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | ປະຕິບັດທັນທີ |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | ປະຕິບັດຕາມຕະຫຼາດ |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | ປະຕິບັດຜ່ານຕະຫຼາດຫຼັກ |

### `SP_ENUM_TRADE_CALC_MODE` — ຟິວ `TradeCalcMode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | ຄຳນວນ margin ແບບ Forex |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | ຄຳນວນ margin ແບບ Futures |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | ຄຳນວນ margin ແບບ CFD |

> ເຂົ້າເຖິງຜ່ານ `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` ແລະ ອື່ນໆ.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ຊື່ຟິວແບບ PascalCase.** ຟິວສ່ວນໃຫຍ່ແມ່ນ `Digits`, `Point`, `VolumeMin`, `TradeMode` — ຕົວພິມໃຫຍ່, ຕ່າງຈາກ snake_case ໃນສ່ວນອື່ນຂອງ API.
* **Stops level ເປັນ points, ບໍ່ແມ່ນ pips.** `TradeStopsLevel` ແມ່ນໄລຍະ SL/TP ຕ່ຳສຸດເປັນ points — ແປງດ້ວຍ `Point` (ແລະ ຈື່ວ່າ 1 pip = 10 points ໃນສັນຍາລັກ 5 ຕົວເລກ).
* **ນີ້ແມ່ນແຫຼ່ງສຳລັບການປັບຄ່າ.** `VolumeMin/Max/Step` ປັດ lots; `Digits`/`Point` ປັດລາຄາ. `normalize_lot` / `normalize_price` ຂອງ MT4Sugar ສ້າງຈາກສິ່ງເຫຼົ່ານີ້.
* **ຮ້ອງຂໍໜຶ່ງ ຫຼື ທັງໝົດ.** ສົ່ງ `symbol_name` ສຳລັບສັນຍາລັກດຽວ; ຂ້າມເພື່ອດຶງຕາຕະລາງທັງໝົດ (ອາດໃຫຍ່).
* **ເກັບໄວ້.** ຄ່າເຫຼົ່ານີ້ປ່ຽນນ້ອຍໃນມື້ — ດຶງຄັ້ງດຽວແລ້ວໃຊ້ຊ້ຳ, ຣີເຟຣຊເປັນຄັ້ງຄາວ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ປັບ lot ໃຫ້ຕາມກົດຂອງນາຍໜ້າ

ປັດປະລິມານທີ່ຕ້ອງການໃຫ້ຢູ່ໃນຊ່ວງ `[min, max]` ທີ່ອະນຸຍາດ ແລະ ຕາມຂັ້ນທີ່ຖືກ.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) SL ຫ່າງຈາກລາຄາພໍບໍ?

ກວດໄລຍະ stop ກັບ `TradeStopsLevel` ກ່ອນສົ່ງ order.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL ໃກ້ເກີນໄປ: {sl_distance_price:.5f} < ຕ່ຳສຸດ {min_distance:.5f}")
        return False
    return True
```

### 3) ເງິນຕໍ່ pip ສຳລັບ lot

ຄຳນວນມູນຄ່າ P/L ຂອງ pip ໜຶ່ງ ເພື່ອກຳນົດຂະໜາດຕາມຄວາມສ່ຽງ.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # pip = 10 points ໃນສັນຍາລັກ 5/3 ຕົວເລກ, ບໍ່ດັ່ງນັ້ນ 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: ~{value:.2f} {info.CurrencyProfit} ຕໍ່ pip ສຳລັບ {lots} lot")
    return value
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **PascalCase, ບໍ່ແມ່ນ snake_case.** ໃຊ້ `info.VolumeMin`, ບໍ່ແມ່ນ `info.volume_min` — ງ່າຍທີ່ຈະເກີດ `AttributeError`.
* **Points ກັບ pips.** `TradeStopsLevel`, `TradeFreezeLevel` ແລະ `Point` ເປັນ points; ແປງເປັນ pips ກ່ອນປຽບກັບ SL/TP ທີ່ອີງ pip.
* **`TradeStopsLevel` ອາດເປັນ 0.** ນາຍໜ້າບາງລາຍລາຍງານ 0 (ບໍ່ມີຂັ້ນຕ່ຳ) — SL/TP ສາມາດຢູ່ໄດ້ທຸກບ່ອນ, ແຕ່ຍັງຕ້ອງປັບຕາມ `Digits`.
* **Payload ໃຫຍ່ສຳລັບ "ທັງໝົດ".** ການຂ້າມ `symbol_name` ສົ່ງຄືນທຸກສັນຍາລັກ — ຮ້ອງຂໍໜຶ່ງເມື່ອຕ້ອງການແຕ່ໜຶ່ງ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ສັນຍາລັກດຽວ.** `symbol_params_many("EURUSD").symbol_infos` ມີໜຶ່ງລາຍການ ພ້ອມ `SymbolName == "EURUSD"`.
* **ການປັບຄ່າ.** `normalize_lot(..., 0.0234)` ສົ່ງຄືນຕົວຄູນຂອງ `VolumeStep` ພາຍໃນ `[VolumeMin, VolumeMax]`.
* **ທຸກສັນຍາລັກ.** ການຂ້າມ `symbol_name` ສົ່ງຄືນຫຼາຍລາຍການ; ແຕ່ລະອັນມີ `Digits` ແລະ `VolumeStep` ເປັນບວກ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ມູນຄ່າ ແລະ ຂະໜາດ tick](tick_value_with_size.md)
* [ສັນຍາລັກ](symbols.md)
* [ລາຄາ](quote.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
