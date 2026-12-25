# 주문 수정

> 기존 주문의 SL, TP, 예약 가격 또는 만료 시각을 변경합니다.

**API 정보:**

* **저수준 API:** `MT4Account.order_modify(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **페이로드:** `OrderModifyData`

## 💬 핵심만 보기

* **무엇인가요?** 기존 주문의 SL/TP를 수정하고 예약 주문의 경우 진입 가격 및 만료 시각도 변경합니다.
* **왜 필요한가요?** 주문을 청산하지 않고 관리할 수 있습니다. 트레일링 스톱, 손익분기점 조정, 예약 가격 변경 등에 사용합니다.
* **언제 쓰나요?** 손실 제한 값이나 예약 가격을 조정할 때 사용합니다. MT4Sugar의 `modify_sl_tp_by_price` / `modify_sl_tp_by_pips`가 이 메서드를 감쌉니다.

---

## 🎯 용도

* 열린 주문의 SL / TP 변경
* 예약 주문 가격 변경
* 예약 주문 만료 시각 변경

---

## 메서드 시그니처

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

**요청 메시지:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // 예약 주문 가격
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**페이로드 메시지:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `order_ticket` | `int` | 수정할 ticket입니다. |
| `new_price` | float, 선택 사항 | 새 예약 주문 가격입니다 (체결된 시장가 주문에서는 무시됩니다). |
| `new_stop_loss` | float, 선택 사항 | 새 SL 가격입니다. |
| `new_take_profit` | float, 선택 사항 | 새 TP 가격입니다. |
| `new_expiration` | datetime, 선택 사항 | 새 만료 시각입니다 (예약 주문). |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `OrderModifyData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | 변경 사항이 적용되면 True |

> 실패하면 `ApiExceptionMT4`가 발생합니다. 예를 들어 SL/TP가 너무 가까우면 `ERR_INVALID_STOPS` (130), 변경 사항이 없거나 주문이 시장 가격에 너무 가까우면 `ERR_NO_RESULT` / `ERR_TRADE_MODIFY_DENIED` (145)가 발생할 수 있습니다.

---

## 🧩 참고 사항과 팁

* **핍 단위 거리가 아니라 가격을 전달합니다.** `new_stop_loss` / `new_take_profit`은 절대 가격입니다. pip에서 직접 변환하거나 MT4Sugar의 `modify_sl_tp_by_pips`를 사용하세요.
* **변경할 항목만 전달하세요.** 수정할 필드만 지정하고 나머지는 `None`으로 둡니다.
* **최소 손절 거리를 지키세요.** 새 SL/TP는 가격에서 최소 `TradeStopsLevel` 포인트 이상 떨어져야 합니다 ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md) 참고).
* **예약 주문과 시장가 주문의 차이.** `new_price` / `new_expiration`은 예약 주문에만 의미가 있습니다. 체결된 시장가 주문에서는 SL/TP를 수정하세요.
* **일부 브로커에서는 변경 사항이 없으면 오류가 발생합니다.** 기존 값 그대로 전달하면 성공 처리되지 않고 예외가 발생할 수 있으므로 실제 변경이 있을 때만 호출하세요.

---

## 🔗 사용 예제

### 1) 주문의 SL 및 TP 설정

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("수정 완료" if res.order_was_modified else "변경 사항 없음")
    return res.order_was_modified
```

### 2) 트레일링 스톱 (SL만 이동)

가격이 오를 때 롱 포지션의 손절 가격을 단계적으로 올립니다.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY 주문 기준
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) 예약 주문 가격 변경

대기 중인 BUY LIMIT 주문을 새 가격으로 이동합니다.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ 주의할 점

* **절대 가격을 전달합니다.** SL / TP / price는 거리가 아니라 가격이므로 호출 전에 값을 계산하세요.
* **손절 가격이 너무 가까운 경우.** `TradeStopsLevel`을 위반하면 `ERR_INVALID_STOPS` (130)가 발생합니다.
* **값 변경이 없는 호출.** 동일한 값을 다시 보내면 예외 (`ERR_TRADE_MODIFY_DENIED` 145 / 결과 없음)가 발생할 수 있으므로 미리 방지하세요.
* **오류 코드를 반환하지 않고 예외를 발생시킵니다.** 실패 가능성이 있는 호출은 `try/except`로 감싸세요.

---

## 🧪 테스트 제안

* **정상 경로 (시장가 주문 열림).** 미결 주문의 SL/TP를 수정하면 `order_was_modified == True`가 반환되고 새 값이 [opened_orders](../2. Orders_History/opened_orders.md)에 표시되는지 확인합니다.
* **SL 간격 부족.** `TradeStopsLevel` 안쪽에 stop을 설정하면 `ERR_INVALID_STOPS` (130)가 발생하는지 확인합니다.
* **변경 사항 없음.** 같은 SL/TP를 다시 설정하면 False를 반환하거나 예외가 발생할 수 있습니다. 두 경우 모두 코드가 처리하는지 확인합니다.

---

## 📚 관련 문서

* [주문 전송](order_send.md)
* [주문 청산 / 삭제](order_close_delete.md)
* [미결 주문](../2. Orders_History/opened_orders.md)

* **돌아가기:** [거래 작업 — 개요](Trading_Operations.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
