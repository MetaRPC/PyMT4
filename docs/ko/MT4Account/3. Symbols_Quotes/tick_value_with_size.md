# 틱 가치 및 크기

> 심볼별 틱 가치, 틱 크기, 계약 크기를 반환합니다. P/L 및 위험 기준 포지션 규모 계산에 필요한 값입니다.

**API 정보:**

* **저수준 API:** `MT4Account.tick_value_with_size(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **페이로드:** `TickValueWithSizeData`

## 💬 핵심만 보기

* **무엇인가요?** 요청한 심볼마다 틱 한 단위의 금액과 가격 변동폭, 계약 크기 (랏당 단위 수)를 반환합니다.
* **왜 필요한가요?** 핍을 금액으로 환산해 핍당 가치, P/L 추정, 위험에 따른 랏 크기 계산에 활용합니다.
* **언제 쓰나요?** 금액 또는 비율 기준 위험으로 포지션 규모를 계산하거나 가격 변동의 가치를 구할 때 사용합니다.

---

## 🎯 용도

* 틱 가치 (1랏 기준 틱당 금액)
* 틱 크기 (틱 한 단위의 가격 변동폭)
* 계약 크기 (랏당 단위 수)
* 포지션 규모 계산에 필요한 값만 반환해 가벼움

---

## 메서드 시그니처

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**페이로드 메시지:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // 1랏 기준 틱당 금액
  double TradeTickSize = 4;       // 틱당 가격 변동폭
  double TradeContractSize = 5;   // 랏당 단위 수
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | 조회할 심볼 목록 (예: `["EURUSD", "XAUUSD"]`)입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `TickValueWithSizeData`

`infos` — `SymbolTickValueWithSizeInfo` 목록:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `symbolName` | `str` | 심볼 (camelCase에 유의) |
| `TradeTickValue` | `float` | 1랏 기준 틱 한 단위의 금액 (예치 통화) |
| `TradeTickSize` | `float` | 틱 한 단위의 가격 변동폭 |
| `TradeContractSize` | `float` | 랏당 단위 수 |
| `index` | `int` | 요청 목록 내 위치 |

---

## 🧩 참고 사항과 팁

* **포지션 규모 계산에 필요한 [symbol_params_many](symbol_params_many.md)의 일부 데이터입니다.** 여러 심볼의 틱 및 계약 값만 필요할 때 사용하세요.
* **핍당 금액** = `TradeTickValue × (pip_size / TradeTickSize)`입니다. 5자리 / 3자리 FX에서는 `pip_size`가 10 × point입니다 (`Point` / `Digits`는 [symbol_params_many](symbol_params_many.md)에서 가져오세요).
* **필드명 표기 방식이 섞여 있습니다.** `symbolName`은 camelCase이고 `TradeTickValue` / `TradeTickSize` / `TradeContractSize`는 PascalCase입니다.
* **값은 계정 예치 통화 기준 1랏당 수치입니다.** 실제 랏 크기를 곱하세요.
* **MT4Sugar의** `calc_lot_by_risk` / `calc_cash_risk`도 이 값을 바탕으로 계산합니다.

---

## 🔗 사용 예제

### 1) 여러 심볼의 틱 값 조회

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} 틱 가치={i.TradeTickValue:.5f} "
              f"틱 크기={i.TradeTickSize:.5f} 계약 크기={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) 핍당 금액 계산

틱 가치를 핍당 금액으로 변환합니다 (심볼의 핍 크기가 필요합니다).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots}랏 기준 핍당 {value:.2f}")
    return value
```

### 3) 위험 기준 랏 크기 계산

손절 가격에 도달했을 때 손실액이 정해 둔 금액이 되도록 포지션 크기를 계산합니다.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # 1랏 기준 핍당 금액
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # 브로커의 거래량 증분에 맞춰 반올림
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"위험 금액 {risk_amount:.2f}, SL {sl_pips}핍 → {lots:.2f}랏")
    return round(lots, 2)
```

---

## ⚠️ 주의할 점

* **대소문자 표기가 섞인 필드.** `symbolName`은 camelCase, `TradeTickValue`는 PascalCase입니다. 철자를 정확히 맞추세요.
* **1랏 기준 값입니다.** 원시 값은 1랏을 기준으로 하므로 실제 랏 크기에 맞춰 환산하세요.
* **핍과 틱은 다릅니다.** 심볼의 핍 크기 (`Point` / `Digits`, [symbol_params_many](symbol_params_many.md) 참고)를 사용해 변환하세요.
* **예치 통화 기준입니다.** `TradeTickValue`는 이미 계정 통화로 표시되므로 FX 환산이 필요하지 않습니다.

---

## 🧪 테스트 제안

* **알려진 심볼.** USD 계좌의 EURUSD에서 틱 크기가 0.00001일 때 1랏 기준 `TradeTickValue`가 약 1.0인지 확인합니다.
* **일괄 조회.** 심볼 3개를 요청하면 최대 3개의 `infos`가 반환되고 `symbolName`으로 대조할 수 있는지 확인합니다.
* **규모 계산 확인.** EURUSD에서 `lot_for_risk(risk=50, sl_pips=50)`가 약 0.10랏 (핍당 약 $1)을 반환하는지 확인하고 실제 틱 값에 맞게 조정합니다.

---

## 📚 관련 문서

* [심볼 파라미터](symbol_params_many.md)
* [심볼 목록](symbols.md)
* [계정 요약](../1. Account_Information/account_summary.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
