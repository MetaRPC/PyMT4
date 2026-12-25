# 시세 이력 (OHLC)

> 지정 기간의 심볼과 시간 단위별 OHLC 캔들 이력을 제공합니다. 차트, 지표, 백테스트에 사용할 수 있습니다.

**API 정보:**

* **저수준 API:** `MT4Account.quote_history(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **페이로드:** `QuoteHistoryData`

## 💬 핵심만 보기

* **무엇인가요?** `from_time`과 `to_time` 사이에 지정한 시간 단위로 심볼 하나의 OHLC 캔들 목록을 반환합니다.
* **왜 필요한가요?** 차트 작성, 지표 (SMA / ATR 등), 백테스트에 사용합니다.
* **언제 쓰나요?** 실시간 단일 가격 대신 캔들 데이터가 필요한 분석에 사용합니다.

---

## 🎯 용도

* 시간 단위별 OHLC 캔들 (M1 … MN1)
* 시작 및 종료 시각으로 범위 지정
* 캔들별 틱 거래량 및 Spread
* 지표, 차트, 백테스트에 데이터 제공

---

## 메서드 시그니처

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase에 유의
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**페이로드 메시지:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbol` | `str` | 심볼 이름입니다. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | 캔들 시간 단위 (`QH_PERIOD_*`)입니다. |
| `from_time` | datetime | 조회 범위의 시작 시각 (UTC)입니다. |
| `to_time` | datetime | 조회 범위의 종료 시각 (UTC)입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` 캔들 목록:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | 캔들 시작 시각 (서버 시간 / UTC) |
| `open` / `high` / `low` / `close` | `float` | OHLC 가격 |
| `tick_volume` | `int` | 캔들 내 틱 수 |
| `real_volume` | `int` | 실제 거래량 (브로커가 제공하지 않으면 0) |
| `spread` | `int` | 캔들의 Spread (포인트 단위) |
| `symbol` | `str` | 심볼 |
| `index` | `int` | 시계열 내 캔들 인덱스 |

---

## 🧱 관련 enum (proto 정의)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — 입력 `timeframe`

| 상수 | 의미 |
|----------|---------|
| `QH_PERIOD_M1` | 1분 |
| `QH_PERIOD_M5` | 5분 |
| `QH_PERIOD_M15` | 15분 |
| `QH_PERIOD_M30` | 30분 |
| `QH_PERIOD_H1` | 1시간 |
| `QH_PERIOD_H4` | 4시간 |
| `QH_PERIOD_D1` | 1일 |
| `QH_PERIOD_W1` | 1주 |
| `QH_PERIOD_MN1` | 1개월 |

 > `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`을 통해 접근합니다. (주의: 이 enum은
 > 메서드에서 요구하는 `market_info` enum이며, 별도 `quote_history` 모듈의 이름이 비슷한
> `QHB_PERIOD_*` enum과 다릅니다.)

---

## 🧩 참고 사항과 팁

* **올바른 enum을 사용하세요.** 이 메서드는 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`)을 요구합니다. 다른 모듈의 값을 전달하면 일치하지 않습니다.
* **`from_time`과 `to_time`은 필수입니다.** UTC datetime을 전달하며, 지정한 범위에 따라 반환되는 캔들 수가 정해집니다.
* **`tick_volume`과 `real_volume`의 차이.** 외환 시장에서는 대부분의 브로커가 틱 거래량을 제공하며 `real_volume`은 흔히 0입니다.
* **캔들은 `time` 순으로 정렬됩니다.** `index`는 시계열에서의 위치입니다.
* **실시간 단일 가격은** [quote](quote.md)를, 실시간 스트림은 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)을 사용하세요.

---

## 🔗 사용 예제

### 1) 최근 N시간의 캔들 가져오기

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"H1 캔들 {len(bars)}개")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} 틱 거래량={b.tick_volume}")
    return bars
```

### 2) 종가 단순 이동 평균

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) 평균 일중 범위 (최근 14일)

일봉을 사용해 ATR 방식으로 변동성을 간단히 확인합니다.

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ 주의할 점

* **시간 단위 enum을 혼동하지 마세요.** 다른 모듈의 `QHB_PERIOD_*`가 아니라 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*`를 사용하세요.
* **조회 범위가 너무 넓을 수 있습니다.** 짧은 시간 단위로 긴 기간을 요청하면 캔들이 많이 반환됩니다. 필요한 기간만 지정하세요.
* **마지막 캔들은 미완성일 수 있습니다.** 가장 최근 캔들이 아직 생성 중일 수 있으므로 확정값으로 취급하지 마세요.
* **결과가 비어 있을 수 있습니다.** 주말, 휴일 또는 세션 외 기간에는 캔들이 없거나 적을 수 있으므로 인덱싱 전에 확인하세요.

---

## 🧪 테스트 제안

* **정상 경로.** 최근 48시간 H1 요청에서 적절한 수의 캔들이 반환되고 `high >= low`, `low <= close <= high`인지 확인합니다.
* **정렬 순서.** 캔들의 `time`이 오름차순이고 마지막 캔들 시각이 현재와 가까운지 확인합니다.
* **시간 단위별 결과 수.** 14일 D1 요청은 거래일 기준 약 10~14개 캔들을 반환하며 H1보다 훨씬 적은지 확인합니다.

---

## 📚 관련 문서

* [시세](quote.md)
* [여러 심볼 시세](quote_many.md)
* [심볼 틱 스트림](../5. Streaming_Methods/on_symbol_tick.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
