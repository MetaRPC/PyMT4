# 심볼 파라미터

> 심볼별 소수 자릿수, 랏 제한, 손절 제한 거리, 틱 가치, 거래 모드 등의 규칙을 조회합니다. 단일 심볼 또는 전체 심볼을 대상으로 합니다.

**API 정보:**

* **저수준 API:** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **페이로드:** `SymbolParamsManyData`

## 💬 핵심만 보기

* **무엇인가요?** 주문 크기 설정, 반올림, 유효성 검사에 필요한 심볼별 매매 사양을 반환합니다.
* **왜 필요한가요?** 거래량과 가격을 정규화하고 브로커의 최소 손절 거리를 지키며 핍당 금액을 계산할 수 있습니다.
* **언제 쓰나요?** 주문 규모를 정하거나 전송하기 전에 사용합니다. 결과를 캐시하고 가끔 갱신하세요.

---

## 🎯 용도

* 거래량 최소 / 최대 / 증분 / 한도
* 소수 자릿수와 최소 가격 단위 (정밀도)
* 손절 제한 거리와 동결 거리 (SL/TP의 최소 간격)
* 틱 가치 / 틱 크기 / 계약 크기 (P/L 계산)
* 거래 모드, 체결 모드, 증거금 계산 모드
* 스왑, 증거금, 기준 통화 / 손익 통화 / 증거금 통화

---

## 메서드 시그니처

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // 심볼 하나 지정, 생략하거나 비우면 전체 심볼
}
```

**페이로드 메시지:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo`에는 필드 67개가 있으며 아래에는 거래에 관련된 필드를 정리했습니다.

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbol_name` | str, 선택 사항 | 심볼 하나로 범위를 제한합니다. 생략하면 전체 심볼을 조회합니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `SymbolParamsManyData`

`symbol_infos` — `SymbolParamsManyInfo` 목록입니다. 주요 필드 (PascalCase 이름에 유의):

**식별 정보 및 정밀도**

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `SymbolName` | `str` | 심볼 이름 |
| `Digits` | `int` | 가격 소수 자릿수 |
| `Point` | `float` | point 크기 (예: 0.00001) |
| `SymDescription` | `str` | 심볼 설명 |
| `Path` | `str` | Market Watch 경로 / 분류 |

**거래량 (랏)**

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | 주문별 최소 / 최대 랏 |
| `VolumeStep` | `float` | 랏 증분 |
| `VolumeLimit` | `float` | 심볼별 최대 총 거래량 (0 = 제한 없음) |

**거래 규칙**

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | 가격과 SL/TP 사이 최소 거리 (포인트) |
| `TradeFreezeLevel` | `int` | 가격 부근의 동결 거리 (포인트) |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | 허용되는 거래 유형 (전체 / 롱만 / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 체결 방식 |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | 증거금 계산 모드 |

**P/L 및 비용 계산**

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | 1랏 기준 틱당 금액 |
| `TradeTickSize` | `float` | 틱 한 단위의 가격 변동폭 |
| `TradeContractSize` | `float` | 랏당 단위 수 |
| `SwapLong` / `SwapShort` | `float` | 스왑 비율 |
| `MarginInitial` | `float` | 랏당 초기 증거금 |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | 심볼 통화 |

**가격** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) 필드도 편의를 위해 포함되어 있습니다.

---

## 🧱 관련 enum (proto 정의)

### `SP_ENUM_SYMBOL_TRADE_MODE` — `TradeMode` 필드

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | 거래 비활성화 |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | 롱 포지션만 허용 |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | 숏 포지션만 허용 |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | 청산만 허용 |
| `SYMBOL_TRADE_MODE_FULL` | 4 | 모든 거래 허용 |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — `TradeExeMode` 필드

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | 요청 기반 체결 |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | 즉시 체결 |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | 시장가 체결 |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | 거래소 체결 |

### `SP_ENUM_TRADE_CALC_MODE` — `TradeCalcMode` 필드

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | 외환 증거금 계산 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | 선물 증거금 계산 |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD 증거금 계산 |

> `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` 등을 통해 접근합니다.

---

## 🧩 참고 사항과 팁

* **필드명은 PascalCase입니다.** 대부분의 필드가 `Digits`, `Point`, `VolumeMin`, `TradeMode`처럼 대문자로 시작하며 API의 다른 snake_case 필드와 다릅니다.
* **손절 제한 거리의 단위는 핍이 아니라 포인트입니다.** `TradeStopsLevel`은 SL/TP 최소 거리를 포인트로 나타냅니다. `Point`를 사용해 변환하세요 (5자리 심볼에서는 1핍 = 10포인트).
* **정규화에 필요한 기준값입니다.** `VolumeMin/Max/Step`으로 랏을, `Digits` / `Point`로 가격을 반올림합니다. MT4Sugar의 `normalize_lot` / `normalize_price`도 이 값을 사용합니다.
* **한 심볼 또는 전체를 요청할 수 있습니다.** 단일 심볼은 `symbol_name`으로 지정하세요. 생략하면 데이터가 클 수 있는 전체 목록을 가져옵니다.
* **캐시해서 사용하세요.** 장중에는 거의 바뀌지 않으므로 한 번 조회해 재사용하고 가끔 갱신하면 됩니다.

---

## 🔗 사용 예제

### 1) 브로커 규칙에 맞춰 랏 정규화

원하는 거래량을 허용된 `[min, max]` 범위와 올바른 증분에 맞춰 반올림합니다.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) SL이 가격에서 충분히 떨어져 있는지 확인

주문을 보내기 전에 `TradeStopsLevel`과 비교해 stop 거리가 유효한지 검사합니다.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL 간격이 너무 가깝습니다: {sl_distance_price:.5f} < 최소 {min_distance:.5f}")
        return False
    return True
```

### 3) 랏당 핍 가치 계산

위험 기준으로 주문 규모를 정할 수 있도록 핍 한 단위의 P/L 금액을 계산합니다.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # 소수 자릿수가 5자리 또는 3자리인 심볼은 1핍 = 10포인트이고, 그 외에는 1핍 = 1포인트입니다
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: {lots}랏 기준 핍당 약 {value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ 주의할 점

* **snake_case가 아닌 PascalCase입니다.** `info.volume_min`이 아니라 `info.VolumeMin`을 사용하세요. 흔한 `AttributeError` 원인입니다.
* **포인트와 핍을 구분하세요.** `TradeStopsLevel`, `TradeFreezeLevel`, `Point`는 포인트 단위입니다. 핍 기준 SL/TP와 비교하기 전에 변환하세요.
* **`TradeStopsLevel`이 0일 수 있습니다.** 일부 브로커는 최소 거리가 없음을 0으로 표시합니다. 이 경우 SL/TP 위치 제한은 없지만 `Digits` 기준 정규화는 필요합니다.
* **전체 조회는 데이터가 클 수 있습니다.** `symbol_name`을 생략하면 모든 심볼을 반환하므로 하나만 필요할 때는 이름을 지정하세요.

---

## 🧪 테스트 제안

* **단일 심볼.** `symbol_params_many("EURUSD").symbol_infos`에 항목 하나가 있고 `SymbolName == "EURUSD"`인지 확인합니다.
* **정규화.** `normalize_lot(..., 0.0234)`가 `[VolumeMin, VolumeMax]` 안에 있고 `VolumeStep`의 배수인 값을 반환하는지 확인합니다.
* **전체 심볼.** `symbol_name`을 생략했을 때 여러 항목이 반환되고 각 항목의 `Digits`와 `VolumeStep`이 양수인지 확인합니다.

---

## 📚 관련 문서

* [Tick 가치 및 크기](tick_value_with_size.md)
* [심볼 목록](symbols.md)
* [시세](quote.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
