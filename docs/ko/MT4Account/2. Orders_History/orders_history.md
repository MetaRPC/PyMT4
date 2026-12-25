# 주문 이력

> 지정한 기간의 종료 주문 이력을 페이지 단위와 정렬 기준에 따라 가져옵니다. 거래 기록을 조회할 때 사용합니다.

**API 정보:**

* **저수준 API:** `MT4Account.orders_history(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **페이로드:** `OrdersHistoryData`

## 💬 핵심만 보기

* **무엇인가요?** 지정한 기간에 종료된 주문 목록입니다. 각 주문에는 진입 및 청산 가격과 시각, 실현 손익이 담깁니다.
* **왜 필요한가요?** 보고서 작성, 손익 분석, 승률 계산, 전략 검증에 활용합니다.
* **언제 쓰나요?** 세션이 끝난 뒤 실제 거래 결과를 점검할 때 사용합니다.

---

## 🎯 용도

* 지정 기간에 종료된 주문 조회
* 주문별 진입 / 청산 가격과 시각, 실현 손익
* 주문 이력이 많을 때 페이지 단위로 조회 (`total_count`, `next_page_token`)
* 정렬 기준 선택

---

## 메서드 시그니처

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

**요청 메시지 (주요 필드):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // 조회 구간 시작
  Timestamp input_to = 3;          // 조회 구간 종료
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**페이로드 메시지:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // protobuf 필드명의 철자를 그대로 유지합니다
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

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | 정렬 기준입니다. 기본값은 `HISTORY_SORT_BY_CLOSE_TIME_DESC`입니다. |
| `from_time` | datetime, 선택 사항 | 조회 구간의 시작 시각 (UTC)입니다. |
| `to_time` | datetime, 선택 사항 | 조회 구간의 종료 시각 (UTC)입니다. |
| `page_number` | int, 선택 사항 | 0부터 시작하는 페이지 번호입니다. |
| `items_per_page` | int, 선택 사항 | 페이지당 항목 수입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `OrdersHistoryData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | 현재 페이지에 포함된 종료 주문 |
| `total_count` | `int` | 모든 페이지에 걸친 검색 결과 총 주문 수 |
| `next_page_token` | `str` | 토큰 방식 페이지 조회 시 다음 페이지를 가리키는 토큰/커서 |

각 `HistoryOrderInfo` 항목 (미결 주문 형식에 청산 관련 필드가 추가됩니다):

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `ticket` | `int` | 주문 티켓 |
| `symbol` | `str` | 심볼 |
| `order_type` | `OpenedOrderType` (`int`) | 주문 유형 (`OO_OP_*`) |
| `lots` | `float` | 거래량 |
| `open_price` / `close_price` | `float` | 진입 / 청산 가격 |
| `stop_loss` / `take_profit` | `float` | SL / TP 가격 (미설정 시 0) |
| `profit` | `float` | 실현 손익 (swap / commission 제외) |
| `swap` / `commision` | `float` | 비용 (proto 필드명은 `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | 진입 / 청산 시각 |
| `magic_number` | `int` | Expert Advisor / 매직 넘버 ID |
| `comment` | `str` | 주문 메모 |

---

## 🧱 관련 enum (proto 정의)

### `EnumOrderHistorySortType` — 입력 `sort_mode`

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | 진입 시각 오름차순 |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | 진입 시각 내림차순 |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | 청산 시각 오름차순 |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | 청산 시각 내림차순 (기본값) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | 티켓 ID 오름차순 |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | 티켓 ID 내림차순 |

> `order_type`은 [opened_orders](opened_orders.md)와 같은 `OpenedOrderType` (`OO_OP_*`) enum을 사용합니다.

---

## 🧩 참고 사항과 팁

* **조회 기간을 지정하세요.** `from_time`과 `to_time`을 모두 전달하세요. 생략하면 전체 이력의 기본 페이지를 반환합니다.
* **`total_count`를 기준으로 페이지를 순회합니다.** 전체 검색 결과 수를 나타냅니다. `page_number * items_per_page < total_count`인 동안 다음 페이지를 요청하세요.
* **거래별 순손익**은 `profit + swap + commision`입니다 (비용은 보통 음수입니다).
* **잔액 / 크레딧 항목.** 미결 주문과 마찬가지로 `OO_OP_BALANCE` / `OO_OP_CREDIT`가 포함될 수 있습니다. 거래 통계를 계산할 때는 제외하세요.
* **비율 지표는 [trade_stats](../1. Account_Information/trade_stats.md)를 사용하세요.** 수익 팩터, 승률, 낙폭을 계산해 줍니다. 주문별 원본 데이터가 필요할 때 `orders_history`를 사용하세요.

---

## 🔗 사용 예제

### 1) 최근 30일 — 종료 거래 표

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"최근 {days}일 종료 주문: {hist.total_count}개")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f} → {o.close_price:.5f}  순손익={net:+.2f}")
```

### 2) 지정 기간 실현 P/L 및 승률

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"거래 {len(trades)}건 | 실현 손익 {realized:+.2f} | 승률 {wr:.1f}%")
    return realized
```

### 3) 긴 이력을 페이지 단위로 조회

`total_count`와 `items_per_page`를 사용해 전체 페이지를 순회합니다.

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
    print(f"주문 {len(out)} / {res.total_count}건을 가져왔습니다")
    return out
```

---

## ⚠️ 주의할 점

* **비용은 별도 필드입니다.** `profit`에는 `swap` / `commision`이 포함되지 않으므로 실제 순손익에 합산하세요.
* **의미 있는 결과를 위해 기간을 지정하세요.** `from_time` / `to_time`을 생략하면 전체 이력이 아니라 기본 페이지를 반환합니다.
* **페이지 순회 종료 조건.** 무한 반복을 막으려면 `total_count`만큼 가져왔거나 빈 페이지가 반환되면 멈추세요.
* **protobuf 필드명 철자:** 실제 이름은 `commision`입니다. 철자가 잘못된 것처럼 보여도 그대로 사용하세요.

---

## 🧪 테스트 제안

* **기간을 지정한 경우.** 이력이 있는 데모 계좌에서 `len(orders_info) <= total_count`이고 timestamp가 `[from_time, to_time]` 범위에 드는지 확인합니다.
* **주문 왕복 확인.** 주문을 열고 청산한 뒤 현재 시각을 포함하는 기간을 조회해 티켓, `close_time`, 실현 `profit`이 표시되는지 확인합니다.
* **페이지 조회.** `items_per_page`를 `total_count`보다 작게 설정했을 때 페이지들을 합친 결과가 중복 없이 전체 결과와 일치하는지 확인합니다.

---

## 📚 관련 문서

* [미결 주문](opened_orders.md)
* [미결 주문 티켓 목록](opened_orders_tickets.md)
* [거래 통계](../1. Account_Information/trade_stats.md)

* **돌아가기:** [주문 및 이력 — 개요](Orders_History.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
