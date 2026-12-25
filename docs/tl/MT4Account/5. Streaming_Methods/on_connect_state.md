# Stream ng Estado ng Koneksyon

> Live async stream ng mga pagbabago sa connection state ng terminal.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.on_connect_state(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isang async generator na naglalabas ng connection state ng terminal — mga flag na connected/alive, server at account, kasama ang timestamp.
* **Bakit kailangan mo ito.** Para tumugon sa mga pagbabago ng connectivity (pagkaputol, pagbalik) para sa pagbabantay ng estado ng koneksyon at auto-recovery.
* **Kailan gagamitin.** Sa pagbabantay ng long-running bot. Patakbuhin ito gamit ang `cancellation_event`.

---

## 🎯 Layunin

* Mga flag na connected / alive para sa terminal session
* Konteksto ng server at account
* Mga timestamp ng event at anumang error message

---

## Lagda ng method

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // laktawan para sa kasalukuyang session
}
```

**Payload message:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // hal. "Connected"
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

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `terminal_ids` | list[str], opsyonal | Limitahan sa partikular na terminal id; laktawan para sa kasalukuyang session. |
| `cancellation_event` | asyncio.Event, opsyonal | I-set para ihinto ang stream. |

---

## ⬆️ Output — async generator ng `ConnectStateData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `state` | `str` | Label ng state (hal. `"Connected"`) |
| `is_connected` | `bool` | Nakakonekta ang session sa server |
| `is_alive` | `bool` | Buhay ang terminal |
| `api_is_alive` | `bool` | Buhay ang API layer |
| `server` | `str` | Pangalan ng server |
| `account` | `int` | Login ng account |
| `error_message` | `str` | Teksto ng error, kung mayroon |
| `timestamp` | `datetime` | Oras ng event |
| `id` | `str` | Id ng terminal/session |

---

## 🧩 Mga Tala at Tip

* **Ang `state` ay string**, hindi enum — ihambing sa mga label tulad ng `"Connected"`, o umasa sa mga boolean na `is_connected` / `is_alive`.
* **Tatlong liveness flag.** `is_connected` (sa broker), `is_alive` (terminal), `api_is_alive` (gateway) — sa normal na session, true ang tatlo.
* **Suriin ang `error_message`** kapag naging false ang isang flag — dala nito ang dahilan.
* **Gumagana anuman ang oras ng market** — iniuulat nito ang estado ng session, hindi ang mga presyo.
* **Laging magpasa ng `cancellation_event`** at i-`.set()` ito para huminto — tingnan ang [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Bantayan ang connection state

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} nakakonekta={ev.is_connected} buhay={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) Maghintay hanggang makakonekta

Mag-block hanggang mag-ulat ang session ng normal na state (may timeout).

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

### 3) Mag-alerto kapag naputol ang koneksyon

Patakbuhin ang callback sa sandaling maputol ang connectivity.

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

## ⚠️ Mga Dapat Iwasan

* **Ang `state` ay free-form na teksto.** Mas mainam ang mga boolean flag kaysa string matching kung maaari.
* **Walang cancellation = leak.** Huminto gamit ang `cancellation_event` na iyong i-`.set()`.
* **Madalang ang mga event.** Iniuulat ang state kapag may pagbabago/heartbeat — huwag umasa sa tuloy-tuloy na stream; gumamit ng timeout kapag naghihintay.

---

## 🧪 Mga Mungkahi sa Pag-test

* **Normal na session.** Maya-maya pagkatapos kumonekta, may event na `state == "Connected"` at true ang tatlong liveness flag.
* **`wait_connected`.** Nagbabalik ng True sa live demo session sa loob ng timeout.
* **Malinis na paghinto.** Tinatapos ng `cancellation_event.set()` ang loop nang walang naiiwang task.

---

## 📚 Tingnan din

* [Stream ng Trade Event](on_trade.md)
* [Stream ng Kita ng Bukas na Order](on_opened_orders_profit.md)
* [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Bumalik sa:** [Mga Streaming Method — Pangkalahatang-ideya](Streaming_Methods.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
