# Order மூடல் / நீக்கம்

> Market order-ஐ (முழுமையாகவோ பகுதியாகவோ) மூடுங்கள் அல்லது pending order-ஐ நீக்குங்கள் — இரண்டிற்கும் ஒரே அழைப்பு.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.order_close_delete(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** நிரம்பிய market order-ஐ (முழுவதும் அல்லது ஒரு பகுதி) மூடுகிறது, அல்லது காத்திருக்கும் pending order-ஐ நீக்குகிறது — order வகையைப் பொறுத்து server சரியான செயலைத் தேர்ந்தெடுக்கும்.
* **இது ஏன் தேவை.** Position-களிலிருந்து வெளியேற, பகுதி லாபம் எடுக்க, அல்லது pending-களை ரத்து செய்ய.
* **எப்போது பயன்படுத்த வேண்டும்.** லாபம்/நஷ்டம் எடுத்தல், படிப்படியாக வெளியேறுதல், அல்லது சுத்தம். MT4Sugar-இன் `close` / `close_all` / `cancel_pendings` இதைச் சுற்றுகின்றன.

---

## 🎯 நோக்கம்

* Market order-ஐ முழுமையாக மூடுதல்
* Market order-ஐப் பகுதியாக மூடுதல் (`lots` அனுப்புங்கள்)
* Pending order-ஐ நீக்குதல்
* `mode` வழியாக எந்தச் செயல் நடந்தது என அறிதல்

---

## Method கையொப்பம்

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

**Request செய்தி:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // பகுதி மூடல் volume; முழுமைக்கு விடவும்
  double closing_price = 3;   // market மூடல் விலை (விருப்பமானது)
  int32 slippage = 4;
}
```

**Payload செய்தி:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // எந்தச் செயல் நடந்தது
  string history_order_comment = 2;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `order_ticket` | `int` | மூட அல்லது நீக்க வேண்டிய ticket. |
| `lots` | float, விருப்பமானது | மூட வேண்டிய lots (பகுதி); முழுமையாக மூட விடவும். |
| `closing_price` | float, விருப்பமானது | Market order-களுக்கான மூடல் விலை. |
| `slippage` | int, விருப்பமானது | Points-இல் அதிகபட்ச slippage. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OrderCloseDeleteData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | Market order மூடப்பட்டதா அல்லது pending நீக்கப்பட்டதா |
| `history_order_comment` | `str` | விளைவான வரலாறு/மூடல் comment |

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `OrderCloseDeleteMode` — புலம் `mode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Market order மூடப்பட்டது |
| `OCD_PENDING_ORDER` | 1 | Pending order நீக்கப்பட்டது |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` வழியாக அணுகவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **ஒரே அழைப்பு, இரு செயல்கள்.** மூடல் vs நீக்கம் நீங்கள் தேர்ந்தெடுப்பதில்லை — order வகையைப் பொறுத்து server அதைச் செய்து `mode`-இல் தெரிவிக்கும்.
* **பகுதி மூடல்.** Order-இன் volume-ஐ விடச் சிறிய `lots` அனுப்புங்கள்; மீதி தனி ticket ஆகத் திறந்தே இருக்கும்.
* **Pending நீக்கங்கள் `lots`-ஐப் புறக்கணிக்கும்.** Pending order முழுவதும் நீக்கப்படும்.
* **Market order-ஐ மூட சந்தை திறந்திருக்க வேண்டும்** — வார இறுதி/மூடிய சந்தை `ERR_MARKET_CLOSED` (132)-ஐ எழுப்பும்.
* **மொத்த வெளியேற்றங்கள்.** பல order-களை மூட, இதைக் கைமுறையாக loop செய்வதற்குப் பதிலாக MT4Sugar-இன் `close_all` / `cancel_pendings`-ஐப் பயன்படுத்துங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) Order-ஐ முழுமையாக மூடுதல்

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "market மூடப்பட்டது" if res.mode == 0 else "pending நீக்கப்பட்டது"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) பகுதி மூடல் (படிப்படியாக வெளியேறுதல்)

Position-இன் பாதியை மூடி, மீதியை ஓட விடுங்கள்.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half} lot மூடப்பட்டது, மீதி திறந்தே உள்ளது")
```

### 3) ஒரு symbol-இல் உள்ள அனைத்தையும் மூடுதல்

திறந்த order-களைப் பெற்று, பொருந்தும் ஒவ்வொரு ticket-ஐயும் மூடுங்கள்.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"மூடப்பட்டது #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} தோல்வி: {e}")
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **சந்தை மூடியுள்ளது.** Session மூடியிருக்கும்போது market order-ஐ மூடினால் `ERR_MARKET_CLOSED` (132) எழும் — pending-களை வழக்கமாக இன்னும் நீக்கலாம்.
* **பகுதி மூடல் வரம்புகள்.** `lots` symbol-இன் volume step-ஐ மதிக்க வேண்டும், மேலும் order-இன் volume-க்கு ≤ ஆக இருக்க வேண்டும்.
* **Exception-கள், குறியீடுகள் அல்ல.** தோல்விகள் `ApiExceptionMT4`-ஐ எழுப்பும்; `try/except`-இல் சுற்றுங்கள்.
* **ஏற்கனவே மூடப்பட்டது.** இல்லாத ticket-ஐ மூடினால் எழும் — சுத்தம் செய்யும் loop-களில் இதைத் தாங்குங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **முழுச் சுற்று (சந்தை திறந்திருக்கும்போது).** [order_send](order_send.md) பின்னர் `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticket [opened_orders](../2. Orders_History/opened_orders.md)-இலிருந்து வெளியேறும்.
* **Pending நீக்கம்.** Pending order வைத்து நீக்குங்கள் → `mode == OCD_PENDING_ORDER`.
* **பகுதி.** 0.02 position-இன் ஒரு பகுதியை மூடி, 0.01 மீதி திறந்தே இருக்கிறது என உறுதிப்படுத்துங்கள்.

---

## 📚 மேலும் பார்க்க

* [Order அனுப்புதல்](order_send.md)
* [Order மாற்றம்](order_modify.md)
* [எதிர் Order மூலம் மூடுதல்](order_close_by.md)

* **திரும்ப:** [வர்த்தகச் செயல்பாடுகள் — மேலோட்டம்](Trading_Operations.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
