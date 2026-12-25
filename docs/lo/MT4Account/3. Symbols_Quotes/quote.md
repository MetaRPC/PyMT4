# ລາຄາ

> ລາຄາລ່າສຸດຂອງສັນຍາລັກດຽວ — bid, ask, ສູງ/ຕ່ຳຂອງມື້ ແລະ ເວລາປະທັບ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.quote(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ການອ່ານລາຄາຄັ້ງດຽວຂອງສັນຍາລັກໜຶ່ງ: `bid`/`ask` ປັດຈຸບັນ, `high`/`low` ຂອງ session, ແລະ ເວລາຂອງລາຄາ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອອ່ານຕະຫຼາດກ່ອນສົ່ງ ຫຼື ຈັດການ order.
* **ໃຊ້ເມື່ອໃດ.** ການອ່ານຄັ້ງດຽວ. ສຳລັບຟີດຕໍ່ເນື່ອງ ໃຊ້ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🎯 ຈຸດປະສົງ

* bid / ask ປັດຈຸບັນຂອງສັນຍາລັກ
* high / low ຂອງ session
* ເວລາປະທັບຂອງລາຄາ (ເຊີບເວີ / UTC)
* ຄຳນວນ spread ແລະ ກວດວ່າເທຣດໄດ້ບໍ

---

## ລາຍເຊັນວິທີ

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // ລາຄາສູງສຸດຂອງ session
  double low = 6;       // ລາຄາຕ່ຳສຸດຂອງ session
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbol` | `str` | ຊື່ສັນຍາລັກ, ເຊັ່ນ `"EURUSD"`. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `QuoteData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `symbol` | `str` | ສັນຍາລັກ |
| `bid` | `float` | bid ປັດຈຸບັນ (ທ່ານຂາຍທີ່ bid) |
| `ask` | `float` | ask ປັດຈຸບັນ (ທ່ານຊື້ທີ່ ask) |
| `high` / `low` | `float` | ສູງ / ຕ່ຳ ຂອງ session |
| `date_time` / `date_time_utc` | `datetime` | ເວລາຂອງລາຄາ (ເຊີບເວີ / UTC) |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **Spread = `ask − bid`.** ເປັນຫົວໜ່ວຍລາຄາ; ຫານດ້ວຍຂະໜາດ pip ຂອງສັນຍາລັກເພື່ອສະແດງເປັນ pips.
* **ຊື້ທີ່ ask, ຂາຍທີ່ bid.** market buy ມັກ fill ໃກ້ `ask`, market sell ໃກ້ `bid` — spread ແມ່ນຕົ້ນທຶນເຂົ້າຕະຫຼາດທັນທີ.
* **ຟິວເວລາແມ່ນ `date_time`** (ບໍ່ແມ່ນ `time`). ມັນເປັນ protobuf Timestamp — ແປງດ້ວຍ `.ToDatetime()`.
* **ສັນຍາລັກດຽວຕໍ່ການເອີ້ນ.** ສຳລັບຫຼາຍສັນຍາລັກ ໃຊ້ [quote_many](quote_many.md); ສຳລັບ stream ສົດ ໃຊ້ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **Market Watch.** ຖ້ານາຍໜ້າບໍ່ສົ່ງລາຄາ, ສັນຍາລັກອາດຕ້ອງຖືກເລືອກກ່ອນ — ເບິ່ງ [symbol_select](symbol_select.md).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) Bid / ask / spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) ເທຣດສະເພາະເມື່ອ spread ແຄບ

ຕົວກວດທີ່ເອີ້ນກ່ອນເຂົ້າ — ຂ້າມການເຂົ້າເມື່ອ spread ກວ້າງຜິດປົກກະຕິ (ຂ່າວ, ຊົ່ວໂມງສະພາບຄ່ອງຕ່ຳ).

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — ຂ້າມການເຂົ້າ")
        return False
    return True

# ການໃຊ້: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) ລາຄາຢູ່ຈຸດໃດຂອງຊ່ວງມື້ນີ້?

ວາງລາຄາກາງປັດຈຸບັນໃນຊ່ວງ high/low ຂອງ session (0% = ຕ່ຳ, 100% = ສູງ).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: ລາຄາກາງ={mid:.5f} ໃນ [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% ຂອງຊ່ວງ")
    return pct
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ພາບຖ່າຍ, ບໍ່ແມ່ນ stream.** ລາຄາແມ່ນລາຄາໃນເວລາເອີ້ນ; ຢ່າ poll ໃນວົງຈອນແຄບ — ໃຊ້ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ສຳລັບການອັບເດດສົດ.
* **Spread ເປັນຫົວໜ່ວຍລາຄາ.** ແປງເປັນ pips ດ້ວຍຂະໜາດ pip ຂອງສັນຍາລັກ (ເບິ່ງ [symbol_params_many](symbol_params_many.md)) ກ່ອນປຽບທຽບຂ້າມສັນຍາລັກ.
* **ສັນຍາລັກທີ່ຍັງບໍ່ໄດ້ເລືອກ.** ນາຍໜ້າບາງລາຍສົ່ງ error/ລາຄາວ່າງ ຈົນກວ່າສັນຍາລັກຈະຢູ່ໃນ Market Watch.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ກໍລະນີປົກກະຕິ.** `ask >= bid`, ທັງສອງເປັນບວກ; `low <= bid <= high` (ປະມານ) ໃນຊ່ວງ session.
* **ສັນຍາລັກທີ່ບໍ່ຮູ້.** ຊື່ປອມຈະສະແດງ `ApiExceptionMT4`, ບໍ່ແມ່ນສົ່ງຄືນສູນແບບງຽບ.
* **ປະຕູ spread.** `spread_ok()` ສົ່ງຄືນ False ສຳລັບ `max_spread` ນ້ອຍຫຼາຍ ແລະ True ສຳລັບຄ່າທີ່ກວ້າງພໍ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ລາຄາຫຼາຍສັນຍາລັກ](quote_many.md)
* [ປະຫວັດລາຄາ (OHLC)](quote_history.md)
* [On Symbol Tick (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
