# வர்த்தக நிகழ்வு Stream

> வர்த்தக நிகழ்வுகளின் நேரடி async stream — order-கள் திறக்கப்பட்டன, புதுப்பிக்கப்பட்டன மற்றும் நீக்கப்பட்டன.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.on_trade(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** Order-இன் வாழ்க்கைச் சுழற்சி மாறும்போதெல்லாம் இயங்கும் async generator — புதியது, மாற்றப்பட்டது, மூடப்பட்டது/நீக்கப்பட்டது.
* **இது ஏன் தேவை.** Poll செய்வதற்குப் பதிலாக order செயல்பாட்டுக்கு உடனடியாகப் பதிலளிக்க (கண்காணிப்புகள், நகல் bot-கள், dashboard-கள்).
* **எப்போது பயன்படுத்த வேண்டும்.** Order-களைச் சுற்றியுள்ள எந்த நிகழ்வு-இயக்க தர்க்கமும். `cancellation_event` மூலம் இயக்குங்கள்.

---

## 🎯 நோக்கம்

* புதிய / புதுப்பிக்கப்பட்ட / நீக்கப்பட்ட order நிகழ்வுகள்
* Order வாரியான operation type (`SUB_OP_*`)
* நிகழ்வுக் குழு type (லாபம் vs புதுப்பிப்பு)
* ஒவ்வொரு நிகழ்வுடனும் கணக்கு snapshot

---

## Method கையொப்பம்

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OnTradeRequest {}
```

**Payload செய்தி:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // ஒவ்வொன்றிலும் previous / current உள்ளது
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, விருப்பமானது | Stream-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OnTradeData`-இன் async generator

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | நிகழ்வுக் குழு (லாபம் vs புதுப்பிப்பு) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | புதிதாகத் திறக்கப்பட்ட/வைக்கப்பட்ட order-கள் |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | மாற்றப்பட்ட order-கள் (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | மூடப்பட்ட / நீக்கப்பட்ட order-கள் |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | வரலாற்றுக்கு நகர்ந்த order-கள் |

ஒவ்வொரு `OnTradeOrderInfo`-ம் `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit`, மற்றும் `type` (`SUB_ORDER_OPERATION_TYPE`) ஆகியவற்றைக் கொண்டுள்ளது.

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — புலம் `type`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `OrderProfit` | 0 | லாப-புதுப்பிப்புக் குழு |
| `OrderUpdate` | 1 | Order வாழ்க்கைச் சுழற்சி மாற்றம் |

### `SUB_ORDER_OPERATION_TYPE` — order `type` புலம்

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | Market buy |
| `SUB_OP_SELL` | 1 | Market sell |
| `SUB_OP_BUYLIMIT` | 2 | Buy limit |
| `SUB_OP_SELLLIMIT` | 3 | Sell limit |
| `SUB_OP_BUYSTOP` | 4 | Buy stop |
| `SUB_OP_SELLSTOP` | 5 | Sell stop |

> `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` மற்றும்
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` வழியாக அணுகவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **ஒவ்வொரு நிகழ்வுக்கும் நான்கு வாளிகள்.** `event_data` மாற்றங்களை `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` ஆகப் பிரிக்கிறது — உங்களுக்குத் தேவையானவற்றைச் சுழற்றுங்கள்.
* **புதுப்பிப்புகள் முன்/பின் கொண்டுள்ளன.** ஒவ்வொரு `updated_orders` உருப்படியிலும் `.previous` மற்றும் `.current` உள்ளன (இரண்டும் `OnTradeOrderInfo`) — சரியாக என்ன மாறியது எனப் பார்க்க அவற்றை வேறுபடுத்துங்கள் (எ.கா. SL/TP).
* **Order operation enum வர்த்தகத்திலிருந்து வேறுபடுகிறது.** Streaming `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) பயன்படுத்துகிறது, [order_send](../4. Trading_Operations/order_send.md) பயன்படுத்தும் `OC_OP_*` அல்ல — அதே செயல்பாடுகள், வேறு enum.
* **எப்போதும் `cancellation_event`-ஐ அனுப்பி**, நிறுத்த `.set()` செய்யுங்கள் — [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md) பார்க்கவும்.
* **செயல்பாடு இல்லாமல் நிகழ்வுகள் இல்லை.** எதுவும் வர்த்தகம் செய்யாவிட்டால் எதுவும் திருப்பி அளிக்காது — அமைதியாக இருக்கும் என எதிர்பார்க்கும்போது timeout பயன்படுத்துங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) புதிய order-களைப் பதிவு செய்யுங்கள்

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[NEW] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) SL/TP மாற்றங்களைக் கண்காணிக்கவும்

சரியாக என்ன நகர்ந்தது எனத் தெரிவிக்க `previous`/`current` இணையைப் பயன்படுத்துங்கள்.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[MOD] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) எந்த மூடலிலும் callback-ஐ இயக்குங்கள்

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **தவறான enum.** இங்குள்ள order செயல்பாடுகள் `SUB_OP_*`, `OC_OP_*` அல்ல — அவற்றைக் கலந்தால் அமைதியாகப் பொருந்தாது.
* **ரத்து இல்லாமல் = கசிவு.** நீங்கள் `.set()` செய்யும் `cancellation_event` மூலம் எப்போதும் stream-ஐ நிறுத்துங்கள்.
* **அமைதியான காலங்கள்.** வர்த்தக செயல்பாடு இல்லை → நிகழ்வுகள் இல்லை; எப்போதும் தடுக்க வேண்டாம், timeout பயன்படுத்துங்கள்.
* **புதுப்பிப்புகளுக்கு முன்/பின் தேவை.** என்ன மாறியது என ஊகிப்பதற்குப் பதிலாக `previous` vs `current`-ஐ ஒப்பிடுங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **சந்தை திறந்திருக்கும்போது.** Subscribe செய்திருக்கும்போது 0.01 order-ஐத் திறந்து பின் மூடுங்கள் — முதலில் `new_orders`-இலும் பின் `removed_orders`-இலும் காண்பீர்கள்.
* **மாற்றம்.** ஒரு order-இன் SL-ஐ மாற்றி, அது `updated_orders`-இல் வேறுபட்ட `previous`/`current`-உடன் தோன்றுகிறது என உறுதிப்படுத்துங்கள்.
* **சுத்தமான நிறுத்தம்.** `cancellation_event.set()` task-களைக் கசியவிடாமல் `async for`-ஐ முடிக்கிறது.

---

## 📚 மேலும் பார்க்க

* [Symbol-இன் Tick Stream](on_symbol_tick.md)
* [திறந்த Order லாப Stream](on_opened_orders_profit.md)
* [Order அனுப்புதல்](../4. Trading_Operations/order_send.md)
* [gRPC Stream மேலாண்மை](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **திரும்ப:** [Streaming முறைகள் — மேலோட்டம்](Streaming_Methods.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
