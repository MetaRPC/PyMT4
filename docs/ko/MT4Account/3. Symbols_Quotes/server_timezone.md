# 서버 시간대

> 거래 서버의 시간대 및 UTC 오프셋을 제공합니다. 타임스탬프와 세션 시각을 브로커 시간에 맞출 수 있습니다.

**API 정보:**

* **저수준 API:** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **페이로드:** `ServerTimezoneData`

## 💬 핵심만 보기

* **무엇인가요?** 브로커 서버의 UTC 오프셋과 시간대 표시명 및 오프셋 정보의 출처를 반환합니다.
* **왜 필요한가요?** 서버 타임스탬프는 브로커 시간 기준입니다. 이 오프셋으로 UTC 시각으로 변환하고 거래 세션 시각을 계산할 수 있습니다.
* **언제 쓰나요?** 시각을 표시하거나 세션 일정을 설정할 때, 서버 시간과 UTC를 비교할 때 사용합니다.

---

## 🎯 용도

* 서버의 UTC 오프셋 (초)
* 서버 / 시간대 표시명
* 오프셋 출처 및 검증 정보

---

## 메서드 시그니처

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message ServerTimezoneRequest {
}
```

**페이로드 메시지:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // 서버 / 시간대 표시명
  int32 utc_offset_seconds = 2;       // UTC 기준 오프셋 (초)
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: 오프셋을 확인한 방법
  Timestamp validated_utc = 4;        // 오프셋을 마지막으로 검증한 시각 (UTC)
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `ServerTimezoneData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `server` | `str` | 서버 / 시간대 표시명 |
| `utc_offset_seconds` | `int` | UTC 기준 오프셋 (초) (예: 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | 오프셋을 확인한 방법 (아래 enum 참고) |
| `validated_utc` | `datetime` | 오프셋을 마지막으로 검증한 시각 (protobuf Timestamp — `.ToDatetime()` 사용) |

---

## 🧱 관련 enum (proto 정의)

### `SERVER_TIMEZONE_SOURCE` — `source` 필드

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | 출처를 알 수 없음 |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | 서버에서 실시간으로 읽은 오프셋 |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | 마지막으로 검증된 오프셋 (캐시) |

> `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`를 통해 접근합니다.

---

## 🧩 참고 사항과 팁

* **오프셋 단위는 초입니다.** 시간을 구하려면 3600으로 나누세요 (예: `3600 → UTC+1`, `10800 → UTC+3`).
* **서버 시간과 UTC.** `account_summary`는 `server_time`과 `server_time_utc`를 모두 반환합니다. 이 메서드에서는 서버 타임스탬프를 직접 변환할 때 필요한 오프셋을 가져옵니다.
* **DST.** 많은 FX 서버는 일광 절약 시간에 따라 오프셋이 바뀝니다. 오프셋을 고정값으로 두지 말고 세션 시작 시 조회하세요.
* **세션 중에는 거의 바뀌지 않습니다.** 한 번 조회해 캐시하고 매일 또는 재연결 시 갱신하세요.

---

## 🔗 사용 예제

### 1) 서버 오프셋 출력

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}초)  출처={tz.source}")
    return tz
```

### 2) 서버 시간 ↔ UTC 변환

오프셋을 이용해 서버 타임스탬프를 UTC로 변환하거나 반대로 변환합니다.

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) 서버 시간 기준 주말인지 확인

브로커의 주간 거래 일정을 기준으로 거래를 제한합니다.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # 서버 시간 기준 토요일 / 일요일
```

---

## ⚠️ 주의할 점

* **단위는 시간이 아니라 초입니다.** 표시하기 전에 `utc_offset_seconds`를 변환하세요.
* **DST에 따른 변경.** 브로커는 일광 절약 시간에 따라 바뀔 수 있으므로 여러 날 동안 오프셋을 그대로 캐시하지 마세요.
* **세션 시각 계산.** 거래 세션과 날짜가 바뀌는 시각은 서버 시간 기준. UTC 기준 일정과 비교하기 전에 변환하세요.

---

## 🧪 테스트 제안

* **정상 경로.** `utc_offset_seconds`가 타당한 값 (보통 1800의 배수)이고 `server`가 비어 있지 않은지 확인합니다.
* **일관성.** `account_summary().server_time`과 `server_time_utc`의 차이가 대략 `utc_offset_seconds`와 일치하는지 확인합니다.
* **왕복 변환.** `utc_to_server(server_to_utc(dt))`가 원래 datetime을 반환하는지 확인합니다.

---

## 📚 관련 문서

* [계정 요약](../1. Account_Information/account_summary.md)
* [시세 이력 (OHLC)](quote_history.md)
* [심볼 목록](symbols.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
