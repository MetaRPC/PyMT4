# திறந்த Order-கள்

> தற்போது திறந்த ஒவ்வொரு order-ம் (market **மற்றும்** pending) முழு விவரத்துடன், நீங்கள் தேர்ந்தெடுக்கும் வரிசைப்படுத்தும் முறையில்.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.opened_orders(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** கணக்கில் உள்ள நேரடி order-களின் முழுப் பட்டியல் — market position-களும் காத்திருக்கும் pending order-களும் — ஒவ்வொன்றும் விலை, SL/TP, லாபம், magic மற்றும் நேரங்களுடன்.
* **இது ஏன் தேவை.** தற்போதைய exposure-ஐ ஆய்வு செய்ய, நிர்வகிக்க அல்லது மூட.
* **எப்போது பயன்படுத்த வேண்டும்.** Order விவரங்கள் தேவைப்படும்போதெல்லாம். Ticket எண்கள் மட்டும் தேவைப்பட்டால், [opened_orders_tickets](opened_orders_tickets.md)-ஐப் பயன்படுத்துங்கள் (மலிவானது).

---

## 🎯 நோக்கம்

* ஒரே அழைப்பில் திறந்த அனைத்து market & pending order-கள்
* ஒவ்வொரு order-க்கும் முழு விவரம் (விலை, SL/TP, லாபம், swap, magic)
* வரிசைப்படுத்தும் முறையைத் தேர்ந்தெடுத்தல்
* உங்கள் code-இல் symbol / magic / பக்கம் வாரியாக வடிகட்டுதல்

---

## Method கையொப்பம்

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request செய்தி:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload செய்தி:**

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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | வரிசைப்படுத்தும் முறை; இயல்புநிலை `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `OpenedOrdersData`

`order_infos` — `OpenedOrderInfo`-களின் பட்டியல்:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `ticket` | `int` | Order ticket |
| `symbol` | `str` | Symbol |
| `order_type` | `OpenedOrderType` (`int`) | செயல்பாடு (`OO_OP_*`) |
| `lots` | `float` | அளவு |
| `open_price` | `float` | திறப்பு / pending விலை |
| `stop_loss` / `take_profit` | `float` | SL / TP விலை (அமைக்கப்படாவிட்டால் 0) |
| `profit` | `float` | தற்போதைய floating லாபம் |
| `swap` / `commision` | `float` | Swap / commission (proto எழுத்து `commision` என்பதைக் கவனியுங்கள்) |
| `magic_number` | `int` | Expert/magic id |
| `comment` | `str` | Order comment |
| `open_time` / `_utc` | `datetime` | திறப்பு நேரம் (server / UTC) |
| `expiration_time` / `_utc` | `datetime` | Pending-order காலாவதி |

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `EnumOpenedOrderSortType` — உள்ளீடு `sort_mode`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | திறப்பு நேரப்படி, ஏறுவரிசை |
| `SORT_BY_OPEN_TIME_DESC` | 1 | திறப்பு நேரப்படி, இறங்குவரிசை |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | Ticket id-படி, ஏறுவரிசை |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | Ticket id-படி, இறங்குவரிசை |

### `OpenedOrderType` — புலம் `order_type`

| மாறிலி | மதிப்பு | பொருள் |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | Market வாங்குதல் |
| `OO_OP_SELL` | 1 | Market விற்பனை |
| `OO_OP_BUYLIMIT` | 2 | வாங்கும் limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | விற்கும் limit (pending) |
| `OO_OP_BUYSTOP` | 4 | வாங்கும் stop (pending) |
| `OO_OP_SELLSTOP` | 5 | விற்கும் stop (pending) |
| `OO_OP_BALANCE` | 6 | Balance பதிவு (வர்த்தகம் செய்ய முடியாதது) |
| `OO_OP_CREDIT` | 7 | Credit பதிவு (வர்த்தகம் செய்ய முடியாதது) |

> Python-இல் `account_helper_pb2.OpenedOrderType.OO_OP_BUY` வழியாக மதிப்புகளை அணுகவும்.

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **Market மற்றும் pending ஒரே பட்டியலில்.** `order_type` அவற்றைப் பிரிக்கிறது: `OO_OP_BUY`/`OO_OP_SELL` நிரப்பப்பட்ட market order-கள்; `*LIMIT`/`*STOP` வகைகள் காத்திருக்கும் pending order-கள்.
* **வாங்கும் மற்றும் விற்கும் பக்கம்.** வாங்கும் பக்கம் = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; ஒற்றை மதிப்புகள் (1,3,5) விற்கும் பக்கம்.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** கணக்குப் பதிவுகள், வர்த்தகம் செய்யக்கூடிய order-கள் அல்ல — exposure-ஐக் கூட்டும்போது அவற்றைத் தவிர்க்கவும்.
* **`profit` floating** மற்றும் `swap`/`commision`-ஐ உள்ளடக்காது; உண்மையான carry செலவுக்கு அவற்றைச் சேர்க்கவும்.
* **Proto எழுத்து:** commission புலம் `commision` (ஒற்றை s) — அப்படியே பயன்படுத்தவும்.
* **இலகுவான மாற்று:** [opened_orders_tickets](opened_orders_tickets.md) விரைவான polling-க்கு ticket எண்களை மட்டும் திருப்பி அளிக்கிறது.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) திறந்த order-களின் அட்டவணை

தற்போது திறந்த அனைத்தின் படிக்கக்கூடிய snapshot-ஐ அச்சிடுங்கள்.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'Symbol':<8} {'வகை':<10} {'Lots':>6} {'விலை':>10} {'லாபம்':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"மொத்த floating: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) என் bot-இன் order-கள் மட்டும்

ஒரு strategy திறந்த order-களைத் தனிமைப்படுத்த `magic_number`-ஆல் வடிகட்டுங்கள்.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} order(கள்), நிகர {floating:+.2f}")
    return mine
```

### 3) Symbol வாரியான நிகர exposure

உங்கள் உண்மையான திசை exposure-ஐப் பார்க்க symbol வாரியாக குறியிடப்பட்ட lots-ஐத் தொகுங்கள் (market order-கள் மட்டும்).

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
        side = "நீண்ட" if lots > 0 else "குறுகிய" if lots < 0 else "சமம்"
        print(f"{sym:<8} {lots:+.2f} lots ({side})")
    return dict(net)
```

---

## ⚠️ கவனிக்க வேண்டியவை

* **Pending order-களுக்கு இன்னும் லாபம் இல்லை.** ஒரு `*LIMIT`/`*STOP` order நிரப்பப்படவில்லை — அதன் `profit` 0; அதை exposure-ஆக எண்ண வேண்டாம்.
* **Balance/credit வரிசைகளைத் தவிர்க்கவும்.** `OO_OP_BALANCE` / `OO_OP_CREDIT` இங்கு தோன்றும் ஆனால் வர்த்தகங்கள் அல்ல — lot/exposure கணக்கீட்டிலிருந்து அவற்றை விலக்குங்கள்.
* **SL/TP 0 என்றால் "அமைக்கப்படவில்லை"**, பூஜ்ய விலை அல்ல.
* **Snapshot.** பட்டியல் அழைப்பின் தருணத்தைப் பிரதிபலிக்கிறது; மாற்றங்களுக்கு நேரடியாகப் பதிலளிக்க [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)-ஐப் பயன்படுத்துங்கள்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **திறந்த order இல்லாத கணக்கு.** `order_infos` காலியாக இருக்கும்; அட்டவணை பிழையின்றி பூஜ்ய மொத்தத்தை அச்சிடும்.
* **ஒரு market order திறந்திருக்கும்போது.** புதிய ticket `order_type == OO_OP_BUY`/`OO_OP_SELL` மற்றும் நியாயமான `open_price`-உடன் தோன்றும்.
* **Magic வடிகட்டி.** வெவ்வேறு magic-களுடன் இரண்டு order-களைத் திறந்து, `my_orders()` பொருந்தும் ஒன்றை மட்டும் திருப்பி அளிக்கிறது என உறுதிப்படுத்துங்கள்.

---

## 📚 மேலும் பார்க்க

* [திறந்த Order Ticket-கள்](opened_orders_tickets.md)
* [Order வரலாறு](orders_history.md)
* [Order அனுப்புதல்](../4. Trading_Operations/order_send.md)

* **திரும்ப:** [Order-கள் மற்றும் வரலாறு — மேலோட்டம்](Orders_History.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
