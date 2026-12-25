# எதிர் Order மூலம் மூடுதல்

> அதே symbol-இல் எதிரெதிர் order மூலம் ஒரு order-ஐ மூடுங்கள் — ஒரு செயல்பாட்டில் hedge-ஐ நிகரப்படுத்துங்கள்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.order_close_by(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** அதே symbol-இல் எதிர்த் திசை order-ஐப் பயன்படுத்தி ஒரு order-ஐ மூடுகிறது; இரண்டையும் ஒன்றுக்கொன்று நிகரப்படுத்துகிறது.
* **இது ஏன் தேவை.** Hedge-ஐ (அதே symbol-இல் ஒரு buy மற்றும் ஒரு sell) ஒவ்வொரு பக்கத்தையும் தனித்தனியாக மூடாமல் ஒரே செயல்பாட்டில் கலைக்க.
* **எப்போது பயன்படுத்த வேண்டும்.** ஒரு symbol-இல் எதிரெதிர் order-களை வைத்திருக்கும்போது, அவற்றை நிகரப்படுத்த விரும்பும்போது.

---

## 🎯 நோக்கம்

* எதிரெதிர் இரண்டு ticket-களுக்கு இடையே close-by
* ஒரே அழைப்பில் hedge-ஐ நிகரப்படுத்துதல்
* விளைவான மூடல் விலை / லாபத்தைப் பெறுதல்

---

## Method கையொப்பம்

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload செய்தி:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `ticket_to_close` | `int` | மூடப்பட வேண்டிய ticket. |
| `opposite_ticket_closing_by` | `int` | அதை மூடப் பயன்படுத்தப்படும் எதிர்த் திசை ticket. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OrderCloseByData`

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `close_price` | `float` | Close-by தீர்வான விலை |
| `profit` | `float` | செயல்பாட்டிலிருந்து உணரப்பட்ட லாபம் |
| `close_time` / `close_time_utc` | `datetime` | மூடல் நேரம் (server / UTC) |

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **இரு பக்கங்களும் எதிரெதிராகவும் அதே symbol-ஆகவும் இருக்க வேண்டும்.** அதே instrument-இல் ஒரு BUY மற்றும் ஒரு SELL; close-by அவற்றை நிகரப்படுத்தும்.
* **Ticket-களின் வரிசை முக்கியம்.** `ticket_to_close` என்பது மூடப்படும் order; `opposite_ticket_closing_by` என்பது எதிர் order.
* **Broker ஆதரவு மாறுபடும்.** அனைத்து broker-களும் close-by-ஐ அனுமதிப்பதில்லை (மேலும் hedging அனுமதிக்கப்பட வேண்டும்); ஆதரிக்காத அமைப்புகள் `ApiExceptionMT4`-ஐ எழுப்பும்.
* **மாற்று:** close-by கிடைக்காவிட்டால் ஒவ்வொரு பக்கத்தையும் [order_close_delete](order_close_delete.md) கொண்டு தனித்தனியாக மூடுங்கள்.
* **சந்தை திறந்திருக்க வேண்டும்** — மூடிய session `ERR_MARKET_CLOSED` (132)-ஐ எழுப்பும்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) ஒரு order-ஐ மற்றொன்றால் மூடுதல்

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"#{ticket} மூடப்பட்டது #{opposite} மூலம்: லாபம்={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) ஒரு symbol-இல் hedge-ஐ நிகரப்படுத்துதல்

அதே symbol-இல் ஒரு buy மற்றும் ஒரு sell-ஐக் கண்டுபிடித்து ஒன்றுக்கொன்று மூடுங்கள்.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} நிகரப்படுத்தப்பட்டது: லாபம்={res.profit:+.2f}")
        return res
    print(f"{symbol}-இல் எதிரெதிர் இணை இல்லை")
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **உண்மையான எதிரெதிர் இணையாக இருக்க வேண்டும்.** அதே symbol, எதிர்த் திசைகள் — இல்லையெனில் அழைப்பு நிராகரிக்கப்படும்.
* **Hedging முடக்கப்பட்டிருக்கலாம்.** Hedging-ஐ (அல்லது close-by-ஐ) தடைசெய்யும் broker-கள் `ApiExceptionMT4`-ஐ எழுப்பும்; [order_close_delete](order_close_delete.md)-க்குத் திரும்புங்கள்.
* **சந்தை மூடியுள்ளது.** மூடிய session-இல் `ERR_MARKET_CLOSED` (132) எழும்.
* **Exception-கள், குறியீடுகள் அல்ல.** `try/except`-இல் சுற்றுங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை (சந்தை திறந்திருக்கும், hedging அனுமதிக்கப்படும்).** ஒரு symbol-இல் 0.01 BUY மற்றும் SELL திறந்து, பின்னர் `order_close_by` → இரண்டும் [opened_orders](../2. Orders_History/opened_orders.md)-இலிருந்து வெளியேறும்.
* **ஆதரிக்கப்படாதது.** Hedging இல்லாத broker-இல், அழைப்பு அமைதியாக எதையும் செய்யாமல் எழுப்புகிறது என உறுதிப்படுத்துங்கள்.
* **முடிவுப் புலங்கள்.** வெற்றியில் `close_price` மற்றும் `close_time` நிரப்பப்படும்.

---

## 📚 மேலும் பார்க்க

* [Order அனுப்புதல்](order_send.md)
* [Order மூடல் / நீக்கம்](order_close_delete.md)
* [Order மாற்றம்](order_modify.md)

* **திரும்ப:** [வர்த்தகச் செயல்பாடுகள் — மேலோட்டம்](Trading_Operations.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
