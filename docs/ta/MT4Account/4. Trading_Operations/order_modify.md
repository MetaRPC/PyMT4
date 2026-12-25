# Order மாற்றம்

> ஏற்கனவே உள்ள order-இன் SL, TP, pending விலை அல்லது காலாவதியை மாற்றுங்கள்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.order_modify(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** ஏற்கனவே உள்ள order-இன் SL/TP-ஐ (pending order-களுக்கு நுழைவு விலை / காலாவதியையும்) புதுப்பிக்கிறது.
* **இது ஏன் தேவை.** Live order-களை மூடாமல் நிர்வகிக்க — trailing stop-கள், breakeven, pending-களை மறுவிலைப்படுத்துதல்.
* **எப்போது பயன்படுத்த வேண்டும்.** பாதுகாப்பு அல்லது pending விலையைச் சரிசெய்யும் எந்த நேரத்திலும். MT4Sugar-இன் `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` இதைச் சுற்றுகின்றன.

---

## 🎯 நோக்கம்

* Live order-இல் SL / TP மாற்றுதல்
* Pending order-ஐ மறுவிலைப்படுத்துதல்
* Pending order-இன் காலாவதியைப் புதுப்பித்தல்

---

## Method கையொப்பம்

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

**Request செய்தி:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // pending-order விலை
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Payload செய்தி:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `order_ticket` | `int` | மாற்ற வேண்டிய ticket. |
| `new_price` | float, விருப்பமானது | புதிய pending-order விலை (நிரம்பிய market order-களுக்குப் புறக்கணிக்கப்படும்). |
| `new_stop_loss` | float, விருப்பமானது | புதிய SL விலை. |
| `new_take_profit` | float, விருப்பமானது | புதிய TP விலை. |
| `new_expiration` | datetime, விருப்பமானது | புதிய காலாவதி (pending order-கள்). |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OrderModifyData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | மாற்றம் பயன்படுத்தப்பட்டால் True |

> தோல்வியில் அழைப்பு `ApiExceptionMT4`-ஐ எழுப்பும் — எ.கா. SL/TP மிக அருகில் இருக்கும்போது `ERR_INVALID_STOPS` (130), அல்லது எதுவும் மாறவில்லை அல்லது order சந்தைக்கு மிக அருகில் இருக்கும்போது `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145).

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **விலைகள், pips அல்ல.** `new_stop_loss` / `new_take_profit` என்பவை முழுமையான விலைகள் — pips-இலிருந்து நீங்களே மாற்றுங்கள் (அல்லது MT4Sugar-இன் `modify_sl_tp_by_pips`-ஐப் பயன்படுத்துங்கள்).
* **மாறுவதை மட்டும் அனுப்புங்கள்.** புதுப்பிக்க விரும்பும் புலங்களை மட்டும் கொடுங்கள்; மற்றவற்றை `None` ஆக விடுங்கள்.
* **Stops level-ஐ மதியுங்கள்.** புதிய SL/TP விலையிலிருந்து குறைந்தபட்சம் `TradeStopsLevel` points தூரத்தில் இருக்க வேண்டும் ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **Pending vs market.** `new_price`/`new_expiration` pending order-களுக்கு மட்டுமே பொருந்தும்; நிரம்பிய market order-களுக்கு SL/TP-ஐ மாற்றுங்கள்.
* **சில broker-களில் மாற்றமில்லாத அழைப்பு பிழை.** மாறாத மதிப்புகளைச் சமர்ப்பிப்பது அமைதியாக வெற்றி பெறுவதற்குப் பதிலாக எழுப்பலாம் — உண்மையில் ஏதேனும் மாறும்போது மட்டும் அழைக்கவும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Order-இல் SL மற்றும் TP அமைத்தல்

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("மாற்றப்பட்டது" if res.order_was_modified else "மாற்றம் இல்லை")
    return res.order_was_modified
```

### 2) Stop-ஐப் பின்தொடர்தல் (SL மட்டும் நகர்த்துதல்)

விலை முன்னேறும்போது long-இல் stop-ஐ உயர்த்துங்கள் — ஒரு trailing படி.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY-க்கு
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) Pending order-ஐ மறுவிலைப்படுத்துதல்

காத்திருக்கும் BUY LIMIT-ஐ புதிய நிலைக்கு நகர்த்துங்கள்.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **முழுமையான விலைகள்.** SL/TP/விலை என்பவை விலைகள், தூரங்கள் அல்ல — அழைக்கும் முன் அவற்றைக் கணக்கிடுங்கள்.
* **மிக அருகிலான stops.** `TradeStopsLevel`-ஐ மீறினால் `ERR_INVALID_STOPS` (130) எழும்.
* **மாற்றமில்லாத அழைப்புகள்.** அதே மதிப்புகளை மீண்டும் சமர்ப்பிப்பது எழுப்பலாம் (`ERR_TRADE_MODIFY_DENIED` 145 / முடிவு இல்லை) — அதற்கு எதிராகப் பாதுகாப்பு வையுங்கள்.
* **Exception-கள், குறியீடுகள் அல்ல.** தோல்விகள் `ApiExceptionMT4`-ஐ எழுப்பும்; `try/except`-இல் சுற்றுங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை (சந்தை திறந்திருக்கும்போது).** திறந்த order-இன் SL/TP-ஐ மாற்றினால் `order_was_modified == True` திரும்பும், மேலும் புதிய மதிப்புகள் [opened_orders](../2. Orders_History/opened_orders.md)-இல் தோன்றும்.
* **மிக அருகிலான SL.** `TradeStopsLevel`-க்குள் உள்ள stop `ERR_INVALID_STOPS` (130)-ஐ எழுப்பும்.
* **மாற்றமின்மை.** அதே SL/TP-ஐ மீண்டும் பயன்படுத்தினால் False திரும்பலாம் அல்லது எழலாம் — உங்கள் code இரண்டையும் தாங்கும் என உறுதிப்படுத்துங்கள்.

---

## 📚 மேலும் பார்க்க

* [Order அனுப்புதல்](order_send.md)
* [Order மூடல் / நீக்கம்](order_close_delete.md)
* [திறந்த Order-கள்](../2. Orders_History/opened_orders.md)

* **திரும்ப:** [வர்த்தகச் செயல்பாடுகள் — மேலோட்டம்](Trading_Operations.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
