# ເລືອກສັນຍາລັກ (Market Watch)

> ເພີ່ມສັນຍາລັກເຂົ້າ Market Watch ຫຼື ເອົາອອກຈາກນັ້ນ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.symbol_select(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ສະຫຼັບສັນຍາລັກໃນ Market Watch ຂອງ terminal (select = ເພີ່ມ, deselect = ເອົາອອກ).
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ນາຍໜ້າບາງລາຍຈະບໍ່ສົ່ງລາຄາ ຫຼື ໃຫ້ເທຣດສັນຍາລັກ ຈົນກວ່າຈະຖືກເລືອກ.
* **ໃຊ້ເມື່ອໃດ.** ກ່ອນດຶງລາຄາ/ເທຣດສັນຍາລັກທີ່ອາດຍັງບໍ່ຢູ່ໃນ Market Watch.

---

## 🎯 ຈຸດປະສົງ

* ເພີ່ມສັນຍາລັກເຂົ້າ Market Watch
* ເອົາສັນຍາລັກອອກຈາກ Market Watch
* ຢືນຢັນການດຳເນີນການຜ່ານ `success`

---

## ລາຍເຊັນວິທີ

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = ເພີ່ມເຂົ້າ Market Watch, False = ເອົາອອກ
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbol` | `str` | ຊື່ສັນຍາລັກ. |
| `select` | `bool` | `True` ເພື່ອເພີ່ມເຂົ້າ Market Watch, `False` ເພື່ອເອົາອອກ. ຄ່າເລີ່ມຕົ້ນ `True`. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `SymbolSelectData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `success` | `bool` | True ຖ້າການເລືອກ/ຍົກເລີກການເລືອກຖືກນຳໃຊ້ |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ເລືອກກ່ອນດຶງລາຄາ/ເທຣດ** ສັນຍາລັກທີ່ຍັງບໍ່ຢູ່ໃນ Market Watch — ນາຍໜ້າບາງລາຍປະຕິເສດຂໍ້ມູນ/order ຂອງສັນຍາລັກທີ່ຍັງບໍ່ໄດ້ເລືອກ.
* **ຍົກເລີກການເລືອກເພື່ອຈັດລາຍການ** (`select=False`), ແຕ່ຢ່າເອົາສັນຍາລັກທີ່ຍັງມີ order ເປີດ ຫຼື subscription ທີ່ກຳລັງໃຊ້ອອກ.
* **ເກືອບເປັນ idempotent.** ການເລືອກສັນຍາລັກທີ່ເລືອກແລ້ວ ພຽງສົ່ງຄືນ `success=True`.
* **ກວດສອບຊື່ກ່ອນ** ດ້ວຍ [symbols](symbols.md) — ການເລືອກສັນຍາລັກທີ່ບໍ່ມີຈະລົ້ມເຫຼວ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ໃຫ້ແນ່ໃຈວ່າສັນຍາລັກພ້ອມໃຊ້

ຟັງຊັນຊ່ວຍທີ່ເອີ້ນກ່ອນດຶງລາຄາ/ເທຣດສັນຍາລັກທີ່ຍັງບໍ່ຄຸ້ນ.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"ເລືອກ {symbol} ບໍ່ໄດ້")
    return res.success

# ການໃຊ້:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) ເພີ່ມແລ້ວເອົາອອກ

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # ຈັດລາຍການ
```

### 3) ກຽມລາຍການຕິດຕາມ

ເລືອກທຸກສັນຍາລັກທີ່ຍຸດທະສາດຕ້ອງການໄວ້ກ່ອນ.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("ເລືອກບໍ່ສຳເລັດ:", missing)
    return ok
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ສັນຍາລັກບໍ່ຖືກຕ້ອງ.** ການເລືອກຊື່ທີ່ບໍ່ມີໃນບັນຊີຈະລົ້ມເຫຼວ (ຫຼື ຍົກ exception) — ໃຫ້ແກ້ຊື່ຕາມ [symbols](symbols.md) ກ່ອນ.
* **ຢ່າຍົກເລີກການເລືອກສັນຍາລັກທີ່ກຳລັງໃຊ້.** ການເອົາສັນຍາລັກທີ່ມີ order ເປີດ ຫຼື stream ສົດອອກ ອາດລົບກວນພວກມັນ.
* **ການເລືອກ ≠ ການຮັບປະກັນຂໍ້ມູນ.** `success=True` ໝາຍຄວາມວ່າມັນຢູ່ໃນ Market Watch; ລາຄາທຳອິດອາດຊ້າຊົ່ວຄາວຂະນະທີ່ຂໍ້ມູນຖືກໂຫຼດ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເລືອກສັນຍາລັກທີ່ຖືກຕ້ອງ.** ສົ່ງຄືນ `success=True`; ການເອີ້ນ [quote](quote.md) ຕໍ່ຈາກນັ້ນໃຊ້ໄດ້.
* **ຍົກເລີກການເລືອກ.** `select=False` ສົ່ງຄືນ `success=True` ສຳລັບສັນຍາລັກທີ່ເລືອກແລ້ວ.
* **ຊື່ບໍ່ຖືກຕ້ອງ.** ສັນຍາລັກປອມສົ່ງຄືນ `success=False` ຫຼື ຍົກ `ApiExceptionMT4`.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສັນຍາລັກ](symbols.md)
* [ລາຄາ](quote.md)
* [ພາຣາມິເຕີສັນຍາລັກ](symbol_params_many.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
