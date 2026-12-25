# 주문 청산 / 삭제

> 한 번의 호출로 시장가 주문을 전부 또는 일부 청산하거나 예약 주문을 삭제합니다.

**API 정보:**

* **저수준 API:** `MT4Account.order_close_delete(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **페이로드:** `OrderCloseDeleteData`

## 💬 핵심만 보기

* **무엇인가요?** 체결된 시장가 주문을 전부 또는 일부 청산하거나 대기 중인 예약 주문을 삭제합니다. 주문 유형에 따라 서버가 작업을 선택합니다.
* **왜 필요한가요?** 포지션 청산, 일부 수익 실현, 예약 주문 취소에 사용합니다.
* **언제 쓰나요?** 손익 실현, 포지션 일부 청산, 정리 작업에 사용합니다. MT4Sugar의 `close` / `close_all` / `cancel_pendings`가 이 메서드를 감쌉니다.

---

## 🎯 용도

* 시장가 주문 전체 청산
* 시장가 주문 일부 청산 (`lots` 지정)
* 예약 주문 삭제
* `mode`에서 수행된 작업 확인

---

## 메서드 시그니처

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

**요청 메시지:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // 부분 청산할 랏 수, 전체 청산 시 생략
  double closing_price = 3;   // 시장가 청산 가격 (선택 사항)
  int32 slippage = 4;
}
```

**페이로드 메시지:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // 수행된 작업
  string history_order_comment = 2;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `order_ticket` | `int` | 청산하거나 삭제할 ticket입니다. |
| `lots` | float, 선택 사항 | 청산할 랏 수 (부분 청산)입니다. 전체 청산 시 생략합니다. |
| `closing_price` | float, 선택 사항 | 시장가 주문의 청산 가격입니다. |
| `slippage` | int, 선택 사항 | 최대 허용 슬리피지 (포인트 단위)입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `OrderCloseDeleteData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | 시장가 주문 청산 또는 예약 주문 삭제 여부 |
| `history_order_comment` | `str` | 이력 / 청산 결과 설명 |

---

## 🧱 관련 enum (proto 정의)

### `OrderCloseDeleteMode` — `mode` 필드

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | 시장가 주문을 청산함 |
| `OCD_PENDING_ORDER` | 1 | 예약 주문을 삭제함 |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`를 통해 접근합니다.

---

## 🧩 참고 사항과 팁

* **한 메서드로 두 작업을 처리합니다.** 청산과 삭제 중 무엇을 할지 직접 지정하지 않습니다. 서버가 주문 유형에 따라 결정하고 `mode`에 결과를 표시합니다.
* **부분 청산.** 주문 거래량보다 작은 `lots`를 지정하면 나머지는 별도의 ticket으로 열린 상태를 유지합니다.
* **예약 주문 삭제에서는 `lots`를 무시합니다.** 예약 주문 전체가 삭제됩니다.
* **시장가 주문을 청산하려면 시장이 열려 있어야 합니다.** 주말 또는 휴장 중에는 `ERR_MARKET_CLOSED` (132)가 발생합니다.
* **여러 주문 일괄 처리.** 여러 주문을 청산할 때는 직접 반복 호출하는 대신 MT4Sugar의 `close_all` / `cancel_pendings`를 사용하세요.

---

## 🔗 사용 예제

### 1) 주문 전체 청산

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "시장가 청산" if res.mode == 0 else "예약 주문 삭제"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) 일부 청산 (규모 축소)

포지션의 절반을 청산하고 나머지는 유지합니다.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half}랏 청산, 나머지는 유지")
```

### 3) 심볼의 주문 모두 청산

미결 주문을 가져와 해당 심볼의 ticket을 하나씩 청산합니다.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"#{o.ticket} 청산 완료")
            except Exception as e:
                print(f"#{o.ticket} 청산 실패: {e}")
```

---

## ⚠️ 주의할 점

* **시장 휴장.** 세션이 닫힌 동안 시장가 주문을 청산하면 `ERR_MARKET_CLOSED` (132)가 발생합니다. 예약 주문은 보통 삭제할 수 있습니다.
* **부분 청산 제한.** `lots`는 심볼의 거래량 증분을 따라야 하며 주문 거래량보다 작거나 같아야 합니다.
* **오류 코드를 반환하지 않고 예외를 발생시킵니다.** 실패 가능성이 있는 호출은 `try/except`로 감싸세요.
* **이미 청산된 주문.** 존재하지 않는 ticket을 청산하면 예외가 발생하므로 정리 반복문에서 이를 처리하세요.

---

## 🧪 테스트 제안

* **왕복 확인 (시장 개장 중).** [order_send](order_send.md)로 주문한 뒤 `order_close_delete`를 호출해 `mode == OCD_MARKET_ORDER`인지, ticket이 [opened_orders](../2. Orders_History/opened_orders.md)에서 사라지는지 확인합니다.
* **예약 주문 삭제.** 예약 주문을 설정한 뒤 삭제하고 `mode == OCD_PENDING_ORDER`인지 확인합니다.
* **부분 청산.** 0.02 포지션을 일부 청산한 뒤 0.01이 남아 있는지 확인합니다.

---

## 📚 관련 문서

* [주문 전송](order_send.md)
* [주문 수정](order_modify.md)
* [주문 상호 청산](order_close_by.md)

* **돌아가기:** [거래 작업 — 개요](Trading_Operations.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
