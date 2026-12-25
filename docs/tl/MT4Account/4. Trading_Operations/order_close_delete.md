# Isara / burahin ang order

> Isara ang market order (buo o bahagi) o burahin ang pending order — iisang tawag para sa dalawa.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.order_close_delete(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isinasara ang na-fill na market order (buo o bahagi) o inaalis ang nakahimpil na pending order — pinipili ng server ang tamang aksyon ayon sa uri ng order.
* **Bakit kailangan mo ito.** Para lumabas sa position, kumuha ng partial profit, o kanselahin ang pending.
* **Kailan gagamitin.** Pagkuha ng kita/pagkalugi, scaling out, o paglilinis. Binabalot ito ng `close` / `close_all` / `cancel_pendings` ng MT4Sugar.

---

## 🎯 Layunin

* Isara nang buo ang market order
* Bahagyang isara ang market order (ipasa ang `lots`)
* Burahin ang pending order
* Alamin kung aling aksyon ang nangyari sa pamamagitan ng `mode`

---

## Lagda ng method

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // volume ng partial close; laktawan para sa buo
  double closing_price = 3;   // presyo ng pagsasara ng market (opsyonal)
  int32 slippage = 4;
}
```

**Payload message:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // kung aling aksyon ang nangyari
  string history_order_comment = 2;
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket na isasara o buburahin. |
| `lots` | float, opsyonal | Lots na isasara (partial); laktawan para isara nang buo. |
| `closing_price` | float, opsyonal | Closing price para sa market order. |
| `slippage` | int, opsyonal | Pinakamataas na slippage sa points. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `OrderCloseDeleteData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | Kung naisara ang market order o nabura ang pending |
| `history_order_comment` | `str` | Resultang history/close comment |

---

## 🧱 Kaugnay na enum (mula sa proto)

### `OrderCloseDeleteMode` — field `mode`

| Constant | Halaga | Kahulugan |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Naisara ang market order |
| `OCD_PENDING_ORDER` | 1 | Nabura ang pending order |

> I-access sa pamamagitan ng `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`.

---

## 🧩 Mga tala at tip

* **Iisang tawag, dalawang aksyon.** Hindi mo pinipili ang isara-vs-burahin — ginagawa ito ng server batay sa uri ng order at iniuulat ito sa `mode`.
* **Partial close.** Magpasa ng `lots` na mas maliit kaysa volume ng order; mananatiling bukas ang natira bilang hiwalay na ticket.
* **Hindi pinapansin ng pagbura ng pending ang `lots`.** Para sa pending order, inaalis ang buong order.
* **Dapat bukas ang market** para isara ang market order — ang weekend/saradong market ay nagpapalabas ng `ERR_MARKET_CLOSED` (132).
* **Maramihang paglabas.** Para isara ang maraming order, gamitin ang `close_all` / `cancel_pendings` ng MT4Sugar sa halip na mano-manong i-loop ito.

---

## 🔗 Mga halimbawa ng paggamit

### 1) Isara nang buo ang order

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "naisara ang market" if res.mode == 0 else "nabura ang pending"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) Partial close (scale out)

Isara ang kalahati ng position, at hayaang tumakbo ang natira.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: naisara ang {half} lot, naiwang bukas ang natira")
```

### 3) Isara ang lahat sa isang symbol

Kunin ang mga bukas na order, tapos isara ang bawat tumutugmang ticket.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"naisara #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} nabigo: {e}")
```

---

## ⚠️ Mga dapat iwasan

* **Sarado ang market.** Ang pagsasara ng market order kapag sarado ang session ay nagpapalabas ng `ERR_MARKET_CLOSED` (132) — karaniwang mabubura pa rin ang pending.
* **Mga limitasyon ng partial close.** Dapat sumunod ang `lots` sa volume step ng symbol at dapat ≤ ang volume ng order.
* **Exception, hindi code.** Kapag nabigo, nagpapalabas ito ng `ApiExceptionMT4`; balutin sa `try/except`.
* **Naisara na.** Ang pagsasara ng ticket na wala na ay nagpapalabas ng exception — tiisin ito sa mga cleanup loop.

---

## 🧪 Mga mungkahi sa pag-test

* **Round-trip (bukas ang market).** [order_send](order_send.md) tapos `order_close_delete` → `mode == OCD_MARKET_ORDER`; aalis ang ticket sa [opened_orders](../2. Orders_History/opened_orders.md).
* **Pagbura ng pending.** Maglagay ng pending order at burahin ito → `mode == OCD_PENDING_ORDER`.
* **Partial.** Isara ang bahagi ng 0.02 position at i-assert na nananatiling bukas ang 0.01 na natira.

---

## 📚 Tingnan din

* [Magpadala ng order](order_send.md)
* [Baguhin ang order](order_modify.md)
* [Isara gamit ang kabaligtarang order](order_close_by.md)

* **Bumalik sa:** [Mga Operasyon sa Trading — Pangkalahatang-ideya](Trading_Operations.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
