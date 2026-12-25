# ລາຄາຫຼາຍສັນຍາລັກ

> ລາຄາລ່າສຸດຂອງຫຼາຍສັນຍາລັກໃນການເອີ້ນຄັ້ງດຽວ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.quote_many(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ການອ່ານລາຄາແບບຊຸດ — ການເອີ້ນຄັ້ງດຽວສົ່ງຄືນ `QuoteData` ສຳລັບແຕ່ລະສັນຍາລັກທີ່ຮ້ອງຂໍ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ການເອີ້ນຄັ້ງດຽວສຳລັບກຸ່ມສັນຍາລັກ ແທນການເອີ້ນ [quote](quote.md) ແຍກ N ຄັ້ງ.
* **ໃຊ້ເມື່ອໃດ.** ແຜງສະແດງ, ຍຸດທະສາດຫຼາຍສັນຍາລັກ, ການສະແກນຄວາມສຳພັນ/spread.

---

## 🎯 ຈຸດປະສົງ

* ລາຄາຂອງລາຍຊື່ສັນຍາລັກພ້ອມກັນ
* ຈຳນວນການເອີ້ນໜ້ອຍກວ່າການວົນຮອບ [quote](quote.md)
* ຟິວຕໍ່ສັນຍາລັກຄືກັນກັບລາຄາດຽວ

---

## ລາຍເຊັນວິທີ

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // QuoteData ໜຶ່ງຕໍ່ສັນຍາລັກ
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbols` | `list[str]` | ຊື່ສັນຍາລັກ, ເຊັ່ນ `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime, ທາງເລືອກ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນຂອງການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `QuoteManyData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | ລາຄາໜຶ່ງຕໍ່ສັນຍາລັກທີ່ຮ້ອງຂໍ |

ແຕ່ລະ `QuoteData` ມີ `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` — ເບິ່ງ [quote](quote.md) ສຳລັບລາຍລະອຽດຟິວ.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ໃຊ້ວິທີນີ້ແທນການວົນຮອບ.** ສຳລັບຫຼາຍສັນຍາລັກ, `quote_many` ຄັ້ງດຽວດີກວ່າ `quote` N ຄັ້ງ — ຈຳນວນການເອີ້ນໜ້ອຍກວ່າ ແລະ ໄດ້ພາບຖ່າຍທີ່ສອດຄ່ອງ.
* **ຈັບຄູ່ຕາມ `symbol`, ບໍ່ແມ່ນຕຳແໜ່ງ.** ດັດຊະນີຜົນຕາມ `q.symbol` ແທນການສົມມຸດວ່າລຳດັບ response ກົງກັບລຳດັບ request.
* **ຮູບແບບດຽວກັບລາຄາດຽວ** — spread ແມ່ນ `ask − bid`, ເວລາແມ່ນ protobuf Timestamp.
* **ກຸ່ມໃຫຍ່.** ການຮ້ອງຂໍຫຼາຍສັນຍາລັກໃຊ້ໄດ້, ແຕ່ໃຫ້ລາຍຊື່ມີສະເພາະສິ່ງທີ່ທ່ານໃຊ້ຈິງ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ດຶງລາຄາກຸ່ມເປັນ dict

ດັດຊະນີຕາມສັນຍາລັກ ເພື່ອໃຫ້ການຄົ້ນຫາບໍ່ຂຶ້ນກັບລຳດັບ.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) ຈັດອັນດັບສັນຍາລັກຕາມ spread

ຫາວ່າເຄື່ອງມືໃດເຂົ້າຕະຫຼາດຖືກ/ແພງທີ່ສຸດໃນຕອນນີ້.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) ຣີເຟຣຊພາບຖ່າຍລາຍການຕິດຕາມ

ດຶງລາຍການຕິດຕາມທັງໝົດພ້ອມກັນສຳລັບການອັບເດດແຜງສະແດງ.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ຢ່າສົມມຸດລຳດັບ.** ແມັບຜົນຕາມ `q.symbol`; ລາຍການ response ອາດບໍ່ຕາມລຳດັບ request, ແລະ ສັນຍາລັກທີ່ບໍ່ຮູ້ອາດຖືກຂ້າມ.
* **ພາບຖ່າຍ, ບໍ່ແມ່ນ stream.** ສຳລັບການອັບເດດຕໍ່ເນື່ອງ ໃຊ້ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ກັບລາຍຊື່ສັນຍາລັກ.
* **Spread ຕ່າງກັນຕາມສັນຍາລັກ.** ປຽບທຽບເປັນ pips (ຜ່ານ [symbol_params_many](symbol_params_many.md)) ເມື່ອຈັດອັນດັບຂ້າມເຄື່ອງມືທີ່ມີຂະໜາດ pip ຕ່າງກັນ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ຄວາມຄົບ.** ການຮ້ອງຂໍ 3 ສັນຍາລັກທີ່ຖືກຕ້ອງ ສົ່ງຄືນສູງສຸດ 3 ລາຄາ; ແຕ່ລະ `symbol` ແມ່ນໜຶ່ງໃນສິ່ງທີ່ຮ້ອງຂໍ.
* **ບໍ່ຂຶ້ນກັບລຳດັບ.** ສ້າງ dict ແລະ ຢືນຢັນວ່າການຄົ້ນຫາຕາມຊື່ສຳເລັດ ໂດຍບໍ່ຂຶ້ນກັບລຳດັບ response.
* **ຄວາມສອດຄ່ອງກັບລາຄາດຽວ.** ລາຍການ `quote_many` ຂອງສັນຍາລັກກົງກັບການເອີ້ນ [quote](quote.md) ແຍກໃນເວລາດຽວກັນ (ພາຍໃນຄວາມຜັນຜວນຂອງ tick).

---

## 📚 ເບິ່ງເພີ່ມ

* [ລາຄາ](quote.md)
* [ປະຫວັດລາຄາ (OHLC)](quote_history.md)
* [On Symbol Tick (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **ກັບໄປຫາ:** [ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](Symbols_Quotes.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
