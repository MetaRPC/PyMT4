# MT4Service — 概要

> `MT4Account`と同じ操作を、使いやすいPythonのsignatureと展開済みの結果で提供する**mid-level facade**です。

`MT4Service`は**Layer 2**です。接続済みの[`MT4Account`](../MT4Account/MT4Account.Master.Overview.md)をwrapし、次の機能を提供します。

* protobuf constantの代わりに**string enum**（`timeframe="H1"`、`sort="open_desc"`）を受け取ります。
* protobuf containerを通常のPython listに**展開します**。
* **分かりやすいkeyword名**（`side`、`lots`、`sl`、`tp`、`magic`）を受け取り、raw requestに対応付けます。
* `quote_history`の履歴期間など、**実用的なdefault値**を補います。

さらにhigh-levelな短縮callやリスクに基づくロット計算は、[`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)（`service.sugar`から利用可能）が提供します。

```
MT4Sugar    (HIGH)   簡潔な呼び出し、リスクに応じたロット計算、監視機能
MT4Service  (MID)    使いやすいfacade  ← このページ
MT4Account  (LOW)    gRPC / protobufを直接操作
```

---

## 🚦 メソッドグループ

各グループの説明は個別ページにあります。詳しくはリンク先を確認してください。

* **[1. 口座情報](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. 注文と履歴](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. シンボルとレート](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. 取引操作](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** the `MT4ServiceTrade` helpers (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. ストリーミングメソッド](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 接続とライフサイクル

`MT4Service`は`MT4Account`をwrapします。どちらからでも接続できます。

| メソッド | 説明 |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | brokerのserver名を指定して接続します。 |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | terminalのhost／portに接続します。 |
| `reconnect()` | sessionを再接続します。 |
| `disconnect(delete=False)` | sessionを切断します。 |
| `get_headers()` | 現在のgRPC metadata headerを取得します。 |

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

## 🧩 `sugar` property

`service.sugar`は、このserviceに紐付けられた[`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)を返します。high-level APIとして利用できます。

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ 取引helper — `MT4ServiceTrade`

便利な注文helperは、`MT4Service`を基にした補助class `MT4ServiceTrade`に用意されています。

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="my bot")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

詳しくは[4. 取引操作](./4.%20Trading_Operations.md)を参照してください。

---

## 関連項目

* [MT4Account — 全体概要](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugarリファレンス](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [リターンコード一覧](../All_Guides/RETURN_CODES_REFERENCE.md)
