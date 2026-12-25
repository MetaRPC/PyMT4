# User Code 샌드박스 가이드

## 이 문서는 무엇인가요?

이곳은 Python으로 MT4 맞춤 거래 코드를 작성하는 **샌드박스**입니다. 연결 설정은 이미 끝났으니 거래 로직만 추가하면 됩니다!

## 🏁 빠른 시작

1. **main.py에 이미 연결되어 있습니다**
   - `examples/main.py`를 엽니다
   - **17번 항목**("나만의 샌드박스")을 바로 사용할 수 있습니다

2. **`examples/5_usercode/17_usercode.py`를 엽니다**
   - `run_user_code(account, service, sugar)` 안에 코드를 작성하거나 예제의 주석을 해제합니다

3. **실행합니다:**
   ```bash
   cd examples
   python main.py usercode
   ```

이제 MT4 연결이 완료된 상태에서 코드가 실행됩니다.

## 사용 방법

샌드박스의 `run_user_code(account, service, sugar)` 안에서 다음 세 객체를 바로 사용할 수 있습니다:

- `account` — 저수준 gRPC 클라이언트 (`MT4Account`)
- `service` — 타입이 지정된 facade (`MT4Service`)
- `sugar` — 고수준 도우미 (`MT4Sugar`)

### 방법 1: 예제의 주석 해제하기

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

`#`을 지우면 코드가 실행됩니다.

### 방법 2: 직접 코드 작성하기

```python
# =================================================================
# 여기에 코드를 작성하세요
# =================================================================

# 여기에 거래 전략을 작성하세요...

# =================================================================
```

## 사용할 수 있는 명령

```bash
# examples 디렉터리에서 실행
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## 이미 설정된 항목

+ **연결** — gRPC를 통해 MT4 터미널에 연결
+ **설정** — `examples/0_common/settings.json`에서 불러옴
+ **account** — 저수준 gRPC 클라이언트 (`MT4Account`)
+ **service** — 타입이 지정된 facade (`MT4Service`)
+ **sugar** — 고수준 Sugar API (`MT4Sugar`)
+ **async/await** — 모든 메서드가 비동기 방식

## 🧩 여러 API 수준을 함께 사용해도 되나요?

**네!** 세 객체는 모두 같은 연결을 사용합니다:

```python
# 저수준 (gRPC protobuf 직접 호출)
summary = await account.account_summary()
balance_pb = summary.account_balance

# 중간 수준 (MT4Service) — 파사드(facade)를 통해 같은 protobuf 객체 사용
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# 고수준 (MT4Sugar) — 편의 기능
q = await sugar.last_quote("EURUSD")
```

- `account` — 세부 제어가 필요할 때 (gRPC protobuf)
- `service` — MT4Account를 감싼 타입 지정 파사드(facade)
- `sugar` — 간단한 한 줄 호출에 적합

## 빠른 참조

### 계좌 정보 가져오기

```python
# 계좌 정보는 account_summary()에서 가져옵니다 (protobuf 객체)
summary = await service.account_summary()
print(f"잔액: {summary.account_balance:.2f} {summary.account_currency}")
print(f"자산:   {summary.account_equity:.2f}")
print(f"사용 가능 증거금: {summary.account_margin_free:.2f}")
```

### 현재 시세 가져오기

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### 시장가 주문 열기

```python
# Sugar API (lots는 키워드 인자로만 전달)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"주문 체결: #{ticket}")
except Exception as e:
    print(f"주문 실패: {e}")

# SL/TP를 핍 단위로 지정
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# 위험 비율 기준 랏 크기 (SL 50핍, 위험도 2%)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### 지정가 주문 설정하기

```python
# 절대 가격으로 Buy Limit 설정, SL/TP는 핍 단위
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# 절대 가격으로 Buy Stop 설정
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# SL/TP 가격을 절대값으로 지정해 Sell Limit 설정
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### 열린 주문 목록 가져오기

```python
# Sugar API — dict 목록 반환
orders = await sugar.find_orders(symbol="EURUSD")
print(f"열린 주문 수: {len(orders)}")
for o in orders:
    print(o)

# Service API — 저수준 protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f}랏, 손익: {o.profit:.2f}")
```

### 주문 청산하기

```python
# 특정 주문 청산 (시장가) 또는 대기 주문 삭제
await sugar.close(ticket)

# 특정 심볼의 모든 주문 청산
await sugar.close_all(symbol="EURUSD")

# 모든 심볼의 주문 청산
await sugar.close_all()

# 대기 주문만 취소
await sugar.cancel_pendings(symbol="EURUSD")
```

### 주문 수정하기

```python
# 절대 가격으로 SL/TP 수정
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# 진입 가격 기준 핍 단위로 SL/TP 수정
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### 랏 크기 계산하기

```python
# 위험 비율 기준 랏 크기
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"SL 20핍, 위험도 2% 기준 랏 크기: {lots:.2f}")

# 계산한 값을 주문에 사용
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ 오류 처리

PyMT4는 오류를 **Python 예외**로 전달합니다 (MT5처럼 확인해야 할
`returned_code`가 없습니다). 주문 도우미는 성공하면 **ticket 번호**를 반환합니다.

- `MT4Account`는 서버 오류가 발생하면 `ApiExceptionMT4`를 발생시킵니다.
  연결 전에 메서드를 호출하면 `ConnectExceptionMT4`가 발생합니다.
- `MT4Sugar`는 `MT4Error`의 하위 예외인 `OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`를 발생시킵니다.

### 권장 패턴

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] 주문 체결: #{ticket}")
except OrderRejected as e:
    print(f"[X] 주문 거부: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] 오류: {e}")
```

## 📝 문서

- [MT4Account API 참조](../MT4Account/MT4Account.Master.Overview.md) — 저수준 API (핵심 메서드 18개)
- [MT4Service 개요](../MT4Service/MT4Service.Overview.md) — 타입 지정 facade와 거래 도우미
- [MT4Sugar 참조](../MT4Sugar/MT4Sugar.Master.Overview.md) — 고수준 Sugar API (메서드 약 60개)
- [ENUM 사용 참조](ENUMS_USAGE_REFERENCE.md) — 모든 ENUM을 한곳에서 확인
- [반환 코드 참조](RETURN_CODES_REFERENCE.md) — 오류 코드와 반환 코드

## 🔑 설정

### settings.json 설정

`examples/0_common/settings.json`을 수정합니다:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### 환경 변수로 설정 덮어쓰기

`examples/0_common/demo_helpers.py`에서는 환경 변수 두 개를 설정하면
JSON 파일을 수정하지 않고도 설정을 덮어쓸 수 있습니다 (CI나 서버 전환에 유용):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## 사용 팁

1. **간단한 것부터 시작하세요** — 한 번에 예제 하나씩 주석을 해제합니다
2. **Sugar API를 사용하세요** — `buy_market(..., sl_pips=, tp_pips=)`와 `calc_lot_by_risk()`가 저수준 호출보다 간편합니다
3. **예외를 처리하세요** — 거래 호출을 `try/except`로 감쌉니다
4. **데모 계좌에서 확인하세요** — 먼저 데모 계좌인지 확인합니다
5. **문서를 읽으세요** — [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)에서 오류 코드를 확인할 수 있습니다
6. **async/await를 사용하세요** — 모든 메서드는 비동기 방식입니다
7. **타입 힌트를 활용하세요** — IDE 자동 완성 기능을 이용할 수 있습니다
8. **예제를 확인하세요** — `examples/` 폴더에 동작하는 예제가 모두 들어 있습니다

## 자주 하는 실수

[X] **await를 빠뜨림**
```python
q = sugar.last_quote("EURUSD")  # await를 빠뜨리지 마세요!
```

[+] **항상 await 사용**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots를 위치 인자로 전달함**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots는 키워드 인자로만 전달합니다!
```

[+] **lots를 키워드 인자로 전달**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **예외를 처리하지 않음**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # try/except 처리가 없습니다!
```

[+] **예외를 항상 처리**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"주문 체결: #{ticket}")
except Exception as e:
    print(f"오류: {e}")
```

## 도움말

- **Protobuf 타입**: 모든 protobuf 정의는 `package/MetaRpcMT4/` 폴더에서 확인하세요
- **오류 코드**: [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)를 참고하세요
- **예제**: 실행 가능한 예제는 `examples/` 폴더에서 확인하세요
- **API 문서**: API 참조 섹션을 확인하세요

## 예제: 샌드박스 함수 전체 코드

이 코드는 `examples/5_usercode/17_usercode.py`의 실제
`run_user_code(account, service, sugar)`와 같은 구조입니다. 연결은 이미 완료되어 있으므로
로직만 추가하면 됩니다:

```python
async def run_user_code(account, service, sugar):
    """샌드박스입니다. `account`, `service`, `sugar` 객체는 연결되어 바로 사용할 수 있습니다."""

    # 계좌 상태
    try:
        summary = await service.account_summary()
        print(f"잔액: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"잔액 조회 오류: {e}")
        return

    # 위험 비율 기준 랏 크기 (SL 50핍, 위험도 1%)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"랏 크기 계산 오류: {e}")
        return

    # SL/TP를 핍 단위로 지정해 시장가 주문
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] 주문 체결: #{ticket}, 랏 크기 {lots:.2f}")
    except Exception as e:
        print(f"주문 오류: {e}")
        return

    print("전략 실행이 완료되었습니다!")
```

**성공적인 거래 되세요!**
