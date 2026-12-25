# Protobuf Inspector — 型を対話式に調べる

> **MT4 gRPC API の protobuf type、field、enum、data structure を調べる開発者向け対話式 tool**

---

## 🏛️ このtoolでできること

Protobuf Inspector は、MT4 gRPC API の構造を調べるための**対話式 command-line tool**です。

- type、field、enum の対話式検索
- protobuf message structure の確認
- field から検索 — 特定の field を持つ type を探す
- field type から検索 — double、string、enum などの型で field を探す
- enum value の確認 — 利用可能な enum value を一覧表示
- enum の使用箇所を検索
- filter を使った type の閲覧
- JSON export — documentation 用に type structure を export
- 統計情報 — field type、enum 数、各種集計値

このtoolは**オフライン**で動作します。生成済みの `MetaRpcMT4` protobuf descriptor を読み込むため、MT4 への接続は不要です。

---

## 🏁 使い始める

### Inspector を起動する

```bash
cd examples
python main.py inspect
```

対話式 prompt が表示されます。

```
===========================================================
MT4 PROTOBUF TYPES INSPECTOR
===========================================================

  Discovered 193 protobuf message types
  Discovered 18 enum types

  Type 'help' to see available commands
  Type 'list' to see all types
===========================================================

>
```

---

## 🧰 利用できる command

| Command | 説明 | 例 |
|---------|-------------|---------|
| `list` or `ls` | 利用可能な protobuf type をすべて表示 | `list` |
| `list --request` | Request type のみ表示 | `list --request` |
| `list --reply` | Reply type のみ表示 | `list --reply` |
| `<TypeName>` | 指定した type の構造を確認 | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | 指定した文字列を含む type を検索 | `search Order` |
| `field <name>` | 指定した field を持つ type を検索 | `field ticket` |
| `findtype <type>` | 指定した型の field をすべて検索 | `findtype double` |
| `enum <name>` | enum value をすべて表示 | `enum OrderSendOperationType` |
| `whereenum <name>` | enum の使用箇所を検索 | `whereenum OpenedOrderType` |
| `export <TypeName>` | type structure を JSON に export | `export OrderSendData` |
| `stats` | 詳細な統計情報を表示 | `stats` |
| `help` or `?` | help message を表示 | `help` |
| `exit` / `quit` / `q` | Inspector を終了 | `exit` |

---

## 実用例

### 例1：type の field を確認する

**入力 command：**
```
> OpenedOrderInfo
```

**表示例：**
```
TYPE: OpenedOrderInfo
===========================================================
FIELDS (19):
-----------------------------------------------------------
  #  1 comment                        : string
  #  2 commision                      : double
  #  3 expiration_time                : Timestamp
  #  4 lots                           : double
  #  5 magic_number                   : int32
  #  6 open_price                     : double
  #  7 profit                         : double
  #  8 stop_loss                      : double
  #  9 swap                           : double
  # 10 symbol                         : string
  # 11 take_profit                    : double
  # 12 ticket                         : int32
  # 13 position_index                 : int32
  # 14 order_type                     : OpenedOrderType
  # 15 sort_index                     : int32
  # 16 open_time                      : Timestamp
  # 17 account_login                  : int64
  # 18 expiration_time_utc            : Timestamp
  # 19 open_time_utc                  : Timestamp
```

---

### 例2：`ticket` field を持つ type を探す

**入力 command：**
```
> field ticket
```

**表示例：**
```
EXACT MATCH: field 'ticket' found in:
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitOrderInfo
    3. OnTradeOrderInfo
    4. OpenedOrderInfo
    5. OrderSendData
    6. TradeHistoryItemData
    7. TradeUnrealizedExtremaData
```

---

### 例3：注文操作 enum の value を確認する

MT4 では用途に応じて注文操作 enum を使い分けます。次は注文の**送信**に使う enum です。

**入力 command：**
```
> enum OrderSendOperationType
```

**表示例：**
```
ENUM: OrderSendOperationType
===========================================================
  OC_OP_BUY                                = 0
  OC_OP_SELL                               = 1
  OC_OP_BUYLIMIT                           = 2
  OC_OP_SELLLIMIT                          = 3
  OC_OP_BUYSTOP                            = 4
  OC_OP_SELLSTOP                           = 5
```

次は、**未決済注文や注文履歴**で返される enum です。

**入力 command：**
```
> enum OpenedOrderType
```

**表示例：**
```
ENUM: OpenedOrderType
===========================================================
  OO_OP_BUY                                = 0
  OO_OP_SELL                               = 1
  OO_OP_BUYLIMIT                           = 2
  OO_OP_SELLLIMIT                          = 3
  OO_OP_BUYSTOP                            = 4
  OO_OP_SELLSTOP                           = 5
  OO_OP_BALANCE                            = 6
  OO_OP_CREDIT                             = 7
```

**補足：** streaming event 内では `SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`）も使われます。[ENUMs Usage Reference](ENUMS_USAGE_REFERENCE.md) を参照してください。

---

### 例4：`Order` に関連する type をすべて探す

**入力 command：**
```
> search Order
```

**表示例：**
```
FOUND 32 TYPES MATCHING 'Order':
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitData
    3. OnOpenedOrdersProfitOrderInfo
    ...
   11. OpenedOrderInfo
   12. OpenedOrdersData
   ...
   27. OrderSendData
   28. OrderSendReply
   29. OrderSendRequest
   30. OrdersHistoryData
   31. OrdersHistoryReply
   32. OrdersHistoryRequest
```

---

### 例5：利用可能な type をすべて表示する

**入力 command：**
```
> list
```

**category ごとの表示例：**
```
AVAILABLE PROTOBUF TYPES (193)
-----------------------------------------------------------

[Request] (55 types):
    1. AccountSummaryRequest
    2. ConnectExRequest
    ...
   38. OrderSendRequest
   39. OrdersHistoryRequest
   ...

[Reply] (59 types):
    ...

[Data] (53 types):
    ...

[Info] (12 types):
    ...

[Other] (14 types):
    ...
```

---

### 例6：enum の使用箇所を探す

**入力 command：**
```
> whereenum OpenedOrderType
```

**表示例：**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### 例7：type を JSON に export する

**入力 command：**
```
> export OrderSendData
```

**表示例：**
```json
{
  "type_name": "OrderSendData",
  "full_name": "mt4_term_api.OrderSendData",
  "fields": [
    { "number": 1, "name": "ticket",        "type": "int32",     "label": "optional" },
    { "number": 2, "name": "volume",        "type": "double",    "label": "optional" },
    { "number": 3, "name": "price",         "type": "double",    "label": "optional" },
    { "number": 4, "name": "open_time",     "type": "Timestamp", "label": "optional" },
    { "number": 5, "name": "open_time_utc", "type": "Timestamp", "label": "optional" }
  ]
}
```

---

### 例8：統計情報を表示する

**入力 command：**
```
> stats
```

**表示例：**
```
PROTOBUF INSPECTOR STATISTICS
===========================================================

Message Types: 193 total
-----------------------------------------------------------
  Request         :  55 types
  Reply           :  59 types
  Data            :  53 types
  Info            :  12 types
  Other           :  14 types

Enum Types: 18 total
-----------------------------------------------------------
  Total enum values  : 99

  Top 5 largest enums:
    EnumOpenTerminalChartWithEaChatPeriod    :  22 values
    ENUM_QUOTE_HISTORY_TIMEFRAME             :   9 values
    OpenedOrderType                          :   8 values
    EnumOrderHistorySortType                 :   6 values
    OrderSendOperationType                   :   6 values

Field Types: 108 distinct types
-----------------------------------------------------------
  Top 10 most common field types:
    string               : 217 fields
    double               : 173 fields
    timestamp            :  73 fields
    int32                :  65 fields
    error                :  45 fields
    bool                 :  42 fields
    int64                :  38 fields
    uint64               :  16 fields
    uint32               :  13 fields
    ontradeorderinfo     :   5 fields

Total Fields: 816
===========================================================
```

---

## ℹ️ 対象範囲

Inspector は次の項目を対象にします。

- **message type：**193（MetaRpcMT4 の gRPC message type すべて）
- **enum：**18（enum value は合計99個）
- **field：**全 type で816個
- **field type：**異なる protobuf type が108種類

---

## よく使う enum

| Enum 名 | 説明 | 値の数 |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send` で指定する注文操作（`OC_OP_*`） | 6 |
| `OpenedOrderType` | 未決済注文や履歴に含まれる注文種別（`OO_OP_*`、BALANCE / CREDIT を含む） | 8 |
| `SUB_ORDER_OPERATION_TYPE` | streaming event 内の注文操作（`SUB_OP_*`） | 6 |
| `OrderCloseDeleteMode` | 成行注文の決済と pending order の削除を指定（`OCD_*`） | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` の並べ替え方法 | 4 |
| `EnumOrderHistorySortType` | `orders_history` の並べ替え方法 | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history` の timeframe | 9 |
| `EnumAccountTradeMode` | 口座種別：DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | 証拠金の計算方式 | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | `symbol_params_many` が返す symbol の取引可否 | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | streaming event の種類（OrderProfit / OrderUpdate） | 2 |

各 enum を使う method については [ENUMs Usage Reference](ENUMS_USAGE_REFERENCE.md) を参照してください。

---

## 機能

| 機能 | 説明 |
|---------|-------------|
| **大文字 / 小文字を区別しない検索** | `search Order` と `search order` は同じ結果 |
| **field 名の部分一致** | `field profit` で `profit` と `take_profit` を検索 |
| **type の分類** | `[Request]`、`[Reply]`、`[Data]`、`[Info]`、`[Other]` tag を表示 |
| **category filter** | `list --request`、`list --reply` |
| **field type の検索** | `findtype double` ですべての double field を検索 |
| **enum 使用箇所の追跡** | `whereenum <name>` で enum の使用箇所を表示 |
| **JSON export** | `export <TypeName>` で構造化 JSON を出力 |
| **詳細な統計** | `stats` で各種集計値を表示 |
| **protobuf field 番号** | field ごとに `#N` を表示 |
| **役立つ error message** | type が見つからない場合に候補を提案 |

---

## 実装の概要

Protobuf Inspector は Python reflection を使って次の処理を行います。

1. 起動時に protobuf type をすべて登録
2. memory 上に index を作成します（field 名→type、field type→field、enum→使用箇所）。
3. 即時検索と lookup を提供
4. 完全な metadata を含めて JSON に export

**source file：** `examples/0_common/16_protobuf_inspector.py`

**検索対象 module：**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (streaming events)
- `mt4_term_api_connection_pb2` (connection management)

---

## 技術メモ

- **MT4 接続は不要** — offline で type 定義を調べます。
- **即時検索** — memory 上の index を使って高速に lookup します。
- **開発用** — 本番利用を目的とした tool ではありません。
- **Python reflection** — protobuf の `DESCRIPTOR` API で introspection します。
- **JSON export** — 外部 documentation tool と互換性があります。

---

## この tool を使う場面

**Inspector は次のような用途に使えます。**

- MT4 gRPC API の構造を学ぶ
- "field not found" error を debug する
- 利用可能な protobuf type を調べる
- enum value を確認する
- API call に適した request / response type を探す
- code を書く前に message structure を把握する

**次の用途には使わないでください。**

- runtime data の確認（debugger を使ってください）
- 本番 code（この tool は開発用です）
- API 接続のテスト（demo 接続を使ってください）

---

## クイックスタート手順

```bash
# 1. Inspector を起動
cd examples
python main.py inspect

# 2. 利用可能な項目を一覧表示
> list

# 3. 必要な項目を検索
> search Order

# 4. type を確認
> OpenedOrderInfo

# 5. enum value を確認
> enum OrderSendOperationType

# 6. field を持つ type を検索
> field ticket

# 7. 型で field を検索
> findtype double

# 8. enum の使用箇所を確認
> whereenum OpenedOrderType

# 9. 詳細な統計情報を表示
> stats

# 10. JSON に export
> export OrderSendData
```

---

## トラブルシューティング

**Q：type が見つからない**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**A：** MT5 形式の名前で、MT4 には存在しません。`search` に一部の名前を指定して（例：`search Order`）、対応する MT4 type を探してください。

---

**Q：`*Request`、`*Reply`、`*Data`、`*Info` type の違いは？**

- `*Request` — API method に渡す input（送信する内容）
- `*Reply` — response 全体の envelope（`data` または `error` を含む）
- `*Data` — reply 内の payload（例：`OrderSendData`、`AccountSummaryData`）
- `*Info` — payload 内の構造化 record（例：`OpenedOrderInfo`、`HistoryOrderInfo`）

---

**Q：どの field が double で、どれが int32 ですか？**

```
> findtype double    # prices, volumes, profits
> findtype int32     # tickets, magic numbers, indices
> findtype string    # symbols, comments
```

---

## まとめ

Protobuf Inspector は、MT4 gRPC API の構造を調べるときに役立ちます。たとえば、次の確認に使えます。

1. 利用可能な type とその構造を**調べる**
2. message field の名前と型を**確認する**
3. field 名や型に関する問題を**debug する**
4. enum value と使用箇所を**確認する**
5. team 向けの JSON documentation を**出力する**

**覚えておきましょう：** command の一覧は、いつでも `help` で確認できます。

---

## 次に行うこと

- `python main.py inspect` を実行して調べてみましょう。
- API documentation は [MT4Account APIリファレンス](../MT4Account/MT4Account.Master.Overview.md) を参照してください。
- enum と method の対応は [ENUMs Usage Reference](ENUMS_USAGE_REFERENCE.md) を確認してください。
- code 例は [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md) を参照してください。
