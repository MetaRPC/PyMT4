# Stream ng Kita ng Bukas na Order

> Live P/L ticker para sa mga open order, inilalabas ayon sa timer — plus snapshot ng account.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.on_opened_orders_profit(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Bawat `timer_period_milliseconds` ay inilalabas nito ang kasalukuyang floating P/L ng bawat open order.
* **Bakit kailangan mo ito.** Real-time floating P/L nang walang polling — mga risk dashboard, trailing/exit logic.
* **Kailan gagamitin.** Live P/L monitoring at automation ng profit target. Patakbuhin ito gamit ang `cancellation_event`.

---

## 🎯 Layunin

* Live na kita bawat order
* Kontrol sa interval ng paglabas
* Snapshot ng account kasabay ng bawat update

---

## Lagda ng method

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Payload message:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | Gaano kadalas inilalabas ang mga update. Default 1000. |
| `cancellation_event` | asyncio.Event, opsyonal | I-set para ihinto ang stream. |

---

## ⬆️ Output — async generator ng `OnOpenedOrdersProfitData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Grupo ng event |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | Mga open order na may live P/L |

Bawat `OnOpenedOrdersProfitOrderInfo` ay may `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit`, at `type` (`SUB_ORDER_OPERATION_TYPE`).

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 Mga Tala at Tip

* **Ang profit field ay `order_profit`** (hindi `profit`) sa mga item na ito.
* **Pinapatakbo ng timer.** Dumarating ang mga update ayon sa `timer_period_milliseconds`, hiwalay sa ticks — kaya nakakakuha ka ng P/L updates kahit sa pagitan ng pagbabago ng presyo.
* **Parehong operation enum gaya ng [on_trade](on_trade.md).** Ang `type` ng order ay `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`).
* **Gumagana sa closed market** (muling tinataya nito ang kasalukuyang mga order ayon sa timer), bagaman hindi gagalaw ang P/L kung walang pagbabago sa presyo.
* **Laging magpasa ng `cancellation_event`** at i-`.set()` ito para huminto — tingnan ang [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Live P/L bawat order

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) Mag-alerto sa kabuuang floating loss

Huminto at mag-alerto kapag lumampas sa limit ang aggregate floating P/L.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"floating: {total:+.2f}")
        if total <= max_loss:
            print(f"[ALERT] floating {total:.2f} <= {max_loss} — bawasan ang risk!")
            cancel.set()
            break
```

### 3) Isara ang order kapag umabot sa profit target

Bantayan ang stream at isara ang ticket kapag umabot na ang kita nito sa target.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} umabot sa {target:.2f} -> naisara")
                cancel.set()
                return
```

---

## ⚠️ Mga Dapat Iwasan

* **Ang field ay `order_profit`.** Hindi `profit` — karaniwang `AttributeError`.
* **Walang cancellation = leak.** Huminto gamit ang `cancellation_event` na iyong i-`.set()`.
* **Pagkilos sa loob ng loop.** Ayos lang ang pagsasara/pagbabago mula sa loob ng stream, pero panatilihing magaan ang trabaho bawat tick.
* **Flat na account.** Kapag walang bukas, walang laman ang `opened_orders_with_profit_updated`.

---

## 🧪 Mga Mungkahi sa Pag-test

* **May mga open order.** Inililista ng bawat update ang iyong mga open ticket; gumagalaw ang `order_profit` kasabay ng presyo.
* **Kabuuan.** Ang suma ng `order_profit` ay halos tumutugma sa `equity − balance` mula sa [account_summary](../1. Account_Information/account_summary.md).
* **Malinis na paghinto.** Tinatapos ng `cancellation_event.set()` ang loop nang walang naiiwang task.

---

## 📚 Tingnan din

* [Stream ng Ticket ng Bukas na Order](on_opened_orders_tickets.md)
* [Stream ng Trade Event](on_trade.md)
* [Buod ng Account](../1. Account_Information/account_summary.md)
* [Pamamahala ng gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Bumalik sa:** [Mga Streaming Method — Pangkalahatang-ideya](Streaming_Methods.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
