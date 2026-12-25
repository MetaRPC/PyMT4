# Stream ng Ticket ng Bukas na Order

> Periodic stream ng live open ticket lists — mga position at pending order.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.on_opened_orders_tickets(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Magaan na heartbeat: bawat `pull_interval_milliseconds` ay inilalabas nito ang kasalukuyang lists ng ticket ng open position at pending order.
* **Bakit kailangan mo ito.** Murang monitoring ng "ano ang bukas ngayon?" nang hindi kinukuha ang buong detalye ng order.
* **Kailan gagamitin.** Pag-detect ng pagbabago at liveness. Para sa buong detalye, kunin ang [opened_orders](../2. Orders_History/opened_orders.md) kapag may nagbago.

---

## 🎯 Layunin

* Hiwalay na ticket lists ng position at pending
* Interval ng sampling sa panig ng server
* Minimal na payload para sa mga monitoring loop

---

## Lagda ng method

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Payload message:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | Gaano kadalas sine-sample ng server ang ticket lists. Default 500. |
| `cancellation_event` | asyncio.Event, opsyonal | I-set para ihinto ang stream. |

---

## ⬆️ Output — async generator ng `OnOpenedOrdersTicketsData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | Mga ticket ng open position (market order) |
| `pending_order_tickets` | `list[int]` | Mga ticket ng pending order |
| `server_time` / `server_time_utc` | `datetime` | Oras ng sample (server / UTC) |

---

## 🧩 Mga Tala at Tip

* **Hiwalay dito ang positions at pendings** — hindi tulad ng one-shot na [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md), na nagbabalik ng iisang flat list.
* **I-tune ang `pull_interval_milliseconds`.** Responsive ang 500 ms; taasan ito (hal. 2000) para mabawasan ang dalas ng update para sa mabagal na strategy.
* **Kunin ang detalye kapag may pagbabago.** Kapag nagbago ang ticket set, tawagin nang isang beses ang [opened_orders](../2. Orders_History/opened_orders.md) — huwag i-stream ang buong detalye.
* **Laging magpasa ng `cancellation_event`** at i-`.set()` ito para huminto — tingnan ang [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Gumagana ang heartbeat na ito kahit closed ang market** (sine-sample nito ang kasalukuyang state, hindi ang ticks).

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Heartbeat ng mga open ticket

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"positions={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) Tuklasin ang nabuksan / naisarang positions

Ihambing ang magkakasunod na sample at kumilos lamang kapag may pagbabago.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("nabuksan:", now - prev, "naisara:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) Tumugon kapag lumitaw ang pending order

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ Mga Dapat Iwasan

* **Mga id lamang.** Walang presyo/kita rito — kunin ang [opened_orders](../2. Orders_History/opened_orders.md) para sa detalye.
* **Walang cancellation = leak.** Huminto gamit ang `cancellation_event` na iyong i-`.set()`.
* **Trade-off ng interval.** Masyadong maliit na `pull_interval_milliseconds` ay madalas mag-update; masyadong malaki ay mabagal — i-tune ayon sa pangangailangan mo.

---

## 🧪 Mga Mungkahi sa Pag-test

* **May umiiral na mga order.** Kapag may open orders, tumutugma ang `position_tickets` sa one-shot na [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md).
* **Pag-detect ng pagbabago.** Magbukas tapos magsara ng order at i-assert na iniulat ng diff ang pagbukas nang isang beses, at ang pagsara nang isang beses.
* **Malinis na paghinto.** Tinatapos ng `cancellation_event.set()` ang loop nang walang naiiwang task.

---

## 📚 Tingnan din

* [Mga Ticket ng Bukas na Order](../2. Orders_History/opened_orders_tickets.md)
* [Stream ng Kita ng Bukas na Order](on_opened_orders_profit.md)
* [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Bumalik sa:** [Mga Streaming Method — Pangkalahatang-ideya](Streaming_Methods.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
