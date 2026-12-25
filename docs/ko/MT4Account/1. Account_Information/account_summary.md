# 계좌 요약 (권장)

> 한 번의 호출로 계좌의 전체 상태(잔액, 순자산, 증거금, 레버리지, 통화, 서버 시각)를 가져옵니다.

**API 정보:**

* **저수준 API:** `MT4Account.account_summary(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **페이로드:** `AccountSummaryData`

## 💬 핵심만 보기

* **무엇인가요?** 한 번의 호출로 계좌의 주요 속성을 모두 가져옵니다.
* **왜 필요한가요?** 잔액, 순자산, 증거금을 한 번에 가져올 수 있어 각 필드를 따로 조회할 필요가 없습니다.
* **언제 사용하나요?** 세션을 시작할 때 계좌 상태를 확인하거나 요약 정보를 표시할 때, 위험도를 판단할 때, 주문을 보내기 직전에 사용합니다.

---

## 🎯 용도

* 계좌 상태를 조회하는 권장 방법
* 한 번의 요청으로 잔액, 순자산, 크레딧 조회
* 로그인 ID, 이름, 서버, 회사 정보
* 레버리지 및 거래 모드 (DEMO/REAL)
* 통화 및 서버 시각

---

## 메서드 시그니처

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message AccountSummaryRequest {
}
```

**페이로드 메시지:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `AccountSummaryData`

| 필드 | Proto 유형 | Python 유형 | 설명 |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | 계좌 번호 |
| `account_balance` | double | `float` | 계좌 통화 기준 잔액(미실현 손익 제외) |
| `account_equity` | double | `float` | 순자산 = 잔액 + 미결 주문의 미실현 손익 |
| `account_user_name` | string | `str` | 계좌 소유자 이름 |
| `account_leverage` | int64 | `int` | 레버리지(예: 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL 거래 모드 |
| `account_company_name` | string | `str` | 브로커 이름 |
| `account_currency` | string | `str` | 계좌 통화(예: USD) |
| `server_time` | Timestamp | `datetime` | 현재 서버 시각 |
| `server_time_utc` | Timestamp | `datetime` | UTC 기준 현재 서버 시각 |
| `account_credit` | double | `float` | 계좌 통화 기준 크레딧 |
| `is_investor` | bool | `bool` | 투자자(읽기 전용) 비밀번호로 연결한 경우 True |
| `utc_server_time_shift_minutes` | int32 | `int` | UTC와 서버 시각의 차이(분) |
| `server_utc_offset_seconds` | int32 | `int` | UTC 기준 서버 시각 오프셋(초) |
| `account_margin` | double | `float` | 미결 주문에 현재 사용 중인 증거금 |
| `account_margin_free` | double | `float` | 새 주문에 사용할 수 있는 가용 증거금 |
| `account_margin_level` | double | `float` | 증거금 수준(%) = 순자산 / 증거금 × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | 증거금 계산 방식 |
| `account_trade_allowed` | bool | `bool` | 계좌의 거래 허용 여부 |
| `account_trade_expert` | bool | `bool` | Expert Advisor(자동매매) 사용 허용 여부 |

---

## 🧱 관련 enum (proto 정의)

### `EnumAccountTradeMode`

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | 데모 / 모의 거래 계정 |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | 대회용 계정 |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | 실거래 계정 |

### `EnumAccountMarginMode`

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | 일반 계좌의 netting 방식 |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | 거래소 증거금 모델 |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | 일반 계좌의 hedging 방식(일반적인 MT4 설정) |

> Python에서는 `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`처럼 pb2 모듈을 통해 값에 접근합니다.

---

## 🧩 참고 사항과 팁

* **여러 번 호출할 필요가 없습니다.** `account_summary()`를 한 번 호출하면 잔액, 순자산, 증거금, 가용 증거금, 증거금 수준을 모두 가져옵니다.
* **잔액과 순자산의 차이.** 잔액에는 미결 주문의 손익이 반영되지 않지만 순자산에는 미실현 손익이 포함됩니다. 미결 주문이 없으면 두 값이 같고, 미결 주문이 있으면 `equity − balance`가 현재 미실현 손익입니다.
* **금액의 통화 단위.** 모든 금액은 `account_currency`로 표시됩니다. 환산하지 않은 값을 종목의 호가 통화와 혼동하지 마세요.
* **미결 주문이 없으면 `account_margin_level`은 0입니다.** 증거금이 0이면 나눗셈을 할 수 없어 0을 반환합니다. 스톱아웃 기준과 비교하기 전에 증거금이 사용 중인지 확인하세요.
* **서버 시각.** `server_time`과 `server_time_utc`는 protobuf Timestamp입니다. `.ToDatetime()`으로 변환해 사용하고, `server_utc_offset_seconds`에서 브로커의 UTC 오프셋을 확인할 수 있습니다.
* **읽기 전용 세션.** `is_investor`가 true(투자자 비밀번호)이거나 `account_trade_allowed`가 false이면 거래 요청이 거부됩니다. 주문 전에 두 값을 확인하세요.

---

## 🔗 사용 예제

### 1) 세션 시작 시 계좌 요약 표시

봇이 연결될 때 계좌 정보를 보기 좋게 출력합니다. 로그 기록과 초기 상태 확인에 유용합니다.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" 계좌 #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" 브로커 : {s.account_company_name}")
    print(f" 잔액: {s.account_balance:,.2f} {s.account_currency}")
    print(f" 자산: {s.account_equity:,.2f}  (미실현 손익 {floating:+,.2f})")
    print(f" 증거금: 사용 {s.account_margin:,.2f} / 가용 {s.account_margin_free:,.2f}")
    print(f" 레버리지 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) 주문 전 위험도 확인

계좌 상태가 기준을 충족할 때만 새 주문을 허용합니다. 진입 전마다 호출하는 보호 로직입니다.

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("이 계좌에서는 거래할 수 없습니다(읽기 전용 또는 거래 비활성화).")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"가용 증거금이 부족합니다: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # 미결 주문이 없으면 증거금 수준은 0입니다. 증거금이 사용 중일 때만 기준을 적용합니다.
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"증거금 수준이 기준보다 낮습니다: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# 사용 예:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) 순자산과 낙폭 모니터링

일정 간격으로 순자산을 확인하고, 세션 최고치에서의 낙폭이 한도를 넘으면 알립니다.

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"자산={eq:,.2f} 최고치={peak:,.2f} 낙폭={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] 낙폭 {dd:.2f}% ≥ {max_dd_percent}% — 위험 노출을 줄이는 방안을 검토하세요")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ 주의할 점

* **실시간 스트림이 아니라 조회 시점의 스냅샷입니다.** 순자산과 증거금은 조회한 시점의 값입니다. 위험도를 확인하거나 주문하기 직전에 다시 조회하고, 이전 값을 계속 재사용하지 마세요.
* **미결 주문이 없으면 `account_margin_level`은 0입니다.** 스톱아웃 또는 진입 기준과 비교하기 전에 `account_margin > 0`인지 확인하세요.
* **통화 단위를 확인하세요.** 모든 금액 필드는 `account_currency` 기준입니다. 종목의 손익을 계좌 통화로 환산하는 작업은 직접 처리해야 합니다.
* **읽기 전용 또는 비활성 계정.** `is_investor`가 true이거나 `account_trade_allowed == False`이면 이 메서드 호출은 성공해도 주문은 거부됩니다.

---

## 🧪 테스트 제안

* **정상 경로(데모 계좌).** 각 필드에 값이 있고 `account_currency`가 비어 있지 않은지 확인합니다. 미결 주문이 없을 때는 `equity == balance`, `account_margin == 0`이어야 합니다.
* **미결 주문이 있는 경우.** `equity != balance`, `account_margin > 0`인지 확인하고 `account_margin_level`이 합리적인 백분율인지 살펴봅니다.
* **위험도 확인 로직.** 가용 증거금 부족, 투자자 세션, 거래 비활성화 상태를 가정한 요약 데이터로 `can_open()`을 단위 테스트하고 주문이 거부되는지 확인합니다.

---

## 📚 관련 문서

* [거래 통계](trade_stats.md)
* [미실현 P/L 최고·최저값](trade_unrealized_pl.md)
* [자산 곡선](equity_history.md)
* [통계 + 자산 + 거래 내역](trade_stats_equity_history.md)

* **돌아가기:** [계좌 정보 — 개요](Account_Information.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
