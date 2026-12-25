# ມູນຄ່າ ແລະ ຂະໜາດ tick

> ມູນຄ່າ tick, ຂະໜາດ tick ແລະ ຂະໜາດສັນຍາຕໍ່ສັນຍາລັກ — ຂໍ້ມູນເຂົ້າສຳລັບຄຳນວນ P/L ແລະ ຂະໜາດຕຳແໜ່ງຕາມຄວາມສ່ຽງ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.tick_value_with_size(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ສຳລັບແຕ່ລະສັນຍາລັກທີ່ຮ້ອງຂໍ: ມູນຄ່າເງິນຂອງ tick ໜຶ່ງ, ຂະໜາດລາຄາຂອງ tick ໜຶ່ງ, ແລະ ຂະໜາດສັນຍາ (ຫົວໜ່ວຍຕໍ່ lot).
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອແປງ pips ເປັນເງິນ — ເງິນຕໍ່ pip, ປະມານ P/L, ແລະ ກຳນົດ lot ຕາມຄວາມສ່ຽງ.
* **ໃຊ້ເມື່ອໃດ.** ເມື່ອຄຳນວນຂະໜາດຕຳແໜ່ງຈາກຄວາມສ່ຽງເປັນເງິນ/ເປີເຊັນ, ຫຼື ຕີມູນຄ່າການເຄື່ອນໄຫວ.

---

## 🎯 ຈຸດປະສົງ

* ມູນຄ່າ tick (ເງິນຕໍ່ tick ສຳລັບ 1 lot)
* ຂະໜາດ tick (ການປ່ຽນລາຄາຂອງ tick ໜຶ່ງ)
* ຂະໜາດສັນຍາ (ຫົວໜ່ວຍຕໍ່ lot)
* ເບົາ — ມີແຕ່ຕົວເລກທີ່ຕ້ອງໃຊ້ສຳລັບການກຳນົດຂະໜາດ

---

## ລາຍເຊັນວິທີ

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // ເງິນຕໍ່ tick, 1 lot
  double TradeTickSize = 4;       // ການປ່ຽນລາຄາຕໍ່ tick
  double TradeContractSize = 5;   // ຫົວໜ່ວຍຕໍ່ lot
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | ສັນຍາລັກທີ່ຈະຖາມ, ເຊັ່ນ `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `TickValueWithSizeData`

`infos` — ລາຍການຂອງ `SymbolTickValueWithSizeInfo`:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `symbolName` | `str` | ສັນຍາລັກ (ສັງເກດ camelCase) |
| `TradeTickValue` | `float` | ມູນຄ່າເງິນຂອງ tick ໜຶ່ງ, ສຳລັບ 1 lot (ໃນສະກຸນເງິນຝາກ) |
| `TradeTickSize` | `float` | ການປ່ຽນລາຄາຂອງ tick ໜຶ່ງ |
| `TradeContractSize` | `float` | ຫົວໜ່ວຍຕໍ່ lot |
| `index` | `int` | ຕຳແໜ່ງໃນ request |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ນີ້ແມ່ນຊຸດຍ່ອຍຂອງ [symbol_params_many](symbol_params_many.md)** ທີ່ຕ້ອງໃຊ້ສຳລັບການກຳນົດຂະໜາດ — ໃຊ້ເມື່ອຕ້ອງການແຕ່ຕົວເລກ tick/ສັນຍາຂອງຫຼາຍສັນຍາລັກພ້ອມກັນ.
* **ເງິນຕໍ່ pip** = `TradeTickValue × (pip_size / TradeTickSize)`, ບ່ອນທີ່ `pip_size` ແມ່ນ 10 × point ໃນ FX 5/3 ຕົວເລກ (ດຶງ `Point`/`Digits` ຈາກ [symbol_params_many](symbol_params_many.md)).
* **ຊື່ຟິວປະສົມຕົວພິມ.** `symbolName` ແມ່ນ camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` ແມ່ນ PascalCase.
* **ຄ່າແມ່ນຕໍ່ 1 lot** ໃນສະກຸນເງິນຝາກຂອງບັນຊີ — ຄູນດ້ວຍຂະໜາດ lot ຂອງທ່ານ.
* **MT4Sugar ສ້າງຈາກສິ່ງນີ້** ສຳລັບ `calc_lot_by_risk` / `calc_cash_risk`.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ມູນຄ່າ tick ຂອງກຸ່ມສັນຍາລັກ

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} ມູນຄ່າ_tick={i.TradeTickValue:.5f} "
              f"ຂະໜາດ_tick={i.TradeTickSize:.5f} ສັນຍາ={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) ເງິນຕໍ່ pip

ແປງມູນຄ່າ tick ເປັນມູນຄ່າຕໍ່ pip (ຕ້ອງການຂະໜາດ pip ຂອງສັນຍາລັກ).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} ຕໍ່ pip ສຳລັບ {lots} lot")
    return value
```

### 3) ຂະໜາດ lot ຕາມຄວາມສ່ຽງ

ກຳນົດຂະໜາດຕຳແໜ່ງ ເພື່ອໃຫ້ການຖືກ stop-loss ມີຕົ້ນທຶນຄົງທີ່.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # ຕໍ່ pip ສຳລັບ 1 lot
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # ປັດຕາມຂັ້ນປະລິມານຂອງນາຍໜ້າ
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"ຄວາມສ່ຽງ {risk_amount:.2f} @ SL {sl_pips} pip -> {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ຟິວປະສົມຕົວພິມ.** `symbolName` (camelCase) ແຕ່ `TradeTickValue` (PascalCase) — ຕ້ອງກົງທຸກຕົວ.
* **ຕໍ່ 1 lot.** ຈື່ວ່າຕ້ອງຄູນຕາມຂະໜາດ lot; ຄ່າດິບສົມມຸດ 1 lot.
* **Pip ກັບ tick.** Tick ≠ pip. ແປງຜ່ານຂະໜາດ pip ຂອງສັນຍາລັກ (`Point`/`Digits` ຈາກ [symbol_params_many](symbol_params_many.md)).
* **ສະກຸນເງິນຝາກ.** `TradeTickValue` ຢູ່ໃນສະກຸນເງິນບັນຊີແລ້ວ — ບໍ່ຕ້ອງແປງ FX.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ສັນຍາລັກທີ່ຮູ້.** ສຳລັບ EURUSD ໃນບັນຊີ USD, `TradeTickValue` ≈ 1.0 ສຳລັບ 1 lot ທີ່ຂະໜາດ tick 0.00001.
* **ຊຸດ.** ການຮ້ອງຂໍ 3 ສັນຍາລັກ ສົ່ງຄືນສູງສຸດ 3 `infos`; ຈັບຄູ່ຕາມ `symbolName`.
* **ຄວາມສົມເຫດສົມຜົນຂອງຂະໜາດ.** `lot_for_risk(risk=50, sl_pips=50)` ໃນ EURUSD ສົ່ງຄືນປະມານ 0.10 lot (≈ $1/pip) — ປັບຕາມມູນຄ່າ tick ຈິງ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ພາຣາມິເຕີສັນຍາລັກ](symbol_params_many.md)
* [ສັນຍາລັກ](symbols.md)
* [ສະຫຼຸບບັນຊີ](../1. Account_Information/account_summary.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
