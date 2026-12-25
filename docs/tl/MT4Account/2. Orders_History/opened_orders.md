# Mga Bukas na Order

> Bawat kasalukuyang bukas na order (market **at** pending) na may buong detalye, ayon sa sort order na pipiliin mo.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.opened_orders(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Ang buong listahan ng live na mga order sa account — market positions at resting pending orders — bawat isa ay may presyo, SL/TP, profit, magic, at mga oras.
* **Bakit mo ito kailangan.** Para siyasatin, pamahalaan, o isara ang kasalukuyang exposure.
* **Kailan gagamitin.** Kapag kailangan mo ng detalye ng order. Kung ticket number lang ang kailangan, gamitin ang [opened_orders_tickets](opened_orders_tickets.md) (mas mura).

---

## 🎯 Layunin

* Lahat ng bukas na market at pending order sa iisang tawag
* Buong detalye bawat order (presyo, SL/TP, profit, swap, magic)
* Piliin ang sort order
* I-filter sa code mo ayon sa symbol / magic / side

---

## Lagda ng method

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload message:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | Sort order; default `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `OpenedOrdersData`

`order_infos` — isang listahan ng `OpenedOrderInfo`:

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ng order |
| `symbol` | `str` | Symbol |
| `order_type` | `OpenedOrderType` (`int`) | Operation (`OO_OP_*`) |
| `lots` | `float` | Volume |
| `open_price` | `float` | Presyo ng open / pending |
| `stop_loss` / `take_profit` | `float` | Presyo ng SL / TP (0 kung hindi nakatakda) |
| `profit` | `float` | Kasalukuyang floating profit |
| `swap` / `commision` | `float` | Swap / commission (tandaan ang proto spelling na `commision`) |
| `magic_number` | `int` | Expert/magic id |
| `comment` | `str` | Comment ng order |
| `open_time` / `_utc` | `datetime` | Oras ng pagbukas (server / UTC) |
| `expiration_time` / `_utc` | `datetime` | Expiration ng pending order |

---

## 🧱 Mga kaugnay na enum (mula sa proto)

### `EnumOpenedOrderSortType` — input `sort_mode`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | Ayon sa open time, pataas |
| `SORT_BY_OPEN_TIME_DESC` | 1 | Ayon sa open time, pababa |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | Ayon sa ticket id, pataas |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | Ayon sa ticket id, pababa |

### `OpenedOrderType` — field `order_type`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | Market buy |
| `OO_OP_SELL` | 1 | Market sell |
| `OO_OP_BUYLIMIT` | 2 | Buy limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | Sell limit (pending) |
| `OO_OP_BUYSTOP` | 4 | Buy stop (pending) |
| `OO_OP_SELLSTOP` | 5 | Sell stop (pending) |
| `OO_OP_BALANCE` | 6 | Balance record (hindi ma-trade) |
| `OO_OP_CREDIT` | 7 | Credit record (hindi ma-trade) |

> Sa Python, i-access ang mga value sa pamamagitan ng `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 Mga Tala at Tip

* **Market at pending sa iisang listahan.** Pinaghihiwalay sila ng `order_type`: ang `OO_OP_BUY`/`OO_OP_SELL` ay napunong market orders; ang mga variant na `*LIMIT`/`*STOP` ay resting pending orders.
* **Buy laban sa sell side.** Buy side = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; ang mga odd value (1,3,5) ang sell side.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** ay mga bookkeeping record, hindi mga order na ma-trade — laktawan sila kapag sinusuma ang exposure.
* **Floating ang `profit`** at hindi kasama ang `swap`/`commision`; idagdag sila para sa tunay na carry cost.
* **Proto spelling:** ang commission field ay `commision` (iisang s) — gamitin ito nang ganoon.
* **Mas magaan na alternatibo:** ang [opened_orders_tickets](opened_orders_tickets.md) ay nagbabalik lang ng mga ticket number para sa mabilis na polling.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Talahanayan ng mga bukas na order

Mag-print ng nababasang snapshot ng lahat ng kasalukuyang bukas.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'Symbol':<8} {'Uri':<10} {'Lots':>6} {'Presyo':>10} {'Profit':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"kabuuang floating: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) Mga order lang ng bot ko

I-filter ayon sa `magic_number` para ihiwalay ang mga order na binuksan ng isang strategy.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} order, net {floating:+.2f}")
    return mine
```

### 3) Net exposure bawat symbol

Pagsama-samahin ang signed lots bawat symbol para makita ang tunay mong directional exposure (market orders lang).

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "long" if lots > 0 else "short" if lots < 0 else "flat"
        print(f"{sym:<8} {lots:+.2f} lots ({side})")
    return dict(net)
```

---

## ⚠️ Mga Dapat Iwasan

* **Wala pang profit ang mga pending order.** Hindi pa napupuno ang `*LIMIT`/`*STOP` order — ang `profit` nito ay 0; huwag itong bilangin bilang exposure.
* **Laktawan ang mga balance/credit row.** Lumalabas dito ang `OO_OP_BALANCE` / `OO_OP_CREDIT` pero hindi sila trade — ibukod sila sa lot/exposure math.
* **Ang SL/TP na 0 ay nangangahulugang "hindi nakatakda"**, hindi presyong zero.
* **Snapshot.** Ipinapakita ng listahan ang sandali ng tawag; gamitin ang [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) para tumugon sa mga pagbabago nang live.

---

## 🧪 Mga Mungkahi sa Pagsubok

* **Flat na account.** Walang laman ang `order_infos`; nagpi-print ang talahanayan ng zero total nang walang error.
* **May bukas na market order.** Lumalabas ang bagong ticket na may `order_type == OO_OP_BUY`/`OO_OP_SELL` at makatwirang `open_price`.
* **Magic filter.** Magbukas ng dalawang order na magkaiba ang magic at i-assert na ang `my_orders()` ay nagbabalik lang ng tumutugma.

---

## 📚 Tingnan din

* [Mga Ticket ng Bukas na Order](opened_orders_tickets.md)
* [History ng mga Order](orders_history.md)
* [Magpadala ng order](../4. Trading_Operations/order_send.md)

* **Bumalik sa:** [Mga Order at History — Pangkalahatang-ideya](Orders_History.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
