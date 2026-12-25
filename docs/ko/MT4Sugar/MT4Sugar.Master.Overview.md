# MT4Sugar — 전체 개요

> **고수준 API**입니다. 한 줄 호출, 핍 기준 SL/TP, 위험 기준 규모 계산, 트레일링 스톱, 감시 루틴, 대기 함수를 제공하며 대부분의 전략에서 시작점으로 적합합니다.

`MT4Sugar`는 **3계층**입니다. [`MT4Service`](../MT4Service/MT4Service.Overview.md) 위에서 원시 작업을 편리한 한 줄 호출로 제공합니다. 심볼, 랏, 핍, 가격을 전달하면 정규화, enum 매핑, 요청 처리를 담당합니다.

```
MT4Sugar    (HIGH)   간편 호출, 위험 규모 계산, 트레일링 스톱, 감시 루틴  ← 현재 위치
MT4Service  (MID)    MT4Account를 감싸는 편리한 facade
MT4Account  (LOW)    원시 gRPC / protobuf
```

연결된 서비스에서 인스턴스를 가져옵니다:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← 고수준 API

    # 간편 호출:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)`는 범위를 지정해 사용할 수 있도록 `async with`도 지원합니다.

---

## 🚦 메서드 그룹

* **[1. 연결 및 기본값](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. 가격 및 시세](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. 심볼 계산 및 정규화](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. 위험 기준 규모 계산](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. 주문 진입](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. 주문 관리](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. 트레일링 스톱 및 손익분기점](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. 감시 및 대기 도우미](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. 주문 정보 및 포지션 규모](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 사용 규칙

* **포인트가 아닌 핍을 사용합니다.** SL/TP와 거리는 **핍** (`sl_pips`, `tp_pips`, `distance_pips`) 단위입니다. Sugar가 심볼의 핍 크기를 이용해 가격으로 변환합니다.
* 진입 메서드에서 **랏은 키워드 전용 인수입니다** (`buy_market("EURUSD", lots=0.01)`).
* **정규화는 자동으로 수행됩니다.** 랏은 거래량 증분에 맞춰 조정되고 가격은 심볼의 소수 자릿수에 맞춰 반올림됩니다.
* **기본값.** `set_defaults(...)`로 여러 호출에서 재사용할 `symbol` / `magic` / `deviation_pips` / `risk_percent` 기본값을 지정할 수 있습니다. `with_defaults(...)`는 지정한 범위에서만 값을 덮어씁니다.
* **오류는** `MT4Error` 하위 클래스 (`OrderRejected`, `ModifyRejected`, …)로 발생합니다. [반환 코드 참조](../All_Guides/RETURN_CODES_REFERENCE.md)를 확인하세요.

---

## 관련 문서

* [MT4Service — 개요](../MT4Service/MT4Service.Overview.md)
* [MT4Account — 전체 개요](../MT4Account/MT4Account.Master.Overview.md)
* [반환 코드 참조](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC 스트림 관리](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
