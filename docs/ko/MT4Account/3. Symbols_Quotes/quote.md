# 시세

> 단일 심볼의 최신 시세를 가져옵니다. Bid, Ask, 당일 고가 / 저가, 시각을 포함합니다.

**API 정보:**

* **저수준 API:** `MT4Account.quote(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **페이로드:** `QuoteData`

## 💬 핵심만 보기

* **무엇인가요?** 단일 심볼의 현재 Bid / Ask, 세션 고가 / 저가, 시세 시각을 한 번 조회합니다.
* **왜 필요한가요?** 주문을 넣거나 관리하기 전에 시장 가격을 확인할 수 있습니다.
* **언제 쓰나요?** 시세를 한 번 조회할 때 사용합니다. 연속 시세 스트림이 필요하면 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)을 사용하세요.

---

## 🎯 용도

* 심볼의 현재 Bid / Ask
* 세션 고가 / 저가
* 시세 시각 (서버 시간 / UTC)
* Spread 계산 및 거래 가능 여부 확인

---

## 메서드 시그니처

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**페이로드 메시지:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // 세션 고가
  double low = 6;       // 세션 저가
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbol` | `str` | 심볼 이름 (예: `"EURUSD"`)입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `QuoteData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `symbol` | `str` | 심볼 |
| `bid` | `float` | 현재 Bid (Bid 가격에 매도) |
| `ask` | `float` | 현재 Ask (Ask 가격에 매수) |
| `high` / `low` | `float` | 세션 고가 / 저가 |
| `date_time` / `date_time_utc` | `datetime` | 시세 시각 (서버 시간 / UTC) |

---

## 🧩 참고 사항과 팁

* **Spread = `Ask − Bid`입니다.** 가격 단위로 계산되며 핍 단위로 나타내려면 심볼의 핍 크기로 나누세요.
* **매수는 Ask 가격에, 매도는 Bid 가격에 체결됩니다.** 시장가 매수는 `ask` 부근, 시장가 매도는 `bid` 부근에서 체결되므로 Spread가 진입 시 발생하는 즉시 비용입니다.
* **시간 필드는 `time`이 아니라 `date_time`입니다.** protobuf Timestamp이므로 `.ToDatetime()`으로 변환하세요.
* **호출 한 번에 심볼 하나를 조회합니다.** 여러 심볼은 [quote_many](quote_many.md)를, 실시간 스트림은 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)을 사용하세요.
* **Market Watch 확인.** 브로커가 시세를 반환하지 않으면 먼저 심볼을 선택해야 할 수 있습니다. [symbol_select](symbol_select.md)를 참고하세요.

---

## 🔗 사용 예제

### 1) Bid / Ask / Spread 확인

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: Bid={q.bid:.5f} Ask={q.ask:.5f} Spread={spread:.5f}")
    return q
```

### 2) Spread가 좁을 때만 거래

진입 전에 호출하는 보호 로직입니다. 뉴스 발표나 유동성이 낮은 시간처럼 Spread가 비정상적으로 넓으면 진입을 건너뜁니다.

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: Spread {spread:.5f} > {max_spread:.5f} — 진입을 건너뜁니다")
        return False
    return True

# 사용 예: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) 오늘 가격 범위에서 현재 위치 확인

세션 고가 / 저가 범위 안에서 현재 mid 가격의 위치를 계산합니다 (0% = 저가, 100% = 고가).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: 중간값={mid:.5f}, 범위 [{q.low:.5f}, {q.high:.5f}] 중 {pct:.0f}% 지점")
    return pct
```

---

## ⚠️ 주의할 점

* **실시간 스트림이 아닌 스냅샷입니다.** 시세는 호출 시점의 가격입니다. 짧은 간격으로 반복 조회하지 말고 실시간 갱신에는 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)을 사용하세요.
* **Spread는 가격 단위입니다.** 심볼 간 비교 전 [symbol_params_many](symbol_params_many.md)를 참고해 핍 크기로 나누어 핍 단위로 환산하세요.
* **선택되지 않은 심볼.** 일부 브로커에서는 심볼을 Market Watch에 추가하기 전까지 오류 또는 빈 시세를 반환합니다.

---

## 🧪 테스트 제안

* **정상 경로.** `ask >= bid`이고 두 값이 모두 양수인지, 세션 중 `low <= bid <= high`가 대체로 성립하는지 확인합니다.
* **알 수 없는 심볼.** 존재하지 않는 이름에 대해 조용히 0을 반환하는 대신 `ApiExceptionMT4`가 발생하는지 확인합니다.
* **Spread 제한.** 작은 `max_spread`에서는 `spread_ok()`가 False를, 충분히 큰 값에서는 True를 반환하는지 확인합니다.

---

## 📚 관련 문서

* [여러 심볼 시세](quote_many.md)
* [시세 이력 (OHLC)](quote_history.md)
* [심볼 틱 스트림](../5. Streaming_Methods/on_symbol_tick.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
