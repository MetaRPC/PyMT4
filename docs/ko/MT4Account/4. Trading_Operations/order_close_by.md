# 반대 주문으로 청산

> 같은 심볼의 반대 방향 주문으로 주문을 청산해 한 번의 작업으로 헤지 포지션을 정리합니다.

**API 정보:**

* **저수준 API:** `MT4Account.order_close_by(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **페이로드:** `OrderCloseByData`

## 💬 핵심만 보기

* **무엇인가요?** 같은 심볼에서 반대 방향 주문을 서로 상계해 청산합니다.
* **왜 필요한가요?** 같은 심볼의 매수 및 매도 헤지 포지션를 각 주문별로 청산하지 않고 한 번의 작업으로 해제할 수 있습니다.
* **언제 쓰나요?** 한 심볼에 반대 방향 주문을 서로 상계할 때 사용합니다.

---

## 🎯 용도

* 반대 방향 ticket 두 개를 사용해 상계 청산 수행
* 한 번의 호출로 헤지 포지션 상계 청산
* 청산 가격 및 손익 확인

---

## 메서드 시그니처

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**페이로드 메시지:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `ticket_to_close` | `int` | 청산할 ticket입니다. |
| `opposite_ticket_closing_by` | `int` | 청산에 사용할 반대 방향 ticket입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `OrderCloseByData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `close_price` | `float` | 상계 청산 가격 |
| `profit` | `float` | 작업으로 실현된 손익 |
| `close_time` / `close_time_utc` | `datetime` | 청산 시각 (서버 시간 / UTC) |

---

## 🧩 참고 사항과 팁

* **같은 심볼에서 방향이 반대인 주문이어야 합니다.** 같은 종목의 BUY와 SELL 주문을 상계 청산합니다.
* **ticket 순서가 중요합니다.** `ticket_to_close`는 청산할 주문이고 `opposite_ticket_closing_by`는 상계에 사용할 반대 주문입니다.
* **브로커마다 지원이 다릅니다.** 모든 브로커가 상계 청산을 지원하는 것은 아니며 헤지 거래도 허용되어야 합니다. 지원되지 않는 환경에서는 `ApiExceptionMT4`가 발생합니다.
* **대안:** 상계 청산을 사용할 수 없다면 [order_close_delete](order_close_delete.md)로 각 주문을 따로 청산하세요.
* **시장이 열려 있어야 합니다.** 세션이 닫혀 있으면 `ERR_MARKET_CLOSED` (132)가 발생합니다.

---

## 🔗 사용 예제

### 1) 다른 주문으로 한 주문 청산

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"#{opposite} 주문으로 #{ticket} 청산: 손익={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) 심볼의 헤지 포지션 상계 청산

같은 심볼의 매수 주문과 매도 주문을 찾아 상계 청산합니다.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} 헤지 포지션 상계 청산 완료: 손익={res.profit:+.2f}")
        return res
    print(f"{symbol}에 반대 방향 주문 쌍이 없습니다")
```

---

## ⚠️ 주의할 점

* **실제로 반대 방향인 주문 쌍이어야 합니다.** 같은 심볼이어야 하며 방향이 다르면 요청이 거부됩니다.
* **헤지 거래가 비활성화되어 있을 수 있습니다.** 헤지 거래나 상계 청산을 허용하지 않는 브로커에서는 `ApiExceptionMT4`가 발생합니다. [order_close_delete](order_close_delete.md)를 사용하세요.
* **시장 휴장.** 세션이 닫혀 있으면 `ERR_MARKET_CLOSED` (132)가 발생합니다.
* **오류 코드를 반환하지 않고 예외를 발생시킵니다.** `try/except`로 감싸세요.

---

## 🧪 테스트 제안

* **정상 경로 (시장 개장, 헤지 거래 허용).** 한 심볼에 BUY와 SELL 0.01을 열고 `order_close_by`를 호출한 뒤 두 주문이 [opened_orders](../2. Orders_History/opened_orders.md)에서 사라지는지 확인합니다.
* **미지원 환경.** 헤지 거래를 지원하지 않는 브로커에서 호출 시 아무 동작 없이 끝나지 않고 예외가 발생하는지 확인합니다.
* **결과 필드.** 성공 시 `close_price`와 `close_time`에 값이 채워지는지 확인합니다.

---

## 📚 관련 문서

* [주문 전송](order_send.md)
* [주문 청산 / 삭제](order_close_delete.md)
* [주문 수정](order_modify.md)

* **돌아가기:** [거래 작업 — 개요](Trading_Operations.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
