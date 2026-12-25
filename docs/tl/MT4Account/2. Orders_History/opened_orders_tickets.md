# Mga Ticket ng Bukas na Order

> Mga ticket number lang ng kasalukuyang bukas na order — ang pinakamurang paraan para i-poll kung "ano ang bukas ngayon".

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.opened_orders_tickets(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isang flat na listahan ng mga bukas na ticket number — walang presyo, walang profit, mga id lang.
* **Bakit mo ito kailangan.** Minimal na payload para sa high-frequency na check kung "may bukas ba / nagbago ba?".
* **Kailan gagamitin.** Mga polling loop. Kapag kailangan mo ang aktwal na detalye, tawagin ang [opened_orders](opened_orders.md).

---

## 🎯 Layunin

* Minimal na payload — mga ticket id lang
* Mura tawagin sa masikip na loop
* Ipares sa [opened_orders](opened_orders.md) para kunin ang detalye kapag may nagbago lang

---

## Lagda ng method

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload message:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // mga ticket ng bukas na order (market + pending)
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `OpenedOrdersTicketsData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `tickets` | `list[int]` | Mga ticket number ng lahat ng bukas na order (market + pending) |

---

## 🧩 Mga Tala at Tip

* **Iisang flat na listahan.** Hindi tulad ng streaming na [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (na pinaghihiwalay ang positions sa pending), nagbabalik ito ng iisang `tickets` list na sakop ang pareho.
* **Kaibigan mo ang set math.** I-convert sa `set` para i-diff laban sa nakaraang poll at makita kung ano ang nabuksan o nasara.
* **Kunin ang detalye kapag may pagbabago lang.** I-poll ito; kapag nagbago ang set, tawagin nang isang beses ang [opened_orders](opened_orders.md) para makuha ang bagong detalye — mas mura kaysa hilahin ang buong detalye sa bawat tick.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) May bukas ba?

Isang one-liner na check ng liveness/exposure.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) Tuklasin ang nabuksan / nasara sa pagitan ng mga poll

I-diff ang dalawang snapshot para tumugon kapag nagbago lang ang set ng mga bukas na order.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("nabuksan:", sorted(opened))
        if closed:
            print("nasara:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) Mag-poll nang mura, kunin ang detalye kapag may pagbabago

Hilahin lang ang buong detalye ng order kapag talagang nagbago ang ticket set.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # isang detalyadong tawag, kapag kailangan lang
        print(f"{len(details.order_infos)} bukas na order ngayon")
        return now, details
    return now, None
```

---

## ⚠️ Mga Dapat Iwasan

* **Mga id lang.** Walang presyo, SL/TP, o profit dito — huwag subukang gumawa ng risk decision mula sa tawag na ito lang.
* **Magkahalo ang market + pending.** Hindi sinasabi ng listahan kung aling ticket ang napuno kumpara sa resting; gamitin ang [opened_orders](opened_orders.md) para doon.
* **Walang laman kapag flat.** Walang bukas na order → walang lamang listahan ng `tickets`.

---

## 🧪 Mga Mungkahi sa Pagsubok

* **Flat na account.** Walang laman ang `tickets`.
* **Pagkatapos magbukas ng order.** Lumalabas ang bagong ticket sa `tickets` at tumutugma sa ticket na ibinalik ng [order_send](../4. Trading_Operations/order_send.md).
* **Diff logic.** Magbukas tapos magsara ng order sa dalawang poll at i-assert na iniulat ito ng change-detector nang isang beses bilang nabuksan, at isang beses bilang nasara.

---

## 📚 Tingnan din

* [Mga Bukas na Order](opened_orders.md)
* [History ng mga Order](orders_history.md)
* [On Opened Orders Tickets (stream)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **Bumalik sa:** [Mga Order at History — Pangkalahatang-ideya](Orders_History.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
