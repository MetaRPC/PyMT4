# 거래 통계

> 수익 팩터, 승패, 낙폭, 기대 수익, 시장별 세부 정보를 한 번의 호출로 집계합니다.

**API 정보:**

* **저수준 API:** `MT4Account.trade_stats(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **페이로드:** `StatsData`

## 💬 핵심만 보기

* **무엇인가요?** 주요 비율과 낙폭, 시장별 세부 내역을 집계한 거래 성과 요약입니다.
* **왜 필요한가요?** 원시 이력에서 직접 계산하지 않아도 대시보드나 주간 점검에 필요한 지표를 얻을 수 있습니다.
* **언제 쓰나요?** 보고서 작성, 정기 성과 점검, 현재 성과를 보여 주는 화면에 사용합니다.

---

## 🎯 용도

* 수익 팩터, 기대 수익, 샤프 비율, GHPR, Z-score
* 승리 / 손실 횟수와 비율
* 잔액 및 순자산 낙폭(절대값과 상대값)
* 시장별 내역(거래 수, 랏, 손익, 승률)
* 계좌 합계: 입금, 출금, 성장률(%)

---

## 메서드 시그니처

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 시작 시각, 비어 있으면 전체 이력
  string from_utc = 2;   // UTC 기준 ISO-8601 시작 시각
}
```

**페이로드 메시지 (최상위):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // 미결/일/주/월/전체 손익
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // 백분율
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // 백분율
  repeated MarketTradeCountData markets = 6; // 심볼별 세부 내역
  ProfitabilityData profitability = 7;       // 승리/손실 횟수 및 비율
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pip 및 달러 기준
  double ghpr = 25;                          // 기하 보유 기간 수익률
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ 반환값 — `StatsData`

주요 단일 값 필드:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `profit_factor` | `float` | 총이익 ÷ 총손실 (1 초과면 수익) |
| `expectancy` | `ExpectancyData` | 거래당 기대 결과 (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | 위험 조정 수익률 |
| `ghpr` | `float` | 기하 보유 기간 수익률 |
| `standard_deviation` | `float` | 거래 결과의 표준 편차 |
| `pips` / `lots` / `comissions` | `float` | 전체 핍, 거래 랏, 수수료 |
| `trades` | `int` | 전체 거래 수 |
| `growth_percent` | `float` | 계좌 성장률(%) |
| `deposits` / `withdrawals` | `float` | 계좌 통화 기준 입금 및 출금 합계 |
| `max_balance_drawdown_raw` | `float` | 최대 잔액 낙폭(금액) |
| `max_balance_drawdown_relative` | `float` | 최대 잔액 낙폭(%) |
| `max_equity_drawdown_raw` | `float` | 최대 순자산 낙폭(금액) |
| `max_equity_drawdown_relative` | `float` | 최대 순자산 낙폭(%) |
| `average_trade_length` | `str` | 평균 보유 시간 |

중첩된 **하위 메시지**:

| 필드 | 메시지 | 주요 필드 |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (반복) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 참고 사항과 팁

* **`summary`는 오늘/이번 주/이번 달 손익을 담는 영역입니다.** 전체 기간 비율 지표와 별도로 간결한 손익 위젯에 표시하기 좋습니다.
* **낙폭은 잔액과 순자산 기준으로 각각 제공됩니다.** 금액과 상대 비율을 모두 확인할 수 있으며, 위험 관리에서는 보통 순자산 낙폭이 더 중요합니다.
* **`markets`에서 심볼별 성과를 확인할 수 있습니다.** 항목을 순회하면 어떤 종목에서 이익 또는 손실이 발생했는지 알 수 있습니다.
* **proto 필드의 철자를 그대로 사용하세요.** 서버 필드명은 `comissions`, `tiket`, `won_persent`이며, 오타처럼 보여도 변경하면 안 됩니다.
* **`from_time`으로 조회 기간을 제한합니다.** 생략하면 전체 계좌 이력을 조회하고, 이번 달처럼 특정 기간을 지정하면 해당 기간의 통계만 가져옵니다. 값은 ISO-8601 문자열로 전송됩니다.
* **[equity_history](equity_history.md)와 함께 사용하세요.** 수치에는 `trade_stats`를, 추이 그래프에는 `equity_history`를 사용하고, [trade_stats_equity_history](trade_stats_equity_history.md)를 호출하면 두 정보를 한 번에 가져올 수 있습니다.

---

## 🔗 사용 예제

### 1) 주간 성과 보고서

통계를 로그나 채널에 올리기 좋은 형식으로 출력합니다.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── 성과 ──────────────────────────────")
    print(f" 거래 수       : {s.trades}  (승률 {win_rate:.1f}%)")
    print(f" 수익 팩터 : {s.profit_factor:.2f}")
    print(f" 기대 수익     : 거래당 {s.expectancy.dollar:+.2f}")
    print(f" 성장률        : {s.growth_percent:+.2f}%")
    print(f" 최대 순자산 낙폭: {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" 이번 주 손익  : {s.summary.week_profit:+,.2f}")
```

### 2) 수익이 나는 시장 찾기

시장별 성과를 순위로 정리해 손실이 큰 시장을 줄이고 수익이 나는 시장에 비중을 둘지 판단할 때 참고합니다.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'심볼':<10}{'거래 수':>7}{'승률':>7}{'손익':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"최저 성과: {worst.market_name} ({worst.profit:,.2f}) — 검토하거나 사용 중지하세요")
```

### 3) 이번 달 성과 점검

이번 달 통계만 조회해 수익 팩터가 기준보다 낮은지 확인합니다.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"이번 달: 거래 수={s.trades} PF={s.profit_factor:.2f} "
          f"손익={s.summary.month_profit:+,.2f} -> {'정상' if ok else '주의'}")
    return ok
```

---

## ⚠️ 주의할 점

* **이력이 비어 있을 수 있습니다.** 종료된 거래가 없는 새 계좌는 모든 통계가 0으로 반환됩니다. `trades == 0`일 때 `profit_factor`를 그대로 판단에 사용하지 않도록 나눗셈 등을 확인하세요.
* **데이터가 많아질 수 있습니다.** 거래한 심볼 수가 늘면 `markets` 목록도 커집니다. 전체를 출력하기보다 요약하는 편이 좋습니다.
* **특이한 철자에 유의하세요.** `comissions`, `tiket`, `won_persent`가 실제 필드명입니다. 오타처럼 보여도 올바른 속성 이름입니다.
* **조회 범위를 확인하세요.** 값은 `from_time`으로 지정한 기간(생략 시 전체 이력)을 반영합니다. 한 달 통계와 전체 기간 통계를 직접 비교하지 마세요.

---

## 🧪 테스트 제안

* **정상 경로(이력이 있는 데모 계좌).** `trades > 0`, `profit_factor`가 유한한 값이고 `len(markets) >= 1`인지 확인합니다.
* **신규 계정.** 종료된 거래가 없어도 호출이 성공하고, 보고서가 0 값을 나눗셈 오류 없이 처리하는지 확인합니다.
* **기간 지정.** 오늘을 `from_time`으로 지정한 결과와 1년 전을 지정한 결과의 `trades` 수가 달라지는지, 지정 기간의 수가 전체보다 작거나 같은지 확인합니다.

---

## 📚 관련 문서

* [계정 요약](account_summary.md)
* [미실현 손익 최고·최저값](trade_unrealized_pl.md)
* [자산 곡선](equity_history.md)
* [통계 + 자산 + 거래 내역](trade_stats_equity_history.md)

* **돌아가기:** [계정 정보 — 개요](Account_Information.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
