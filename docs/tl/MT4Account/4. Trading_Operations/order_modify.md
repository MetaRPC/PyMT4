# Baguhin ang order

> Baguhin ang SL, TP, pending price o expiration ng umiiral na order.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.order_modify(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Ina-update ang SL/TP (at, para sa pending order, ang entry price / expiration) ng order na umiiral na.
* **Bakit kailangan mo ito.** Para pamahalaan ang live na order nang hindi ito isinasara — trailing stop, breakeven, muling pagpepresyo ng pending.
* **Kailan gagamitin.** Tuwing inaayos mo ang proteksyon o ang presyo ng pending. Binabalot ito ng `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` ng MT4Sugar.

---

## 🎯 Layunin

* Baguhin ang SL / TP sa live na order
* Muling presyuhan ang pending order
* I-update ang expiration ng pending order

---

## Lagda ng method

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // presyo ng pending order
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Payload message:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket na babaguhin. |
| `new_price` | float, opsyonal | Bagong presyo ng pending order (hindi pinapansin para sa na-fill na market order). |
| `new_stop_loss` | float, opsyonal | Bagong presyo ng SL. |
| `new_take_profit` | float, opsyonal | Bagong presyo ng TP. |
| `new_expiration` | datetime, opsyonal | Bagong expiration (pending order). |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `OrderModifyData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True kung naipatupad ang pagbabago |

> Kapag nabigo, nagpapalabas ang tawag ng `ApiExceptionMT4` — hal. `ERR_INVALID_STOPS` (130) kapag masyadong malapit ang SL/TP, o `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) kapag walang nagbago o masyadong malapit ang order sa market.

---

## 🧩 Mga tala at tip

* **Mga presyo, hindi pips.** Ang `new_stop_loss` / `new_take_profit` ay absolute na presyo — ikaw mismo ang mag-convert mula sa pips (o gamitin ang `modify_sl_tp_by_pips` ng MT4Sugar).
* **Ipadala lang ang magbabago.** Ibigay lang ang mga field na gusto mong i-update; iwan ang iba bilang `None`.
* **Sundin ang stops level.** Ang bagong SL/TP ay dapat hindi bababa sa `TradeStopsLevel` points mula sa presyo ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **Pending vs market.** Ang `new_price`/`new_expiration` ay may saysay lang para sa pending order; para sa na-fill na market order, baguhin ang SL/TP.
* **Error ang no-op sa ilang broker.** Ang pagsumite ng hindi nagbagong value ay maaaring magpalabas ng exception sa halip na tahimik na magtagumpay — tumawag lang kapag may talagang nagbago.

---

## 🔗 Mga halimbawa ng paggamit

### 1) Magtakda ng SL at TP sa order

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("nabago" if res.order_was_modified else "walang pagbabago")
    return res.order_was_modified
```

### 2) I-trail ang stop (ilipat lang ang SL)

Itaas ang stop sa long habang umaakyat ang presyo — isang hakbang ng trailing.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # para sa BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) Muling presyuhan ang pending order

Ilipat ang nakahimpil na BUY LIMIT sa bagong antas.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ Mga dapat iwasan

* **Absolute na presyo.** Ang SL/TP/price ay mga presyo, hindi distansya — kalkulahin ang mga ito bago tumawag.
* **Masyadong malapit na stop.** Ang paglabag sa `TradeStopsLevel` ay nagpapalabas ng `ERR_INVALID_STOPS` (130).
* **Mga tawag na walang pagbabago.** Ang muling pagsumite ng magkaparehong value ay maaaring magpalabas ng exception (`ERR_TRADE_MODIFY_DENIED` 145 / no result) — bantayan ito.
* **Exception, hindi code.** Kapag nabigo, nagpapalabas ito ng `ApiExceptionMT4`; balutin sa `try/except`.

---

## 🧪 Mga mungkahi sa pag-test

* **Karaniwang kaso (bukas ang market).** Ang pagbabago ng SL/TP ng bukas na order ay nagbabalik ng `order_was_modified == True` at lumalabas ang bagong value sa [opened_orders](../2. Orders_History/opened_orders.md).
* **Masyadong malapit na SL.** Ang stop sa loob ng `TradeStopsLevel` ay nagpapalabas ng `ERR_INVALID_STOPS` (130).
* **No-op.** Ang muling paglalapat ng parehong SL/TP ay nagbabalik ng False o nagpapalabas ng exception — i-assert na kaya ng code mo ang dalawa.

---

## 📚 Tingnan din

* [Magpadala ng order](order_send.md)
* [Isara / burahin ang order](order_close_delete.md)
* [Mga bukas na order](../2. Orders_History/opened_orders.md)

* **Bumalik sa:** [Mga Operasyon sa Trading — Pangkalahatang-ideya](Trading_Operations.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
