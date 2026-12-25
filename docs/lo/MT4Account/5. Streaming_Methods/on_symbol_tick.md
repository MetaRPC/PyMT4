# stream tick ຂອງ symbol

> stream async ສົດຂອງອັບເດດ tick (bid/ask) ສຳລັບ symbol ໜຶ່ງ ຫຼື ຫຼາຍຕົວ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.on_symbol_tick(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** async generator ທີ່ສົ່ງ tick ທຸກຄັ້ງທີ່ລາຄາຂອງ symbol ທີ່ສະໝັກຮັບປ່ຽນ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອຕອບສະໜອງຕໍ່ລາຄາແບບເວລາຈິງ ແທນການສຳຫຼວດ [quote](../3. Symbols_Quotes/quote.md).
* **ໃຊ້ເມື່ອໃດ.** ຍຸດທະສາດສົດ, ແຜງຄວບຄຸມ, ຕົວຕິດຕາມ spread/ລາຄາ. ຂັບມັນດ້ວຍ `cancellation_event` ສະເໝີ.

---

## 🎯 ຈຸດປະສົງ

* bid/ask ສົດຕໍ່ symbol
* ສະໝັກຮັບຫຼາຍ symbol ໃນ stream ດຽວ
* ຢຸດຢ່າງສະອາດຜ່ານ cancellation event

---

## ລາຍເຊັນ method

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbols` | `list[str]` | symbol ທີ່ຈະສະໝັກຮັບ. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຢຸດ stream. |

---

## ⬆️ ຂໍ້ມູນອອກ — async generator ຂອງ `OnSymbolTickData`

ແຕ່ລະລາຍການມີ `symbol_tick` (`OnSymbolMqlTickInfo`):

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `symbol` | `str` | symbol |
| `bid` / `ask` | `float` | bid / ask ປັດຈຸບັນ |
| `last` | `float` | ລາຄາຫຼ້າສຸດ (ຖ້າມີໃຫ້) |
| `volume` | `int` | ປະລິມານ tick |
| `time` / `time_utc` | `datetime` | ເວລາ tick (ເຊີບເວີ / UTC) |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ໃຊ້ດ້ວຍ `async for`.** ແຕ່ລະຮອບແມ່ນ tick ໜຶ່ງຂອງ symbol ໜຶ່ງທີ່ສະໝັກຮັບ — ກວດ `tick.symbol` ເພື່ອແຍກພວກມັນ.
* **ສົ່ງ `cancellation_event` ສະເໝີ** ແລະເອີ້ນ `.set()` ເພື່ອຢຸດຢ່າງສະອາດ, ບໍ່ດັ່ງນັ້ນ stream (ແລະວົງຈອນເຊື່ອມຕໍ່ໃໝ່) ຈະແລ່ນຕໍ່ — ເບິ່ງ [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **ເຊື່ອມຕໍ່ໃໝ່ອັດຕະໂນມັດ.** ການຕັດ gRPC ຊົ່ວຄາວຈະຖືກລອງໃໝ່ຢູ່ພາຍໃນ; `async for` ຂອງທ່ານຈະສົ່ງຕໍ່ຫຼັງເຊື່ອມຕໍ່ໃໝ່.
* **ບໍ່ມີ tick ເມື່ອຕະຫຼາດປິດ.** ໃນວັນເສົາ-ອາທິດ/ວັນພັກ stream ຍັງເປີດຢູ່ ແຕ່ບໍ່ສົ່ງຫຍັງ — ໃຊ້ timeout ເພື່ອບໍ່ໃຫ້ຄ້າງຕະຫຼອດ.
* **ສຳລັບລາຄາຄັ້ງດຽວ** ໃຊ້ [quote](../3. Symbols_Quotes/quote.md); ສຳລັບຫຼາຍຕົວພ້ອມກັນ ໃຊ້ [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ຮັບ N tick ແລ້ວຢຸດ

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) ເກັບລາຄາຫຼ້າສຸດຕໍ່ symbol

ຮັກສາ dict ພາບລວມສົດທີ່ອ່ານໄດ້ຈາກບ່ອນອື່ນ.

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # ແລ່ນຈົນກວ່າຜູ້ເອີ້ນຈະສົ່ງສັນຍານຢຸດ
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) ແຈ້ງເຕືອນເມື່ອລາຄາຮອດລະດັບ

ຢຸດ stream ທັນທີທີ່ຮອດເປົ້າໝາຍ.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} ຮອດ {target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ ຈຸດທີ່ຄວນລະວັງ

* **ບໍ່ຍົກເລີກ = ຮົ່ວໄຫຼຊັບພະຍາກອນ.** ຖ້າບໍ່ມີ `cancellation_event` ທີ່ທ່ານຕັ້ງ, stream ແລະວົງຈອນເຊື່ອມຕໍ່ໃໝ່ຈະແລ່ນຕະຫຼອດ.
* **ຄ້າງເມື່ອຕະຫຼາດງຽບ.** session ທີ່ປິດບໍ່ສົ່ງ tick — ຫໍ່ການໃຊ້ດ້ວຍ `asyncio.wait_for`/`asyncio.timeout`.
* **ວຽກຕໍ່ tick ຕ້ອງໄວ.** ການປະມວນຜົນໜັກໃນວົງຈອນຈະເຮັດໃຫ້ stream ຄ້າງ — ສົ່ງໄປຫາ queue/task.
* **ແຍກ symbol.** ເມື່ອມີຫຼາຍ symbol, ແຍກຕາມ `tick.symbol` ສະເໝີ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ຕະຫຼາດເປີດ.** ການສະໝັກຮັບ symbol ທີ່ມີສະພາບຄ່ອງຈະໄດ້ tick ພາຍໃນວິນາທີ; `ask >= bid`.
* **ຢຸດຢ່າງສະອາດ.** ຫຼັງ `cancellation_event.set()` ວົງ `async for` ຈະອອກໄວ ໂດຍບໍ່ປະ task ຄ້າງ.
* **ເສັ້ນທາງ timeout.** ເມື່ອຕະຫຼາດປິດ, `wait_for(..., timeout=5)` ຈະສົ່ງຄືນ/ຍົກ exception ແທນການຄ້າງ.

---

## 📚 ເບິ່ງເພີ່ມ

* [Quote](../3. Symbols_Quotes/quote.md)
* [stream ເຫດການເທຣດ](on_trade.md)
* [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ກັບໄປທີ່:** [method Streaming — ພາບລວມ](Streaming_Methods.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
