# 통계 + 자산 + 거래 내역

> 통계, 자산 곡선, 거래 목록을 한 번의 요청으로 가져옵니다. 성과 보고서에 필요한 정보를 한 번에 확인할 수 있습니다.

**API 정보:**

* **저수준 API:** `MT4Account.trade_stats_equity_history(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **페이로드:** `StatsWithChartsData`

## 💬 핵심만 보기

* **무엇인가요?** [trade_stats](trade_stats.md)와 같은 `StatsData`, [equity_history](equity_history.md)와 같은 자산 곡선 `charts`, 그리고 종료 및 미결 거래 목록을 함께 반환합니다.
* **왜 필요한가요?** 세 번 따로 호출하지 않고도 지표, 곡선, 거래 내역을 모아 전체 보고서를 만들 수 있습니다.
* **언제 쓰나요?** 모든 데이터를 한 번에 일관되게 표시하려는 보고서 및 내보내기 화면에 사용합니다.

---

## 🎯 용도

* 주요 통계 (`stats`)
* 자산 곡선 데이터 (`charts`)
* 종료 거래 (`trades`) 및 현재 미결 거래 (`open_trades`)
* 한 번의 요청으로 전체 보고서 구성

---

## 메서드 시그니처

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 시작 시각, 비어 있으면 전체 이력
  string from_utc = 2;          // UTC 기준 ISO-8601 시작 시각
  bool exclude_same_bars = 3;   // 연속으로 같은 순자산 값을 가진 지점을 합침
}
```

**페이로드 메시지:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // trade_stats 참고
  repeated EquityPointData charts = 2;         // equity_history 참고
  repeated TradeHistoryItemData trades = 3;    // 종료된 거래
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `from_time` | datetime, 선택 사항 | 조회 구간의 시작 시각입니다. ISO-8601 문자열로 직렬화되며, 생략하면 전체 이력을 조회합니다. |
| `exclude_same_bars` | bool, 선택 사항 | 연속으로 같은 자산 값을 합쳐 `charts`의 데이터 크기를 줄입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `StatsWithChartsData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `stats` | `StatsData` | 주요 통계 — [trade_stats](trade_stats.md) 참고 |
| `charts` | `list[EquityPointData]` | 자산 곡선 데이터 — [equity_history](equity_history.md) 참고 |
| `trades` | `list[TradeHistoryItemData]` | 종료된 거래 |
| `open_trades` | `list[TradeHistoryItemData]` | 현재 미결 거래 |

각 `TradeHistoryItemData` 항목:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `ticket` | `int` | 거래 티켓 |
| `symbol` | `str` | 심볼 |
| `is_buy` | `bool` | True = 매수, False = 매도 |
| `lots` | `float` | 거래량 |
| `open_price` / `close_price` | `float` | 진입 / 청산 가격 |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | 진입 / 청산 시각 |
| `profit` | `float` | 거래 손익 (commission / swap 제외) |
| `commission` / `swap` | `float` | 비용 |
| `comment` | `str` | 주문 메모 |

---

## 🧩 참고 사항과 팁

* **한 번의 호출로 세 가지 정보를 받습니다.** `stats`는 요약, `charts`는 곡선, `trades` / `open_trades`는 거래별 데이터입니다. 한 번의 요청에서 함께 가져오므로 서로 일관성이 유지됩니다.
* **거래별 순손익**은 `profit + commission + swap`입니다 (commission과 swap은 보통 음수). 합계를 계산할 때 비용을 빼먹지 마세요.
* **`is_buy`가 거래 방향을 나타냅니다.** 별도의 주문 유형 enum은 없으며 `True`는 매수, `False`는 매도입니다.
* **반환 데이터가 클 수 있습니다.** 계좌를 오래 사용할수록 `charts`와 `trades`가 커집니다. `from_time`으로 기간을 제한하고 곡선에는 `exclude_same_bars=True`를 사용하세요.
* **세 가지가 모두 필요할 때는 개별 메서드를 세 번 호출하는 대신 이 메서드를 사용하세요.** 하나만 필요하다면 해당 메서드를 따로 호출하면 됩니다.

---

## 🔗 사용 예제

### 1) 한 번의 요청으로 전체 보고서 만들기

필요한 데이터를 모두 가져와 보고서 요약을 간결하게 출력합니다.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── 보고서 ───────────────────────────────────")
    print(f" 수익 팩터 : {s.profit_factor:.2f}")
    print(f" 거래 수       : {s.trades}  (미결 거래: {len(r.open_trades)})")
    print(f" 성장률        : {s.growth_percent:+.2f}%")
    print(f" 자산 데이터 점: {len(r.charts)}")
    print(f" 종료된 거래   : {len(r.trades)}")
```

### 2) 최근 종료 거래 표

최근 종료 거래의 방향, 규모, 순손익을 표시합니다.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'티켓':>10} {'심볼':<8} {'방향':<5} {'랏':>6} {'순손익':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) 현재 미결 거래 현황

`open_trades`에서 현재 미결 거래 수와 랏 크기, 미실현 손익을 요약합니다.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"미결 거래: {len(r.open_trades)} | 랏: {lots:.2f} | 미실현 손익: {floating:+.2f}")
```

---

## ⚠️ 주의할 점

* **이 그룹에서 반환 데이터가 가장 많은 메서드입니다.** 통계, 곡선, 모든 거래를 반환하므로 `from_time`과 `exclude_same_bars`로 범위를 줄이고 모든 행을 출력하기보다 요약하세요.
* **비용은 별도 필드입니다.** `profit`에는 `commission`과 `swap`이 포함되지 않으므로 실제 순손익을 구할 때 더해야 합니다.
* **데이터가 없을 수 있습니다.** `trades`, `open_trades`, `charts`가 모두 비어 있을 수 있으므로 인덱스로 접근하기 전에 확인하세요.

---

## 🧪 테스트 제안

* **정상 경로(이력이 있는 데모 계좌).** 같은 기간에서 `stats.trades`와 `len(r.trades)`가 같고 `charts`가 비어 있지 않은지 확인합니다.
* **미결 및 종료 거래.** `len(open_trades)`가 [opened_orders](../2. Orders_History/opened_orders.md)의 결과와 일치하는지 확인합니다.
* **일관성.** 여기 반환된 `stats`가 같은 `from_time`으로 별도 호출한 [trade_stats](trade_stats.md) 결과와 일치하는지 확인합니다.

---

## 📚 관련 문서

* [계정 요약](account_summary.md)
* [거래 통계](trade_stats.md)
* [미실현 손익 최고·최저값](trade_unrealized_pl.md)
* [자산 곡선](equity_history.md)

* **돌아가기:** [계정 정보 — 개요](Account_Information.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
