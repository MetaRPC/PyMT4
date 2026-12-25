# ស្ទ្រីមស្ថានភាពការភ្ជាប់

> ស្ទ្រីម async ផ្ទាល់នៃការផ្លាស់ប្តូរស្ថានភាពការភ្ជាប់របស់ terminal។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.on_connect_state(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.Connection`
* **RPC៖** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload៖** `ConnectStateData`

## 💬 ចំណុចសំខាន់

* **វាជាអ្វី។** async generator ដែលផ្តល់ស្ថានភាពការភ្ជាប់របស់ terminal — ទង់ភ្ជាប់/រស់, ម៉ាស៊ីនមេ និងគណនី ព្រមទាំងត្រាពេលវេលា។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីឆ្លើយតបនឹងការផ្លាស់ប្តូរការភ្ជាប់ (ដាច់, ស្តារឡើងវិញ) សម្រាប់ការត្រួតពិនិត្យសុខភាព និងការស្តារស្វ័យប្រវត្តិ។
* **ពេលណាត្រូវប្រើ។** ការត្រួតពិនិត្យ bot ដែលដំណើរការយូរ។ គ្រប់គ្រងវាដោយ `cancellation_event`។

---

## 🎯 គោលបំណង

* ទង់ភ្ជាប់ / រស់ សម្រាប់ session របស់ terminal
* បរិបទម៉ាស៊ីនមេ និងគណនី
* ត្រាពេលវេលាព្រឹត្តិការណ៍ និងសារកំហុសណាមួយ

---

## ទម្រង់ហៅ Method

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារសំណើ៖**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // រំលងសម្រាប់ session បច្ចុប្បន្ន
}
```

**សារ Payload៖**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // ឧ. "Connected"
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

## 🔽 ធាតុចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `terminal_ids` | list[str], ស្រេចចិត្ត | កំណត់តែ id របស់ terminal ជាក់លាក់; រំលងសម្រាប់ session បច្ចុប្បន្ន។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបញ្ឈប់ stream។ |

---

## ⬆️ ធាតុចេញ — async generator នៃ `ConnectStateData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `state` | `str` | ស្លាកស្ថានភាព (ឧ. `"Connected"`) |
| `is_connected` | `bool` | session បានភ្ជាប់ទៅម៉ាស៊ីនមេ |
| `is_alive` | `bool` | terminal នៅរស់ |
| `api_is_alive` | `bool` | ស្រទាប់ API នៅរស់ |
| `server` | `str` | ឈ្មោះម៉ាស៊ីនមេ |
| `account` | `int` | លេខចូលគណនី |
| `error_message` | `str` | អត្ថបទកំហុស ប្រសិនបើមាន |
| `timestamp` | `datetime` | ពេលវេលាព្រឹត្តិការណ៍ |
| `id` | `str` | id របស់ terminal/session |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **`state` ជាខ្សែអក្សរ** មិនមែន enum — ប្រៀបធៀបជាមួយស្លាកដូច `"Connected"` ឬពឹងលើ boolean `is_connected` / `is_alive`។
* **ទង់ភាពរស់បី។** `is_connected` (ទៅ broker), `is_alive` (terminal), `api_is_alive` (gateway) — session ដែលមានសុខភាពល្អមានទាំងបីជា true។
* **ពិនិត្យ `error_message`** ពេលទង់ណាមួយប្តូរទៅ false — វាផ្ទុកមូលហេតុ។
* **ដំណើរការដោយមិនគិតម៉ោងទីផ្សារ** — វារាយការណ៍សុខភាព session មិនមែនតម្លៃ។
* **តែងតែបញ្ជូន `cancellation_event`** ហើយហៅ `.set()` ដើម្បីបញ្ឈប់ — មើល [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) តាមដានស្ថានភាពការភ្ជាប់

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} ភ្ជាប់={ev.is_connected} រស់={ev.is_alive} "
                  f"ម៉ាស៊ីនមេ={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) រង់ចាំរហូតដល់ភ្ជាប់

រាំងរហូតដល់ session រាយការណ៍ស្ថានភាពមានសុខភាពល្អ (ជាមួយ timeout)។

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

### 3) ជូនដំណឹងពេលផ្តាច់

ហៅ callback ភ្លាមៗពេលការភ្ជាប់ដាច់។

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

## ⚠️ ចំណុចគ្រោះថ្នាក់

* **`state` ជាអត្ថបទសេរី។** ចូលចិត្តទង់ boolean ជាងការផ្គូផ្គងខ្សែអក្សរ នៅពេលអាចធ្វើបាន។
* **គ្មានការលុបចោល = លេចធ្លាយ។** បញ្ឈប់ដោយ `cancellation_event` ដែលអ្នកហៅ `.set()`។
* **ព្រឹត្តិការណ៍កម្រ។** ស្ថានភាពត្រូវបានរាយការណ៍ពេលផ្លាស់ប្តូរ/heartbeat — កុំរំពឹង stream ជាប់លាប់; ប្រើ timeout ពេលរង់ចាំ។

---

## 🧪 ការណែនាំសាកល្បង

* **session មានសុខភាពល្អ។** បន្ទាប់ពីភ្ជាប់បន្តិច ព្រឹត្តិការណ៍មាន `state == "Connected"` ជាមួយទង់ភាពរស់ទាំងបីជា true។
* **`wait_connected`។** ត្រឡប់ True លើ session demo ផ្ទាល់ក្នុងរយៈពេល timeout។
* **បញ្ឈប់ស្អាត។** `cancellation_event.set()` បញ្ចប់រង្វិលជុំដោយមិនទុក task លេចធ្លាយ។

---

## 📚 មើលផងដែរ

* [ស្ទ្រីមព្រឹត្តិការណ៍ជួញដូរ](on_trade.md)
* [ស្ទ្រីមចំណេញនៃ Order ដែលបើក](on_opened_orders_profit.md)
* [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ត្រឡប់ទៅ៖** [Method ស្ទ្រីម — ទិដ្ឋភាពទូទៅ](Streaming_Methods.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
