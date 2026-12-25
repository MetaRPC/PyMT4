# 미실현 손익 최고·최저값

> 각 미결 주문이 기록한 **최고 및 최저 미실현 손익**과 발생 시각을 제공합니다. MFE / MAE 분석에 활용할 수 있습니다.

**API 정보:**

* **저수준 API:** `MT4Account.trade_unrealized_pl(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **페이로드:** `TradeUnrealizedPLData`

## 💬 핵심만 보기

* **무엇인가요?** 각 미결 주문이 열린 뒤 기록한 최고 미실현 손익(`max_unrealized_pl`)과 최저 미실현 손익(`min_unrealized_pl`), 그리고 각각의 발생 시각을 제공합니다.
* **왜 필요한가요?** MFE/MAE 분석을 통해 청산 전에 거래가 유리한 방향으로 얼마나 움직였는지, 회복하기 전 손실 폭이 얼마나 컸는지 파악할 수 있습니다.
* **언제 쓰나요?** 실제 거래 데이터를 바탕으로 손절(SL)·익절(TP) 위치와 추적 손절 로직을 조정할 때 사용합니다.

---

## 🎯 용도

* 각 미결 주문의 최고 이익 지점 확인 (MFE)
* 각 미결 주문이 견딘 최대 손실 구간 확인 (MAE)
* 두 극값의 발생 시각 확인 (서버 시간 및 UTC)
* 데이터에 근거해 SL/TP와 추적 손절 설정 결정

---

## 메서드 시그니처

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 시작 시각, 비어 있으면 전체 이력
  string from_utc = 2;   // UTC 기준 ISO-8601 시작 시각
}
```

**페이로드 메시지:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // 최고 이익에 도달한 시각
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — 최고 미실현 P/L
  Timestamp min_unrealized_time = 6;      // 최대 손실에 도달한 시각
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — 최저 미실현 P/L
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `from_time` | datetime, 선택 사항 | 조회 구간의 시작 시각입니다. ISO-8601 문자열로 직렬화되며, 생략하면 전체 이력을 조회합니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `TradeUnrealizedPLData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | 각 주문의 변동 데이터 항목 |

각 `TradeUnrealizedExtremaData` 항목:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `ticket` | `int` | 주문 티켓 |
| `symbol` | `str` | 심볼 |
| `max_unrealized_pl` | `float` | **MFE** — 기록한 최고 미실현 손익 |
| `max_unrealized_time` / `_utc` | `datetime` | MFE 발생 시각 (서버 시간 / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — 기록한 최저 미실현 손익 |
| `min_unrealized_time` / `_utc` | `datetime` | MAE 발생 시각 (서버 시간 / UTC) |

---

## 🧩 참고 사항과 팁

* **MFE와 MAE의 차이.** `max_unrealized_pl`은 거래가 가장 유리했던 수준(Maximum Favorable Excursion), `min_unrealized_pl`은 가장 불리했던 수준(Maximum Adverse Excursion)입니다. 둘 다 주문이 열려 있는 동안의 *미실현* 값이며 실현 손익이 아닙니다.
* **stop 크기를 조정하는 데 활용하세요.** 수익 거래가 자주 −15 pips (MAE)까지 내려갔다가 반등한다면 −10 pip stop은 너무 좁았을 수 있습니다. MFE가 실제 청산 손익보다 훨씬 크다면 TP를 조정해 더 많은 수익을 확보할 여지가 있습니다.
* **부호를 확인하세요.** 보통 `max_unrealized_pl`은 0 이상, `min_unrealized_pl`은 0 이하이지만 한 번도 수익 구간에 들지 않은 거래의 MFE는 음수일 수 있습니다. 항상 양수라고 가정하지 마세요.
* **타임스탬프는 protobuf Timestamp입니다.** `.ToDatetime()`으로 변환하세요.
* **`from_time`으로 조회 범위를 제한합니다.** 생략하면 사용 가능한 전체 데이터를 조회합니다.

---

## 🔗 사용 예제

### 1) MFE / MAE 표

주문별로 유리한 방향의 최대 움직임과 가장 깊었던 손실 구간을 표시합니다.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'티켓':>10} {'심볼':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) stop 설정이 너무 좁았나요?

먼저 손실 구간을 거친 뒤 수익이 난 거래를 찾습니다. MAE를 보면 실제로 필요했던 stop 간격을 가늠할 수 있습니다.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # 손실 폭이 큰 순서
    print(f"현재까지 {len(deep)}개 주문의 손익이 {threshold:.2f} 아래로 내려갔습니다:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f}, 시각 {when:%Y-%m-%d %H:%M}")
```

### 3) 수익 반납 감지기

수익이 충분히 커졌던 주문을 찾아 추적 손절이나 더 이른 TP로 수익을 확정할 수 있었는지 살펴봅니다.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: 최고 {e.max_unrealized_pl:.2f} "
                  f"(최저 {e.min_unrealized_pl:.2f}) — 청산 시점이나 추적 손절 설정을 검토하세요")
```

---

## ⚠️ 주의할 점

* **미결 주문만 포함합니다.** 이 극값은 현재 열려 있는 주문에서 지금까지 나타난 손익 변동을 나타냅니다. 종료된 거래 결과는 [orders_history](../2. Orders_History/orders_history.md) 또는 [trade_stats](trade_stats.md)를 사용하세요.
* **미실현 값이며 실현 손익이 아닙니다.** MFE가 높았다고 해서 해당 수익을 실제로 얻었다는 뜻은 아닙니다. 이를 확인하는 것이 수익 반납 점검의 목적입니다.
* **미결 주문이 없으면 비어 있습니다.** 주문이 하나도 없을 때 `extrema`는 빈 목록을 반환하므로 빈 경우를 처리하세요.

---

## 🧪 테스트 제안

* **미결 주문이 있는 경우.** `extrema`가 비어 있지 않고 각 항목에서 `max_unrealized_pl >= min_unrealized_pl`인지 확인합니다.
* **미결 주문이 없는 계정.** 오류 없이 빈 `extrema` 목록을 반환하는지 확인합니다.
* **타임스탬프 확인.** `min_unrealized_time`과 `max_unrealized_time`을 datetime으로 변환했을 때 주문 시작 시각 이후인지 확인합니다.

---

## 📚 관련 문서

* [계정 요약](account_summary.md)
* [거래 통계](trade_stats.md)
* [자산 곡선](equity_history.md)
* [통계 + 자산 + 거래 내역](trade_stats_equity_history.md)

* **돌아가기:** [계정 정보 — 개요](Account_Information.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
