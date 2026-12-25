# ສັນຍາລັກ

> ລາຍຊື່ສັນຍາລັກທັງໝົດທີ່ມີໃນບັນຊີ — ຊື່ ແລະ ດັດຊະນີຂອງພວກມັນ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.symbols(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ທຸກເຄື່ອງມືທີ່ນາຍໜ້າເປີດໃຫ້ໃນບັນຊີນີ້ ເປັນຄູ່ `(name, index)`.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອຄົ້ນຫາສັນຍາລັກທີ່ເທຣດໄດ້ໃນເວລາແລ່ນ ແລະ ກວດສອບຂໍ້ມູນທີ່ຜູ້ໃຊ້ປ້ອນ.
* **ໃຊ້ເມື່ອໃດ.** ຕອນເລີ່ມ, ຕອນສ້າງລາຍການເລືອກສັນຍາລັກ, ຫຼື ກ່ອນດຶງລາຄາ/ເທຣດຊື່ທີ່ຍັງບໍ່ຮູ້.

---

## 🎯 ຈຸດປະສົງ

* ລາຍຊື່ສັນຍາລັກຄົບຈາກນາຍໜ້າ
* ກວດສອບຊື່ສັນຍາລັກກ່ອນໃຊ້
* ສ້າງຕາຕະລາງຄົ້ນຫາ (ຊື່ → ດັດຊະນີ) ສຳລັບການເອີ້ນອື່ນ

---

## ລາຍເຊັນວິທີ

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message SymbolsRequest {
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `SymbolsData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | ສັນຍາລັກທັງໝົດທີ່ມີ |

ແຕ່ລະ `SymbolNameInfo`:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `symbol_name` | `str` | ຊື່ສັນຍາລັກ (ເຊັ່ນ `"EURUSD"`) |
| `symbol_index` | `int` | ດັດຊະນີທີ່ນາຍໜ້າກຳນົດ |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ລະວັງຊື່ຟິວ.** ຟິວຊ້ຳແມ່ນ `SymbolNameInfos` (PascalCase) — ໃຊ້ `data.SymbolNameInfos`, ບໍ່ແມ່ນ `symbol_name_infos`.
* **ຊື່ແມ່ນຂອງນາຍໜ້າ.** ສັນຍາລັກອາດມີຄຳຕໍ່ທ້າຍ (`EURUSD.m`, `EURUSD-ECN`) — ຢ່າສົມມຸດວ່າມີ `"EURUSD"` ແບບບໍ່ມີຄຳຕໍ່; ໃຫ້ກວດລາຍຊື່.
* **ນີ້ແມ່ນລາຍການ, ບໍ່ແມ່ນກົດ.** ສຳລັບຂີດຈຳກັດ lot, digits ແລະ ໂໝດເທຣດ ໃຊ້ [symbol_params_many](symbol_params_many.md); ສຳລັບລາຄາ ໃຊ້ [quote](quote.md).
* **Market Watch.** ນາຍໜ້າບາງລາຍຕ້ອງໃຫ້ເລືອກສັນຍາລັກກ່ອນຈຶ່ງສົ່ງລາຄາ — ເບິ່ງ [symbol_select](symbol_select.md).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ລາຍຊື່ ແລະ ນັບຈຳນວນ

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"ພົບ {len(names)} ສັນຍາລັກ, ເຊັ່ນ {names[:8]}")
    return names
```

### 2) ສັນຍາລັກມີຢູ່ບໍ (ຍອມຮັບຄຳຕໍ່ທ້າຍ)?

ກວດສອບສັນຍາລັກທີ່ຕ້ອງການ ໂດຍຍອມຮັບຄຳຕໍ່ທ້າຍຂອງນາຍໜ້າ.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # ຖ້າບໍ່ພົບ ໃຊ້ຊື່ທຳອິດທີ່ເລີ່ມດ້ວຍສັນຍາລັກພື້ນຖານ
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"ບໍ່ພົບ '{wanted}'; ໃຊ້ '{matches[0]}'")
        return matches[0]
    raise ValueError(f"ບໍ່ມີສັນຍາລັກທີ່ກົງກັບ {wanted!r}")
```

### 3) ແຜນທີ່ ຊື່ → ດັດຊະນີ

ສ້າງຕາຕະລາງຄົ້ນຫາທີ່ໃຊ້ຊ້ຳໄດ້ໃນບ່ອນອື່ນ.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ຊື່ຟິວຜິດ.** ຊື່ທີ່ຖືກແມ່ນ `SymbolNameInfos` (S ໃຫຍ່, ຮູບພະຫຸພົດ) — ເປັນສາເຫດທົ່ວໄປຂອງ `AttributeError`.
* **ຄຳຕໍ່ທ້າຍ.** ຢ່າຂຽນຕາຍ `"EURUSD"`; ໃຫ້ແກ້ຊື່ຕາມລາຍຊື່ຈິງ ເພື່ອຮອງຮັບນາຍໜ້າທີ່ໃຊ້ຄຳຕໍ່ທ້າຍ.
* **ມີແຕ່ລາຍການ.** ບໍ່ມີລາຄາ ຫຼື ກົດການເທຣດຢູ່ນີ້ — ໃຊ້ຄູ່ກັບ [quote](quote.md) / [symbol_params_many](symbol_params_many.md).

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ບໍ່ວ່າງ.** ເມື່ອເຊື່ອມບັນຊີສາທິດ, `SymbolNameInfos` ມີຫຼາຍລາຍການ ແລະ ຊື່ບໍ່ຊ້ຳກັນ.
* **ການແກ້ຊື່.** `resolve_symbol("EURUSD")` ສົ່ງຄືນຊື່ຈິງທີ່ມີໃນລາຍຊື່.
* **ຄວາມຄົບຂອງແຜນທີ່.** ແຜນທີ່ ຊື່→ດັດຊະນີ ມີຄວາມຍາວເທົ່າກັບລາຍຊື່ສັນຍາລັກ (ບໍ່ມີຊື່ຊ້ຳ).

---

## 📚 ເບິ່ງເພີ່ມ

* [ລາຄາ](quote.md)
* [ພາຣາມິເຕີສັນຍາລັກ](symbol_params_many.md)
* [ເລືອກສັນຍາລັກ (Market Watch)](symbol_select.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
