# 자산 곡선

> 잔액과 순자산의 시계열, 누적 낙폭을 제공합니다. 자산 곡선을 차트로 표시하거나 파일로 내보낼 수 있습니다.

**API 정보:**

* **저수준 API:** `MT4Account.equity_history(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **페이로드:** `EquityHistoryData`

## 💬 핵심만 보기

* **무엇인가요?** 각 시점의 잔액과 순자산, 누적 낙폭, 현금 흐름을 담은 시간순 데이터 목록입니다.
* **왜 필요한가요?** 자산 곡선을 그리거나 최대 낙폭을 계산하고, 성과 데이터를 스프레드시트로 내보낼 수 있습니다.
* **언제 쓰나요?** 보고서 작성, 차트 표시, 낙폭 분석에 사용합니다.

---

## 🎯 용도

* 시간에 따른 잔액과 순자산
* 잔액과 순자산 기준 누적 낙폭(금액 및 %)
* 각 시점의 실현 및 미실현 손익과 현금 흐름
* 차트, CSV 내보내기, 위험 보고서에 활용

---

## 메서드 시그니처

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 시작 시각, 비어 있으면 전체 이력
  string from_utc = 2;          // UTC 기준 ISO-8601 시작 시각
  bool exclude_same_bars = 3;   // 연속으로 같은 값을 가진 지점을 하나로 합침
}
```

**페이로드 메시지:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // 백분율
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // 백분율
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // 이 시점의 입금 / 출금
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `from_time` | datetime, 선택 사항 | 조회 구간의 시작 시각입니다. ISO-8601 문자열로 직렬화되며, 생략하면 전체 이력을 조회합니다. |
| `exclude_same_bars` | bool, 선택 사항 | 연속으로 같은 값을 가진 지점을 합쳐 반환 데이터 크기를 줄입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `EquityHistoryData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | 시간순 자산 곡선 데이터 |

각 `EquityPointData` 항목:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | 데이터 시점 (서버 시간 / UTC) |
| `balance` | `float` | 해당 시점의 잔액 |
| `equity` | `float` | 해당 시점의 순자산 |
| `balance_drawdown_raw` / `_relative` | `float` | 잔액 기준 낙폭 (금액 / %) |
| `equity_drawdown_raw` / `_relative` | `float` | 순자산 기준 낙폭 (금액 / %) |
| `realized_pl` | `float` | 해당 시점까지의 실현 P/L |
| `unrealized_pl` | `float` | 해당 시점의 미실현 P/L |
| `cash_flow` | `float` | 해당 시점에 반영된 입금 / 출금액 |

---

## 🧩 참고 사항과 팁

* **낙폭은 미리 계산되어 있습니다.** 누적 최고치를 직접 계산하지 않아도 `equity_drawdown_relative`에서 각 시점의 최고점 대비 낙폭(%)을 확인할 수 있습니다.
* **`cash_flow`로 입출금과 거래 손익을 구분합니다.** 잔액이 변하면서 `cash_flow`에도 같은 변화가 기록됐다면 거래가 아니라 입금 또는 출금입니다. 거래 성과를 계산할 때는 이를 제외하세요.
* **반환 데이터가 클 수 있습니다.** 오래 사용한 계좌에는 데이터 지점이 많으므로 `from_time`으로 조회 기간을 제한하거나 `exclude_same_bars=True`로 변화가 없는 구간을 줄이세요.
* **타임스탬프는 protobuf Timestamp입니다.** `.ToDatetime()`으로 변환하세요.
* **[trade_stats](trade_stats.md)와 함께 활용하세요.** 주요 지표는 `trade_stats`로, 자산 곡선은 `equity_history`로 조회할 수 있습니다. [trade_stats_equity_history](trade_stats_equity_history.md)를 사용하면 둘 다 한 번에 가져옵니다.

---

## 🔗 사용 예제

### 1) 곡선을 CSV로 내보내기

스프레드시트나 노트북에서 차트로 확인할 수 있도록 자산 곡선을 파일로 저장합니다.

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["UTC 시각", "잔액", "자산", "자산 낙폭_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"{len(data.points)}개 지점을 {path}에 저장했습니다")
```

### 2) 곡선에서 최대 낙폭 구하기

순자산 낙폭이 가장 컸던 값과 발생 시점을 찾습니다.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("자산 이력이 없습니다")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"최대 순자산 낙폭: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}), 시각 {when:%Y-%m-%d %H:%M} UTC")
```

### 3) 입출금을 제외한 거래 손익

`cash_flow`를 이용해 입출금과 거래 성과를 분리합니다.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"잔액 {start:,.2f} → {end:,.2f} | 입금/출금 {net_cash:+,.2f} "
          f"| 거래 손익 {trading:+,.2f}")
    return trading
```

---

## ⚠️ 주의할 점

* **반환 데이터가 클 수 있습니다.** 전체 이력이 크면 `from_time`이나 `exclude_same_bars=True`로 범위를 줄이고, 모든 지점 대신 개수만 출력하세요.
* **입출금은 잔액 변화량을 왜곡할 수 있습니다.** `cash_flow`를 이용해 계정 입출금과 거래 손익을 분리하세요.
* **이력이 비어 있을 수 있습니다.** 새 계좌는 빈 `points` 목록을 반환하므로 `points[0]` 또는 `points[-1]`에 접근하기 전에 확인하세요.

---

## 🧪 테스트 제안

* **정상 경로(이력이 있는 데모 계좌).** `points`가 비어 있지 않고 시간순인지, 모든 항목에서 `equity_drawdown_relative >= 0`인지 확인합니다.
* **`exclude_same_bars`.** 같은 값을 합친 결과의 지점 수가 전체 조회 결과보다 많지 않은지 확인합니다.
* **조회 기간 제한.** 최근 시각을 `from_time`으로 지정한 결과가 전체 이력보다 적은 지점을 반환하는지 확인합니다.

---

## 📚 관련 문서

* [계정 요약](account_summary.md)
* [거래 통계](trade_stats.md)
* [미실현 손익 최고·최저값](trade_unrealized_pl.md)
* [통계 + 자산 + 거래 내역](trade_stats_equity_history.md)

* **돌아가기:** [계정 정보 — 개요](Account_Information.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
