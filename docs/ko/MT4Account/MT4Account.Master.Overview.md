# MT4Account — 전체 개요

> 빠르게 구조를 파악할 수 있는 한 페이지 안내입니다. MetaTrader 4용 저수준 gRPC 클라이언트이며, 여기서 각 그룹 개요나 메서드 설명으로 이동할 수 있습니다.

`MT4Account`는 **Layer 1**로, MT4 터미널 게이트웨이에 gRPC / protobuf를 직접 호출합니다. `MT4Service` (타입이 지정된 facade)와 `MT4Sugar` (고수준 도우미)는 이를 기반으로 구성됩니다.

기능 메서드 **25개**가 5개 그룹에 포함되어 있으며 연결 및 스트림 도우미도 제공합니다. MT4에는 단일 주문 목록이 있습니다. 포지션과 딜의 분리, DOM(시장 깊이), `order_check`, `order_calc_*`는 없으며 MT5 전용입니다.

---

## 🚦 여기서 시작 — 섹션 개요

* **[1. 계좌 정보 — 개요](./1.%20Account_Information/Account_Information.Overview.md)**  
  계좌 요약과 성과 정보: 잔액, 자산, 증거금, 거래 통계, 자산 곡선, 미실현 P/L의 최고·최저값.
* **[2. 주문 및 이력 — 개요](./2.%20Orders_History/Orders_History.Overview.md)**  
  현재 열린 시장가 및 예약 주문, 티켓 목록, 종료된 주문 이력을 확인합니다.
* **[3. 심볼 및 시세 — 개요](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  심볼 목록과 실시간 시세, OHLC 이력, 심볼별 설정, 틱 가치, Market Watch 등록 여부, 서버 시간대를 확인합니다.
* **[4. 거래 작업 — 개요](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  시장가 또는 예약 주문 전송, SL/TP와 가격 수정, 주문 청산 및 삭제, 상계 청산을 처리합니다.
* **[5. 스트리밍 메서드 — 개요](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  틱, 거래 이벤트, 티켓 목록, 열린 주문 손익을 실시간으로 전달하는 비동기 제너레이터입니다.

---

## 🧭 메서드 그룹

| 그룹 | 메서드 |
|-------|---------|
| 계좌 정보 | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| 주문 및 이력 | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| 심볼 및 시세 | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| 거래 작업 | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| 스트림 메서드 | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 사용 패턴 (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(summary.account_balance, summary.account_equity)

    await account.channel.close()

asyncio.run(main())
```

> 모든 메서드는 `async`이며 `await`로 호출해야 합니다. 오류는 예외로 발생합니다
> (`ApiExceptionMT4` / `ConnectExceptionMT4`). 다음을 참고하세요:
> [반환 코드 참조](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## 관련 문서

* [ENUM 사용 참조](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC 스트림 관리](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service 개요](../MT4Service/MT4Service.Overview.md) · [MT4Sugar 참조](../MT4Sugar/MT4Sugar.Master.Overview.md)
