# Order அனுப்புதல்

> Market அல்லது pending order-ஐ அனுப்புங்கள் — வர்த்தகங்களைத் திறக்கும் கீழ்நிலை நுழைவுப் புள்ளி.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.order_send(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** Market order-ஐத் திறக்கிறது அல்லது pending order-ஐ வைக்கிறது; விருப்பமாக SL/TP, comment மற்றும் magic உடன்.
* **இது ஏன் தேவை.** ஒவ்வொரு order புலத்தையும் கீழ்நிலையில் முழுமையாகக் கட்டுப்படுத்த.
* **எப்போது பயன்படுத்த வேண்டும்.** Raw கட்டுப்பாடு தேவைப்படும்போது. Pips அடிப்படையிலான SL/TP, normalization மற்றும் risk அளவீட்டிற்கு, இதைச் சுற்றும் MT4Sugar (`buy_market`, `buy_limit`, …)-ஐ முன்னுரிமை அளியுங்கள்.

---

## 🎯 நோக்கம்

* Market order-களைத் திறத்தல் (BUY / SELL)
* Pending order-களை வைத்தல் (LIMIT / STOP)
* SL / TP, comment மற்றும் magic number இணைத்தல்
* Slippage மற்றும் pending-order காலாவதியை அமைத்தல்

---

## Method கையொப்பம்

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

**Request செய்தி:**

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

**Payload செய்தி:**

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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbol` | `str` | Symbol பெயர். |
| `operation_type` | `OrderSendOperationType` | Buy/sell, market அல்லது pending (enum-ஐப் பார்க்கவும்). |
| `volume` | `float` | Lots (அளவு). |
| `price` | float, விருப்பமானது | நுழைவு விலை — **pending order-களுக்குத் தேவை**; market order-களுக்கு விடலாம். |
| `slippage` | int, விருப்பமானது | Points-இல் அதிகபட்ச slippage (market order-கள்). |
| `stoploss` | float, விருப்பமானது | Stop-loss விலை (இல்லாததற்கு 0 / விடவும்). |
| `takeprofit` | float, விருப்பமானது | Take-profit விலை (இல்லாததற்கு 0 / விடவும்). |
| `comment` | str, விருப்பமானது | Order comment. |
| `magic_number` | int, விருப்பமானது | Order-ஐக் குறியிட Expert/magic id. |
| `expiration` | datetime, விருப்பமானது | Pending order-களுக்கான காலாவதி. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OrderSendData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `ticket` | `int` | புதிய order-இன் ticket |
| `volume` | `float` | நிரம்பிய/வைக்கப்பட்ட volume |
| `price` | `float` | நிரப்பு விலை (market) அல்லது pending விலை |
| `open_time` / `open_time_utc` | `datetime` | திறப்பு/வைப்பு நேரம் (server / UTC) |

> தோல்வியில் அழைப்பு `ApiExceptionMT4`-ஐ எழுப்பும் — `e.error.mql_error_int_code` / `e.error.mql_error_description`-ஐ ஆராயுங்கள் ([Return code-கள் குறிப்பு](../../All_Guides/RETURN_CODES_REFERENCE.md)-ஐப் பார்க்கவும்).

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `OrderSendOperationType` — உள்ளீடு `operation_type`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | Market வாங்குதல் |
| `OC_OP_SELL` | 1 | Market விற்பனை |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending, விலைக்குக் கீழே) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending, விலைக்கு மேலே) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending, விலைக்கு மேலே) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending, விலைக்குக் கீழே) |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` வழியாக அணுகவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Market vs pending.** `OC_OP_BUY`/`OC_OP_SELL` உடனடியாக நிரம்பும் (price விருப்பமானது); `*LIMIT`/`*STOP` வகைகள் pending ஆகும், மேலும் **`price` தேவை**.
* **முழுமையான SL/TP விலைகள்.** `stoploss`/`takeprofit` என்பவை விலைகள், pip தூரங்கள் அல்ல. Symbol-இன் `TradeStopsLevel`-ஐ மதியுங்கள் ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)), இல்லையெனில் `ERR_INVALID_STOPS` (130) கிடைக்கும்.
* **முதலில் இயல்பாக்குங்கள்.** `volume`-ஐ `VolumeStep`-க்கும் விலைகளை `Digits`-க்கும் வட்டமிடுங்கள்; MT4Sugar இதைத் தானாகச் செய்யும்.
* **`magic_number` கொண்டு குறியிடுங்கள்.** பின்னர் [opened_orders](../2. Orders_History/opened_orders.md)-இல் "என்" order-களை அடையாளம் காண இதுவே வழி.
* **வெற்றியில் ticket திருப்பி அளிக்கும்** — எண் `returned_code` இல்லை (அது MT5); பிழைகள் exception-களாக வரும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

> ⚠️ இவை **இணைக்கப்பட்ட (demo) கணக்கில் உண்மையான order-களை** வைக்கும். 0.01 lots பயன்படுத்தி சுத்தம் செய்யுங்கள்.

### 1) Market BUY திறத்தல்

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"திறக்கப்பட்டது #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) SL/TP, comment மற்றும் magic உடன் Market SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # short-க்கு 20 pips மேலே
    tp = round(q.bid - 0.0030, 5)   # 30 pips கீழே
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo விற்பனை", magic_number=777,
    )
    print(f"திறக்கப்பட்டது #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) சந்தைக்குக் கீழே BUY LIMIT வைத்தல்

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # தற்போதைய ask-க்கு 30 pips கீழே
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"BUY LIMIT வைக்கப்பட்டது #{res.ticket} @ {price}")
    return res.ticket
```

### 4) பிழைக் கையாளுதலுடன் வலுவான அனுப்புதல்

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
            print("போதிய பணம் இல்லை")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP விலைக்கு மிக அருகில் உள்ளது")
        else:
            print(f"நிராகரிக்கப்பட்டது: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **Pending order-களுக்கு `price` தேவை.** `*LIMIT`/`*STOP` order-க்கு அதை விட்டால் தோல்வியடையும்.
* **SL/TP என்பவை விலைகள்.** மேலும் `TradeStopsLevel`-ஐ மதிக்க வேண்டும் — மிக அருகிலான stops `ERR_INVALID_STOPS` (130)-ஐ எழுப்பும்.
* **இயல்பாக்கப்படாத volume/விலை.** Broker-இன் step/digits-இலிருந்து விலகிய மதிப்புகள் நிராகரிக்கப்படும் (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **நிராகரிப்புகள் exception-கள்**, return code அல்ல — வர்த்தக அழைப்புகளை எப்போதும் `try/except ApiExceptionMT4`-இல் சுற்றுங்கள்.
* **Demo-களைச் சுத்தம் செய்யுங்கள்.** நீங்கள் திறப்பதை [order_close_delete](order_close_delete.md) கொண்டு மூடுங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை (demo).** 0.01 market BUY நேர்மறை `ticket`-ஐத் திருப்பி அளிக்கும்; அந்த ticket [opened_orders](../2. Orders_History/opened_orders.md)-இல் தோன்றும்.
* **முழுச் சுற்று.** Ticket-ஐத் திறந்து பின்னர் [order_close_delete](order_close_delete.md) செய்யுங்கள்; அது `opened_orders`-இலிருந்து வெளியேறும்.
* **தோல்விப் பாதை.** அளவுக்கு மீறிய volume அனுப்பி, நியாயமான `mql_error_int_code` உடன் `ApiExceptionMT4` என உறுதிப்படுத்துங்கள்.

---

## 📚 மேலும் பார்க்க

* [Order மாற்றம்](order_modify.md)
* [Order மூடல் / நீக்கம்](order_close_delete.md)
* [எதிர் Order மூலம் மூடுதல்](order_close_by.md)
* [திறந்த Order-கள்](../2. Orders_History/opened_orders.md)

* **திரும்ப:** [வர்த்தகச் செயல்பாடுகள் — மேலோட்டம்](Trading_Operations.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
