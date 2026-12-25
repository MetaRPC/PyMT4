# stream ສະຖານະການເຊື່ອມຕໍ່

> stream async ສົດຂອງການປ່ຽນແປງສະຖານະການເຊື່ອມຕໍ່ຂອງ terminal.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.on_connect_state(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** async generator ທີ່ສົ່ງສະຖານະການເຊື່ອມຕໍ່ຂອງ terminal — ທຸງເຊື່ອມຕໍ່/ຍັງເຮັດວຽກ, ເຊີບເວີ ແລະບັນຊີ, ພ້ອມເວລາ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອຕອບສະໜອງຕໍ່ການປ່ຽນແປງການເຊື່ອມຕໍ່ (ຫຼຸດລົງ, ຟື້ນຄືນ) ສຳລັບການຕິດຕາມສຸຂະພາບ ແລະການຟື້ນຕົວອັດຕະໂນມັດ.
* **ໃຊ້ເມື່ອໃດ.** ຕິດຕາມ bot ທີ່ແລ່ນເປັນເວລາຍາວ. ຂັບມັນດ້ວຍ `cancellation_event`.

---

## 🎯 ຈຸດປະສົງ

* ທຸງເຊື່ອມຕໍ່ / ຍັງເຮັດວຽກຂອງ session terminal
* ບໍລິບົດເຊີບເວີ ແລະບັນຊີ
* ເວລາຂອງເຫດການ ແລະຂໍ້ຄວາມຜິດພາດໃດກໍຕາມ

---

## ລາຍເຊັນ method

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // ຂ້າມສຳລັບ session ປັດຈຸບັນ
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // ເຊັ່ນ "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `terminal_ids` | list[str], ທາງເລືອກ | ຈຳກັດສະເພາະ id ຂອງ terminal; ຂ້າມສຳລັບ session ປັດຈຸບັນ. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຢຸດ stream. |

---

## ⬆️ ຂໍ້ມູນອອກ — async generator ຂອງ `ConnectStateData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `state` | `str` | ປ້າຍສະຖານະ (ເຊັ່ນ `"Connected"`) |
| `is_connected` | `bool` | session ເຊື່ອມຕໍ່ກັບເຊີບເວີແລ້ວ |
| `is_alive` | `bool` | terminal ຍັງເຮັດວຽກ |
| `api_is_alive` | `bool` | ຊັ້ນ API ຍັງເຮັດວຽກ |
| `server` | `str` | ຊື່ເຊີບເວີ |
| `account` | `int` | ເລກເຂົ້າສູ່ບັນຊີ |
| `error_message` | `str` | ຂໍ້ຄວາມຜິດພາດ ຖ້າມີ |
| `timestamp` | `datetime` | ເວລາຂອງເຫດການ |
| `id` | `str` | id ຂອງ terminal/session |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **`state` ເປັນ string**, ບໍ່ແມ່ນ enum — ປຽບກັບປ້າຍເຊັ່ນ `"Connected"`, ຫຼື ໃຊ້ຄ່າ boolean `is_connected` / `is_alive`.
* **ມີທຸງສະຖານະສາມອັນ.** `is_connected` (ກັບນາຍໜ້າ), `is_alive` (terminal), `api_is_alive` (gateway) — session ທີ່ສົມບູນຈະມີທັງສາມເປັນ true.
* **ກວດ `error_message`** ເມື່ອທຸງປ່ຽນເປັນ false — ມັນບອກເຫດຜົນ.
* **ໃຊ້ໄດ້ໂດຍບໍ່ຂຶ້ນກັບເວລາຕະຫຼາດ** — ມັນລາຍງານສຸຂະພາບຂອງ session, ບໍ່ແມ່ນລາຄາ.
* **ສົ່ງ `cancellation_event` ສະເໝີ** ແລະເອີ້ນ `.set()` ເພື່ອຢຸດ — ເບິ່ງ [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ຕິດຕາມສະຖານະການເຊື່ອມຕໍ່

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} ເຊື່ອມຕໍ່={ev.is_connected} ຍັງເຮັດວຽກ={ev.is_alive} "
                  f"ເຊີບເວີ={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) ລໍຖ້າຈົນກວ່າຈະເຊື່ອມຕໍ່

ບລັອກຈົນກວ່າ session ຈະລາຍງານສະຖານະທີ່ສົມບູນ (ພ້ອມ timeout).

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) ແຈ້ງເຕືອນເມື່ອຕັດການເຊື່ອມຕໍ່

ເອີ້ນ callback ທັນທີທີ່ການເຊື່ອມຕໍ່ຫຼຸດລົງ.

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ ຈຸດທີ່ຄວນລະວັງ

* **`state` ເປັນຂໍ້ຄວາມອິດສະຫຼະ.** ໃຊ້ທຸງ boolean ແທນການຈັບຄູ່ string ເມື່ອເຮັດໄດ້.
* **ບໍ່ຍົກເລີກ = ຮົ່ວໄຫຼຊັບພະຍາກອນ.** ຢຸດດ້ວຍ `cancellation_event` ທີ່ທ່ານເອີ້ນ `.set()`.
* **ເຫດການມາຫ່າງ.** ສະຖານະຖືກລາຍງານເມື່ອປ່ຽນ/heartbeat — ຢ່າຄາດຫວັງ stream ທີ່ສະໝ່ຳສະເໝີ; ໃຊ້ timeout ເມື່ອລໍຖ້າ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **session ສົມບູນ.** ຫຼັງເຊື່ອມຕໍ່ບໍ່ດົນ, ເຫດການຈະມີ `state == "Connected"` ພ້ອມທຸງສະຖານະທັງສາມເປັນ true.
* **`wait_connected`.** ສົ່ງຄືນ True ໃນ session ສາທິດທີ່ເຊື່ອມຕໍ່ຢູ່ ພາຍໃນ timeout.
* **ຢຸດຢ່າງສະອາດ.** `cancellation_event.set()` ຈົບວົງຈອນໂດຍບໍ່ປະ task ຄ້າງ.

---

## 📚 ເບິ່ງເພີ່ມ

* [stream ເຫດການເທຣດ](on_trade.md)
* [stream ກຳໄລ order ທີ່ເປີດຢູ່](on_opened_orders_profit.md)
* [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ກັບໄປທີ່:** [method Streaming — ພາບລວມ](Streaming_Methods.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
