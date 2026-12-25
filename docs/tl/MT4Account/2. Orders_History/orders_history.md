# History ng mga Order

> Mga sarado (historical) na order sa isang saklaw ng oras, may paging at sort mode — ang trade log mo.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.orders_history(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Ang listahan ng mga saradong order sa isang time window, bawat isa ay may open/close price at oras at realized profit.
* **Bakit mo ito kailangan.** Reporting, P/L analysis, win-rate stats, validation ng strategy.
* **Kailan gagamitin.** Pagkatapos ng mga session, o anumang oras na ia-audit mo kung ano talaga ang nangyari.

---

## 🎯 Layunin

* Mga saradong order sa isang saklaw ng petsa
* Open/close price, open/close time, realized profit bawat order
* Pagination para sa malalaking history (`total_count`, `next_page_token`)
* Piliin ang sort order

---

## Lagda ng method

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message (mga pangunahing field):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // simula ng window
  Timestamp input_to = 3;          // dulo ng window
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload message:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto spelling (iisang s)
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 Input

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | Sort order; default `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime, opsyonal | Simula ng window (UTC). |
| `to_time` | datetime, opsyonal | Dulo ng window (UTC). |
| `page_number` | int, opsyonal | Zero-based page index. |
| `items_per_page` | int, opsyonal | Laki ng page. |
| `deadline` | datetime, opsyonal | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, opsyonal | Itakda para i-abort ang request. |

---

## ⬆️ Output — `OrdersHistoryData`

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | Ang mga saradong order para sa page na ito |
| `total_count` | `int` | Kabuuang order na tumutugma sa query (sa lahat ng page) |
| `next_page_token` | `str` | Token/cursor para sa susunod na page (kung paging ayon sa token) |

Bawat `HistoryOrderInfo` (nagdaragdag ng close fields sa hugis ng open-order):

| Field | Uri sa Python | Paglalarawan |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ng order |
| `symbol` | `str` | Symbol |
| `order_type` | `OpenedOrderType` (`int`) | Operation (`OO_OP_*`) |
| `lots` | `float` | Volume |
| `open_price` / `close_price` | `float` | Presyo ng entry / exit |
| `stop_loss` / `take_profit` | `float` | Presyo ng SL / TP (0 kung hindi nakatakda) |
| `profit` | `float` | Realized profit (hindi kasama ang swap/commission) |
| `swap` / `commision` | `float` | Mga gastos (tandaan ang proto spelling na `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Oras ng entry / exit |
| `magic_number` | `int` | Expert/magic id |
| `comment` | `str` | Comment ng order |

---

## 🧱 Mga kaugnay na enum (mula sa proto)

### `EnumOrderHistorySortType` — input `sort_mode`

| Constant | Value | Kahulugan |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | Ayon sa open time, pataas |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | Ayon sa open time, pababa |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | Ayon sa close time, pataas |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | Ayon sa close time, pababa (default) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | Ayon sa ticket id, pataas |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | Ayon sa ticket id, pababa |

> Gumagamit ang `order_type` ng parehong `OpenedOrderType` (`OO_OP_*`) enum gaya ng [opened_orders](opened_orders.md).

---

## 🧩 Mga Tala at Tip

* **Limitahan ang window.** Ipasa ang parehong `from_time` at `to_time`; kung aalisin sila, ibabalik ang default page ng buong history.
* **Ang `total_count` ang nagpapatakbo ng paging.** Ito ang buong bilang ng tugma — mag-loop sa mga page habang `page_number * items_per_page < total_count`.
* **Ang net result bawat trade** ay `profit + swap + commision` (karaniwang negatibo ang mga gastos).
* **Mga balance/credit row.** Gaya ng sa mga bukas na order, maaaring lumabas ang `OO_OP_BALANCE`/`OO_OP_CREDIT` — laktawan sila para sa trade stats.
* **Mas mainam ang [trade_stats](../1. Account_Information/trade_stats.md) para sa mga ratio.** Kinukuwenta nito ang profit factor, win rate, at drawdowns para sa iyo; gamitin ang `orders_history` kapag kailangan mo ang raw rows.

---

## 🔗 Mga Halimbawa ng Paggamit

### 1) Huling 30 araw — talahanayan ng mga saradong trade

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} saradong order sa {days}d")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  net={net:+.2f}")
```

### 2) Realized P/L at win rate para sa isang window

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} trade | realized {realized:+.2f} | win rate {wr:.1f}%")
    return realized
```

### 3) Mag-page sa mahabang history

Gamitin ang `total_count` + `items_per_page` para lakarin ang bawat page.

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"nakuha {len(out)} / {res.total_count} order")
    return out
```

---

## ⚠️ Mga Dapat Iwasan

* **Hiwalay ang mga gastos.** Hindi kasama sa `profit` ang `swap`/`commision` — idagdag sila para sa tunay na net.
* **Kailangan ang window para sa makabuluhang resulta.** Kung walang `from_time`/`to_time`, makukuha mo ang default page, hindi ang "lahat".
* **Mga hangganan ng page.** Huminto kapag nakolekta mo na ang `total_count` (o kapag walang lamang page ang bumalik) para maiwasan ang infinite loop.
* **Proto spelling:** `commision` (iisang s).

---

## 🧪 Mga Mungkahi sa Pagsubok

* **Kilalang window.** Sa demo account na may history, `len(orders_info) <= total_count` at ang mga timestamp ay nasa loob ng `[from_time, to_time]`.
* **Round-trip.** Magbukas tapos magsara ng order, tapos mag-query ng window na sakop ang ngayon — lumalabas ang ticket na may `close_time` at realized `profit`.
* **Paging.** Kapag mas maliit ang `items_per_page` kaysa `total_count`, ang pinagsamang mga page ay katumbas ng buong set nang walang duplicate.

---

## 📚 Tingnan din

* [Mga Bukas na Order](opened_orders.md)
* [Mga Ticket ng Bukas na Order](opened_orders_tickets.md)
* [Trade Statistics](../1. Account_Information/trade_stats.md)

* **Bumalik sa:** [Mga Order at History — Pangkalahatang-ideya](Orders_History.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
