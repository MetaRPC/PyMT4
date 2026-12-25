# Magpadala ng order

> Magpadala ng market o pending order — ang low-level na entry point para magbukas ng trade.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.order_send(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Nagbubukas ng market order o naglalagay ng pending order, na may opsyonal na SL/TP, comment at magic.
* **Bakit kailangan mo ito.** Buong kontrol sa bawat field ng order sa pinakamababang antas.
* **Kailan gagamitin.** Kapag kailangan mo ng raw na kontrol. Para sa SL/TP na batay sa pips, normalization at risk sizing, mas mainam ang MT4Sugar (`buy_market`, `buy_limit`, …) na bumabalot dito.

---

## 🎯 Layunin

* Magbukas ng market order (BUY / SELL)
* Maglagay ng pending order (LIMIT / STOP)
* Magkabit ng SL / TP, comment at magic number
* Magtakda ng slippage at expiration ng pending order

---

## Lagda ng method

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**Payload message:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `symbol` | `str` | Pangalan ng symbol. |
| `operation_type` | `OrderSendOperationType` | Buy/sell, market o pending (tingnan ang enum). |
| `volume` | `float` | Lots. |
| `price` | float, opsyonal | Entry price — **kailangan para sa pending order**; para sa market order, puwedeng laktawan. |
| `slippage` | int, opsyonal | Pinakamataas na slippage sa points (market order). |
| `stoploss` | float, opsyonal | Presyo ng stop-loss (0 / laktawan kung wala). |
| `takeprofit` | float, opsyonal | Presyo ng take-profit (0 / laktawan kung wala). |
| `comment` | str, opsyonal | Comment ng order. |
| `magic_number` | int, opsyonal | Expert/magic id para markahan ang order. |
| `expiration` | datetime, opsyonal | Expiration para sa pending order. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `OrderSendData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ng bagong order |
| `volume` | `float` | Volume na na-fill/nailagay |
| `price` | `float` | Fill price (market) o pending price |
| `open_time` / `open_time_utc` | `datetime` | Oras ng pagbukas/paglagay (server / UTC) |

> Kapag nabigo, nagpapalabas ang tawag ng `ApiExceptionMT4` — tingnan ang `e.error.mql_error_int_code` / `e.error.mql_error_description` (tingnan ang [Sanggunian ng Return Code](../../All_Guides/RETURN_CODES_REFERENCE.md)).

---

## 🧱 Kaugnay na enum (mula sa proto)

### `OrderSendOperationType` — input `operation_type`

| Constant | Halaga | Kahulugan |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | Market buy |
| `OC_OP_SELL` | 1 | Market sell |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending, mas mababa sa presyo) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending, mas mataas sa presyo) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending, mas mataas sa presyo) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending, mas mababa sa presyo) |

> I-access sa pamamagitan ng `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`.

---

## 🧩 Mga tala at tip

* **Market vs pending.** Agad na nafi-fill ang `OC_OP_BUY`/`OC_OP_SELL` (opsyonal ang price); ang mga variant na `*LIMIT`/`*STOP` ay pending at **nangangailangan** ng `price`.
* **Absolute na presyo ng SL/TP.** Ang `stoploss`/`takeprofit` ay mga presyo, hindi distansya sa pips. Sundin ang `TradeStopsLevel` ng symbol ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) o makukuha mo ang `ERR_INVALID_STOPS` (130).
* **I-normalize muna.** I-round ang `volume` sa `VolumeStep` at ang mga presyo sa `Digits`; awtomatikong ginagawa ito ng MT4Sugar.
* **Markahan gamit ang `magic_number`.** Ito ang paraan para makilala mo mamaya ang "aking" mga order sa [opened_orders](../2. Orders_History/opened_orders.md).
* **Nagbabalik ng ticket** kapag successful — walang numeric na `returned_code` (iyon ay MT5); ang mga error ay exception.

---

## 🔗 Mga halimbawa ng paggamit

> ⚠️ Naglalagay ang mga ito ng **tunay na order sa nakakonektang (demo) account**. Gumamit ng 0.01 lots at linisin pagkatapos.

### 1) Magbukas ng market BUY

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"nabuksan #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) Market SELL na may SL/TP, comment at magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 20 pips sa itaas para sa short
    tp = round(q.bid - 0.0030, 5)   # 30 pips sa ibaba
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo sell", magic_number=777,
    )
    print(f"nabuksan #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) Maglagay ng BUY LIMIT sa ibaba ng market

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 30 pips sa ibaba ng kasalukuyang ask
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"nailagay ang BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) Matatag na pagpapadala na may error handling

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("kulang ang pera")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("masyadong malapit ang SL/TP sa presyo")
        else:
            print(f"tinanggihan: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ Mga dapat iwasan

* **Kailangan ng pending order ang `price`.** Kapag nilaktawan ito para sa `*LIMIT`/`*STOP` order, mabibigo ang tawag.
* **Ang SL/TP ay mga presyo.** Dapat ding sumunod sa `TradeStopsLevel` — ang masyadong malapit na stop ay nagpapalabas ng `ERR_INVALID_STOPS` (130).
* **Hindi na-normalize na volume/price.** Tinatanggihan ang mga value na wala sa step/digits ng broker (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **Ang mga pagtanggi ay exception**, hindi return code — laging balutin ang mga trading call sa `try/except ApiExceptionMT4`.
* **Linisin ang mga demo.** Isara ang binuksan mo gamit ang [order_close_delete](order_close_delete.md).

---

## 🧪 Mga mungkahi sa pag-test

* **Karaniwang kaso (demo).** Ang 0.01 market BUY ay nagbabalik ng positibong `ticket`; lumalabas ang ticket sa [opened_orders](../2. Orders_History/opened_orders.md).
* **Round-trip.** Buksan tapos [order_close_delete](order_close_delete.md) ang ticket; aalis ito sa `opened_orders`.
* **Failure path.** Magpadala ng sobrang laki na volume at i-assert ang `ApiExceptionMT4` na may makatwirang `mql_error_int_code`.

---

## 📚 Tingnan din

* [Baguhin ang order](order_modify.md)
* [Isara / burahin ang order](order_close_delete.md)
* [Isara gamit ang kabaligtarang order](order_close_by.md)
* [Mga bukas na order](../2. Orders_History/opened_orders.md)

* **Bumalik sa:** [Mga Operasyon sa Trading — Pangkalahatang-ideya](Trading_Operations.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
