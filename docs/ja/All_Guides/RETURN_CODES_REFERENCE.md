# MT4 error / return code リファレンス（Python）

## 🛡️ MT4 はどのように error を通知する？

MT5 は取引結果ごとに `returned_code` / `TRADE_RETCODE_*` を返しますが、**MT4 は Python exception で失敗を通知します**。取引 call の結果は次のどちらかです。

- **成功** — data が返ります（例：`order_send` は ticket を返します）。
- **失敗** — error の詳細を含む exception が送出されます。

> PyMT4 に `returned_code` field や `TRADE_RETCODE_*` constant は**ありません**。
> 従来の MQL4 error code は `MqlErrorCode` enum に定義されています（下記参照）。

### 簡単な例

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ 注文を開始しました: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error は構造化された protobuf Error
    print(f"✗ 取引に失敗しました: {e.error.mql_error_description} "
          f"(code {e.error.mql_error_int_code})")
```

**要点：** exception が発生しなければ取引は成功です。発生した場合は、exception から失敗の理由を確認できます。

---

## code の由来

error code には、標準の **MQL4 error code** が使われます。`package/MetaRpcMT4/mrpc_mt4_error_pb2.py` 内の protobuf enum `MqlErrorCode` に定義されています。取引 server から返る code は、MQL4 EA で `GetLastError()` を呼び出したときに得られる code に対応しています。

---

## API での error の扱い

### low-level — `MT4Account`

`MT4Account` は、`MetaRpcMT4.mt4_account` に定義された2種類の exception を送出します。

| Exception | 発生する状況 |
|-----------|--------------|
| `ConnectExceptionMT4` | `connect_by_server_name` / `connect_by_host_port` を呼び出す前に method を実行した場合 |
| `ApiExceptionMT4` | server が request に対する error を返した場合 |

`ApiExceptionMT4.error` は protobuf `Error` message で、次の field を持ちます。

| Field | Type | 意味 |
|-------|------|------|
| `type` | `ErrorType` | 大分類：`MRPC`、`MRPC_VALIDATION`、`MRPC_TIMEOUT`、`TERMINAL_API_TIMEOUT` など |
| `error_code` | `string` | gateway error code（例：`GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`） |
| `error_message` | `string` | 読みやすい gateway message |
| `mql_error_code` | `MqlErrorCode` | MQL4 error の名前（例：`ERR_NOT_ENOUGH_MONEY`） |
| `mql_error_int_code` | `int` | MQL4 error の数値（例：`134`） |
| `mql_error_description` | `string` | MQL4 error の説明 |
| `stack_trace` | `string` | server 側の stack trace（diagnostic 用） |
| `command_type_name` | `string` | error を発生させた RPC |

### high-level — `MT4Service` / `MT4Sugar`

Sugar layer は backend error を `app/Helper/errors.py` にある domain exception に変換します。

| Exception | 発生する状況（context による） |
|-----------|--------------------------------|
| `OrderRejected` | `order_send` / `place_order` の失敗 |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` の失敗 |
| `ConnectivityError` | reconnect / session / handshake の問題 |
| `RateLimitExceeded` | client 側の rate-limit guard が作動した場合 |
| `MT4Error` | base class / その他の error |

各 `MT4Error` には任意の `.code` と `.details` attribute があり、message には元の low-level error が含まれます。

---

## MQL4 error code（`MqlErrorCode`）

### 取引 server と共通 code

| Code | Constant | 意味 |
|------|----------|------|
| **0** | `ERR_NO_ERROR` | error なし（成功） |
| **1** | `ERR_NO_RESULT` | error はないものの、処理結果を確認できない |
| **2** | `ERR_COMMON_ERROR` | 一般的な error |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | 取引 parameter が無効 |
| **4** | `ERR_SERVER_BUSY` | 取引 server が混雑している |
| **5** | `ERR_OLD_VERSION` | terminal version が古い |
| **6** | `ERR_NO_CONNECTION` | 取引 server に接続できない |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | 権限が不足している |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | request の送信頻度が高すぎる |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | 取引操作が正常に機能しない |
| **64** | `ERR_ACCOUNT_DISABLED` | 口座が無効になっている |
| **65** | `ERR_INVALID_ACCOUNT` | 口座が無効 |
| **128** | `ERR_TRADE_TIMEOUT` | 取引が timeout した |
| **129** | `ERR_INVALID_PRICE` | price が無効 |
| **130** | `ERR_INVALID_STOPS` | stop が無効（SL/TP が price に近すぎる） |
| **131** | `ERR_INVALID_TRADE_VOLUME` | 取引 volume が無効 |
| **132** | `ERR_MARKET_CLOSED` | 市場が閉まっている |
| **133** | `ERR_TRADE_DISABLED` | 取引が無効になっている |
| **134** | `ERR_NOT_ENOUGH_MONEY` | 資金が不足している |
| **135** | `ERR_PRICE_CHANGED` | price が変化した |
| **136** | `ERR_OFF_QUOTES` | quote を取得できない（price がない） |
| **137** | `ERR_BROKER_BUSY` | broker 側が混雑している |
| **138** | `ERR_REQUOTE` | broker から requote が返された |
| **139** | `ERR_ORDER_LOCKED` | order が lock されている |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | long position のみ許可されている |
| **141** | `ERR_TOO_MANY_REQUESTS` | request が多すぎる |
| **145** | `ERR_TRADE_MODIFY_DENIED` | 変更が拒否された（order が市場に近すぎる） |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | trade context が使用中 |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | broker が expiration の設定を拒否した |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | 未決済 order / pending order が多すぎる |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | hedge が禁止されている |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO rule により禁止されている |

> **4000以上**の code（`ERR_NO_MQLERROR`、`ERR_ZERO_DIVIDE` など）は MQL4 の *runtime* error で、API 取引では通常発生しません。enum 全体には112項目あります。全一覧は `mrpc_mt4_error_pb2` の `MqlErrorCode` を確認してください。

---

## error の詳細を確認する

### low-level（`MT4Account`）

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ 注文 #{result.ticket} を {result.price:.5f} で開始しました")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("資金が不足しています — volume を減らすか、証拠金を追加してください")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("市場が閉まっています — 取引時間内に再度お試しください")
    else:
        print(f"取引に失敗しました: {e.error.mql_error_description} (code {code})")
```

### high-level（`MT4Sugar`）

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ 注文 #{ticket} を開始しました")
except OrderRejected as e:
    print(f"注文が拒否されました: {e}")      # message に server error が含まれる
    print(f"詳細: {e.details}")     # payload（symbol、lots など）
except MT4Error as e:
    print(f"SDK エラー: {e}")
```

---

## 一時的な error の retry

一部の code は**一時的な error**を示します。短い backoff を挟んで再試行できる場合があります。

`ERR_SERVER_BUSY`（4）、`ERR_NO_CONNECTION`（6）、`ERR_TOO_FREQUENT_REQUESTS`（8）、
`ERR_TRADE_TIMEOUT`（128）、`ERR_PRICE_CHANGED`（135）、`ERR_OFF_QUOTES`（136）、
`ERR_BROKER_BUSY`（137）、`ERR_REQUOTE`（138）、`ERR_TRADE_CONTEXT_BUSY`（146）、
`ERR_TOO_MANY_REQUESTS`（141）。

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1秒、2秒、…
                continue
            raise
    raise RuntimeError(f"{max_retries}回試行しましたが失敗しました")
```

**恒久的な error（retry しない）：** `ERR_NOT_ENOUGH_MONEY`（134）、`ERR_INVALID_STOPS`（130）、`ERR_INVALID_TRADE_VOLUME`（131）、`ERR_MARKET_CLOSED`（132）、`ERR_TRADE_DISABLED`（133）。request の内容や取引条件を修正してください。

---

## 推奨事項

### ✅ 行うこと

1. **取引 call を `try/except` で囲む** — MT4 は exception で失敗を報告します。
2. **`e.error.mql_error_int_code` を確認する** — error の理由に応じて処理を分けます。
3. **magic number ではなく `MqlErrorCode` enum を使う** — `134` ではなく `ERR_NOT_ENOUGH_MONEY` を指定します。
4. **一時的な code のみ、短い backoff を挟んで retry する**。

### ❌ 避けること

1. **`returned_code` を確認しない** — MT4 にはありません。ticket が返れば成功です。
2. **恒久的な error を retry しない** — 資金不足、無効な stop、市場の close など。
3. **exception を握りつぶさない** — `e.error.mql_error_description` を log に記録します。

---

## 早見表

| 分類 | Code | 対応 |
|------|------|------|
| **成功** | 0（`ERR_NO_ERROR`）+ ticket が返る | 次の処理へ進む |
| **一時的な error** | 4、6、8、128、135、136、137、138、141、146 | 少し待ってから再試行 |
| **無効な request** | 3、129、130、131 | parameter を修正 |
| **取引制限** | 132、133、140、149、150 | 取引条件を確認 |
| **上限** | 134、148 | volume を減らす / order を決済 |
| **口座 / 権限** | 7、64、65 | 口座と権限を確認 |

---

## 関連項目

- [ENUMs Usage Reference](ENUMS_USAGE_REFERENCE.md) — protobuf enum 一覧
- [MT4Account APIリファレンス](../MT4Account/MT4Account.Master.Overview.md) — low-level API
- [User Code sandboxガイド](USERCODE_SANDBOX_GUIDE.md) — 実際の error-handling pattern
