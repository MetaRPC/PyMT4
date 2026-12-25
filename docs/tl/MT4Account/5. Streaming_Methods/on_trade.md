# Stream ng Trade Event

> Live async stream ng trade events — mga order na nabuksan, na-update at naalis.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.on_trade(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isang async generator na tumatakbo tuwing nagbabago ang lifecycle ng order — bago, binago, isinara/inalis.
* **Bakit kailangan mo ito.** Para agad tumugon sa aktibidad ng order (mga monitor, copy bot, dashboard) sa halip na mag-poll.
* **Kailan gagamitin.** Anumang event-driven logic sa paligid ng mga order. Patakbuhin ito gamit ang `cancellation_event`.

---

## 🎯 Layunin

* Mga event ng bagong / na-update / naalis na order
* Uri ng operation bawat order (`SUB_OP_*`)
* Uri ng grupo ng event (profit vs update)
* Snapshot ng account kasabay ng bawat event

---

## Lagda ng method

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OnTradeRequest {}
```

**Payload message:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // bawat isa ay may previous / current
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, opsyonal | I-set para ihinto ang stream. |

---

## ⬆️ Output — async generator ng `OnTradeData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Grupo ng event (profit vs update) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | Bagong nabuksan/nailagay na mga order |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | Mga nabagong order (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | Mga isinara / binurang order |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | Mga order na lumipat sa history |

Bawat `OnTradeOrderInfo` ay may `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit`, at `type` (`SUB_ORDER_OPERATION_TYPE`).

---

## 🧱 Mga kaugnay na enum (mula sa proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — field na `type`

| Constant | Halaga | Kahulugan |
|----------|-------|---------|
| `OrderProfit` | 0 | Grupo ng profit-update |
| `OrderUpdate` | 1 | Pagbabago sa lifecycle ng order |

### `SUB_ORDER_OPERATION_TYPE` — `type` ng order

| Constant | Halaga | Kahulugan |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | Market buy |
| `SUB_OP_SELL` | 1 | Market sell |
| `SUB_OP_BUYLIMIT` | 2 | Buy limit |
| `SUB_OP_SELLLIMIT` | 3 | Sell limit |
| `SUB_OP_BUYSTOP` | 4 | Buy stop |
| `SUB_OP_SELLSTOP` | 5 | Sell stop |

> I-access sa pamamagitan ng `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` at
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 Mga Tala at Tip

* **Apat na bucket bawat event.** Hinahati ng `event_data` ang mga pagbabago sa `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` — i-iterate ang mga kailangan mo.
* **May before/after ang mga update.** Bawat item sa `updated_orders` ay may `.previous` at `.current` (parehong `OnTradeOrderInfo`) — ihambing sila para makita kung ano talaga ang nagbago (hal. SL/TP).
* **Iba ang order operation enum sa trading.** Gumagamit ang streaming ng `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`), hindi ng `OC_OP_*` na ginagamit ng [order_send](../4. Trading_Operations/order_send.md) — parehong operations, magkaibang enum.
* **Laging magpasa ng `cancellation_event`** at i-`.set()` ito para huminto — tingnan ang [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Walang event kung walang aktibidad.** Kung walang nagte-trade, walang lumalabas — gumamit ng timeout kapag inaasahan mong tahimik.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) I-log ang mga bagong order

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[BAGO] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) Bantayan ang mga pagbabago sa SL/TP

Gamitin ang pares na `previous`/`current` para iulat kung ano talaga ang gumalaw.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[BINAGO] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) Patakbuhin ang callback sa anumang pagsasara

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ Mga Dapat Iwasan

* **Maling enum.** Ang order operations dito ay `SUB_OP_*`, hindi `OC_OP_*` — ang paghahalo nila ay tahimik na hindi magtutugma.
* **Walang cancellation = leak.** Laging ihinto ang stream gamit ang `cancellation_event` na iyong i-`.set()`.
* **Tahimik na panahon.** Walang trading activity → walang events; huwag mag-block magpakailanman, gumamit ng timeout.
* **Kailangan ng before/after ang mga update.** Ihambing ang `previous` vs `current` sa halip na ipagpalagay kung ano ang nagbago.

---

## 🧪 Mga Mungkahi sa Pag-test

* **Bukas ang market.** Magbukas tapos magsara ng 0.01 order habang naka-subscribe — makikita mo ito sa `new_orders` tapos sa `removed_orders`.
* **Pagbabago.** Baguhin ang SL ng order at i-assert na lumabas ito sa `updated_orders` na magkaiba ang `previous`/`current`.
* **Malinis na paghinto.** Tinatapos ng `cancellation_event.set()` ang `async for` nang walang naiiwang task.

---

## 📚 Tingnan din

* [Stream ng Symbol Tick](on_symbol_tick.md)
* [Stream ng Kita ng Bukas na Order](on_opened_orders_profit.md)
* [Pagpapadala ng Order](../4. Trading_Operations/order_send.md)
* [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Bumalik sa:** [Mga Streaming Method — Pangkalahatang-ideya](Streaming_Methods.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
