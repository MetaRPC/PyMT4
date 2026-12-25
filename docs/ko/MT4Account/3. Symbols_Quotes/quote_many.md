# 여러 심볼 시세

> 한 번의 요청으로 여러 심볼의 최신 시세를 가져옵니다.

**API 정보:**

* **저수준 API:** `MT4Account.quote_many(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **페이로드:** `QuoteManyData`

## 💬 핵심만 보기

* **무엇인가요?** 여러 시세를 묶어서 조회합니다. 한 번 호출하면 요청한 심볼마다 `QuoteData`를 반환합니다.
* **왜 필요한가요?** [quote](quote.md)를 N번 따로 호출하는 대신 여러 심볼을 한 번의 요청으로 조회할 수 있습니다.
* **언제 쓰나요?** 대시보드, 멀티 심볼 전략, 상관관계 및 Spread 검색에 사용합니다.

---

## 🎯 용도

* 심볼 목록의 시세를 한 번에 조회
* [quote](quote.md)를 반복 호출하는 것보다 요청 횟수가 적음
* 단일 quote와 동일한 심볼별 필드 제공

---

## 메서드 시그니처

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**페이로드 메시지:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // 심볼마다 QuoteData 하나
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbols` | `list[str]` | 심볼 이름 목록 (예: `["EURUSD", "GBPUSD"]`)입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `QuoteManyData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | 요청한 심볼별 시세 항목 하나 |

각 `QuoteData`에는 `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc`가 있습니다. 필드 설명은 [quote](quote.md)를 참고하세요.

---

## 🧩 참고 사항과 팁

* **반복 호출 대신 이 메서드를 사용하세요.** 여러 심볼을 조회할 때 `quote`를 N번 호출하는 대신 `quote_many`를 한 번 호출하면 요청 횟수를 줄이고 같은 시점의 스냅샷을 얻을 수 있습니다.
* **목록 위치가 아니라 `symbol`로 대조하세요.** 응답 순서가 요청 순서와 같다고 가정하지 말고 `q.symbol`을 기준으로 결과를 찾으세요.
* **단일 quote와 같은 구조입니다.** Spread는 `ask − bid`이며 시각은 protobuf Timestamp입니다.
* **심볼 목록 크기.** 여러 심볼을 요청할 수 있지만 실제 사용하는 심볼만 포함하세요.

---

## 🔗 사용 예제

### 1) 여러 시세를 dict로 정리

응답 순서와 관계없이 찾을 수 있도록 심볼을 기준으로 인덱싱합니다.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} Bid={bid} Ask={ask}")
    return by_symbol
```

### 2) Spread 기준으로 심볼 정렬

현재 진입 비용이 가장 낮거나 높은 종목을 찾습니다.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} Spread={sp:.5f}")
    return rows
```

### 3) 관심 목록 시세 갱신

대시보드 갱신을 위해 관심 목록 전체의 시세를 한 번에 가져옵니다.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (Bid {q.bid:.5f} / Ask {q.ask:.5f})")
```

---

## ⚠️ 주의할 점

* **응답 순서를 가정하지 마세요.** `q.symbol`로 결과를 매핑하세요. 응답 목록은 요청 순서와 다를 수 있으며 알 수 없는 심볼은 제외될 수 있습니다.
* **실시간 스트림이 아닌 스냅샷입니다.** 연속 갱신이 필요하면 심볼 목록을 전달해 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)을 사용하세요.
* **심볼마다 Spread가 다릅니다.** 핍 크기가 서로 다른 종목을 비교할 때는 [symbol_params_many](symbol_params_many.md)를 참고해 핍 단위로 환산하세요.

---

## 🧪 테스트 제안

* **요청 범위.** 유효한 심볼 3개를 요청하면 최대 3개 시세가 반환되고 각 `symbol`이 요청 목록에 포함되는지 확인합니다.
* **응답 순서 무관성.** dict를 만든 뒤 응답 순서와 관계없이 심볼 이름으로 조회할 수 있는지 확인합니다.
* **단일 quote와 비교.** 동일 시점에 별도로 호출한 [quote](quote.md) 결과와 `quote_many` 항목이 틱 변동 범위 안에서 일치하는지 확인합니다.

---

## 📚 관련 문서

* [시세](quote.md)
* [시세 이력 (OHLC)](quote_history.md)
* [심볼 틱 스트림](../5. Streaming_Methods/on_symbol_tick.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
