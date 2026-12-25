# Isara gamit ang kabaligtarang order

> Isara ang order gamit ang kabaligtarang order sa parehong symbol — i-net ang hedge sa iisang operasyon.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.order_close_by(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Isinasara ang isang order gamit ang order na kabaligtarang direksyon sa parehong symbol, at pinag-a-net ang dalawa laban sa isa't isa.
* **Bakit kailangan mo ito.** Para i-unwind ang hedge (isang buy at isang sell sa parehong symbol) sa iisang operasyon sa halip na isara ang bawat leg.
* **Kailan gagamitin.** Kapag may hawak kang magkabaligtarang order sa iisang symbol at gusto mong i-net ang mga ito.

---

## 🎯 Layunin

* Close-by sa pagitan ng dalawang magkabaligtarang ticket
* I-net ang hedge sa iisang tawag
* Kunin ang resultang close price / profit

---

## Lagda ng method

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload message:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `ticket_to_close` | `int` | Ang ticket na isasara. |
| `opposite_ticket_closing_by` | `int` | Ang ticket na kabaligtarang direksyon na gagamitin para isara ito. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `OrderCloseByData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `close_price` | `float` | Presyo kung saan na-settle ang close-by |
| `profit` | `float` | Realized profit mula sa operasyon |
| `close_time` / `close_time_utc` | `datetime` | Oras ng pagsasara (server / UTC) |

---

## 🧩 Mga tala at tip

* **Dapat magkabaligtaran ang dalawang leg at iisang symbol.** Isang BUY at isang SELL sa parehong instrument; pinag-a-net sila ng close-by.
* **Mahalaga ang pagkakasunod ng ticket.** Ang `ticket_to_close` ang isinasara; ang `opposite_ticket_closing_by` ang counter order.
* **Iba-iba ang suporta ng broker.** Hindi lahat ng broker ay pumapayag sa close-by (at dapat pinapayagan ang hedging); ang hindi suportadong setup ay nagpapalabas ng `ApiExceptionMT4`.
* **Alternatibo:** isara ang bawat leg nang hiwalay gamit ang [order_close_delete](order_close_delete.md) kung hindi available ang close-by.
* **Dapat bukas ang market** — ang saradong session ay nagpapalabas ng `ERR_MARKET_CLOSED` (132).

---

## 🔗 Mga halimbawa ng paggamit

### 1) Isara ang isang order gamit ang isa pa

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"naisara #{ticket} gamit ang #{opposite}: profit={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) I-net ang hedge sa isang symbol

Hanapin ang buy at sell sa parehong symbol at isara sila laban sa isa't isa.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"na-net ang {symbol}: profit={res.profit:+.2f}")
        return res
    print(f"walang magkabaligtarang pares sa {symbol}")
```

---

## ⚠️ Mga dapat iwasan

* **Dapat tunay na magkabaligtarang pares.** Parehong symbol, magkabaligtarang direksyon — kung hindi, tatanggihan ang tawag.
* **Maaaring naka-disable ang hedging.** Ang mga broker na nagbabawal sa hedging (o close-by) ay nagpapalabas ng `ApiExceptionMT4`; bumalik sa [order_close_delete](order_close_delete.md).
* **Sarado ang market.** Nagpapalabas ng `ERR_MARKET_CLOSED` (132) sa saradong session.
* **Exception, hindi code.** Balutin sa `try/except`.

---

## 🧪 Mga mungkahi sa pag-test

* **Karaniwang kaso (bukas ang market, pinapayagan ang hedging).** Magbukas ng BUY at SELL na 0.01 sa iisang symbol, tapos `order_close_by` → aalis ang dalawa sa [opened_orders](../2. Orders_History/opened_orders.md).
* **Hindi suportado.** Sa broker na walang hedging, i-assert na nagpapalabas ang tawag ng exception sa halip na tahimik na walang ginagawa.
* **Mga field ng resulta.** Napupunan ang `close_price` at `close_time` kapag successful.

---

## 📚 Tingnan din

* [Magpadala ng order](order_send.md)
* [Isara / burahin ang order](order_close_delete.md)
* [Baguhin ang order](order_modify.md)

* **Bumalik sa:** [Mga Operasyon sa Trading — Pangkalahatang-ideya](Trading_Operations.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
