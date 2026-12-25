# MT4Service — 개요

> **중간 계층 facade**입니다. `MT4Account`와 같은 작업을 더 편리한 Python 시그니처로 제공하고 결과 컨테이너를 풀어서 반환합니다.

`MT4Service`는 **Layer 2**입니다. 연결된 [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md)를 감싸 다음 기능을 제공합니다:

* protobuf 상수 대신 **문자열 enum** (`timeframe="H1"`, `sort="open_desc"`)을 받습니다.
* protobuf 컨테이너를 일반 Python list로 **풀어서 반환합니다.**
* **사용하기 쉬운 키워드 이름** (`side`, `lots`, `sl`, `tp`, `magic`)을 받아 원시 요청 필드에 매핑합니다.
* 적절한 **기본값을 채웁니다** (예: `quote_history`의 조회 기간).

고수준 한 줄 호출 및 위험 기준 규모 계산은 한 계층 위의 [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)에서 제공하며 `service.sugar`로 접근할 수 있습니다.

```
MT4Sugar    (HIGH)   간편 호출, 위험 기반 랏 계산, 감시 도우미
MT4Service  (MID)    사용하기 쉬운 facade  ← 현재 위치
MT4Account  (LOW)    저수준 gRPC / protobuf
```

---

## 🚦 메서드 그룹

각 그룹은 한 페이지에 문서화되어 있습니다. 링크를 따라가세요.

* **[1. 계정 정보](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. 주문 및 이력](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. 심볼 및 시세](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. 거래 작업](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** `MT4ServiceTrade` 거래 도우미 (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. 스트림 메서드](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 연결 및 생명주기

`MT4Service`는 `MT4Account`를 감쌉니다. 둘 중 하나를 통해 연결할 수 있습니다.

| 메서드 | 설명 |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | 브로커 서버 이름으로 연결합니다. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | 터미널 호스트와 포트에 연결합니다. |
| `reconnect()` | 세션을 다시 연결합니다. |
| `disconnect(delete=False)` | 세션 연결을 해제합니다. |
| `get_headers()` | 현재 gRPC metadata header를 가져옵니다. |

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    s = await service.account_summary()
    print(s.account_balance, s.account_equity)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧩 `sugar` 속성

`service.sugar`는 이 service에 연결된 [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) 인스턴스를 반환합니다. 고수준 API입니다:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ 거래 도우미 — `MT4ServiceTrade`

주문 도우미는 `MT4Service`를 기반으로 만든 작은 보조 클래스 `MT4ServiceTrade`에서 제공합니다:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="내 봇")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

자세한 내용은 [4. 거래 작업](./4.%20Trading_Operations.md)에 설명되어 있습니다.

---

## 관련 문서

* [MT4Account — 전체 개요](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar 참조](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [반환 코드 참조](../All_Guides/RETURN_CODES_REFERENCE.md)
