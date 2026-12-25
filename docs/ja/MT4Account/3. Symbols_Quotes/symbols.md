# symbol 一覧

> 口座で利用できるすべての symbol と、それぞれの index を取得します。

**API 情報：**

* **low-level API：** `MT4Account.symbols(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 要点

* **概要：** broker が口座で利用できるすべての instrument を `(name, index)` の組にして返します。
* **利点：** 実行時に取引可能な symbol を取得し、user input を検証できます。
* **用途：** 起動時、symbol 選択 UI の作成時、または未知の名前で quote / 取引を行う前に使います。

---

## 🎯 目的

* broker から symbol 一覧を取得
* 使用前に symbol 名を検証
* 他の call 用に name → index lookup を作成

---

## method の形式

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message SymbolsRequest {
}
```

**Payload message：**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `SymbolsData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | 利用可能なすべての symbol |

各 `SymbolNameInfo`：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `symbol_name` | `str` | symbol 名（例：`"EURUSD"`） |
| `symbol_index` | `int` | broker が割り当てた index |

---

## 🧩 補足とヒント

* **field 名に注意。** repeated field は PascalCase の `SymbolNameInfos` です。`symbol_name_infos` ではなく `data.SymbolNameInfos` を使います。
* **symbol 名は broker によって異なります。** `EURUSD.m`、`EURUSD-ECN` のような suffix が付く場合があります。`EURUSD` がそのまま存在すると決めつけず、一覧を確認してください。
* **これは symbol 一覧で、取引 rule ではありません。** lot 上限、桁数、取引 mode は [symbol_params_many](symbol_params_many.md)、price は [quote](quote.md) で確認します。
* **Market Watch。** quote の前に symbol の選択が必要な broker もあります。[symbol_select](symbol_select.md) を参照してください。

---

## 🔗 使用例

### 1）一覧と件数を取得

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"symbol 数: {len(names)}（例: {names[:8]}）")
    return names
```

### 2）suffix を考慮して symbol の有無を確認

broker 独自の suffix を許容しながら、指定した symbol があるか確認します。

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # 基本 symbol で始まる最初の名前を候補として使う
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' が見つからないため、'{matches[0]}' を使います")
        return matches[0]
    raise ValueError(f"{wanted!r} に一致する symbol がありません")
```

### 3）name → index map

他の場所でも再利用できる lookup を作成します。

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ 注意点

* **field 名の間違い。** `SymbolNameInfos`（大文字 S、複数形）です。よくある `AttributeError` の原因です。
* **suffix。** `"EURUSD"` を固定値として使わず、実際の一覧から解決してください。suffix を付ける broker にも対応できます。
* **一覧のみです。** price や取引 rule は含まれません。[quote](quote.md) / [symbol_params_many](symbol_params_many.md) と併用してください。

---

## 🧪 確認項目

* **空でないこと。** 接続済み demo 口座では `SymbolNameInfos` に複数の項目があり、名前が一意であること。
* **symbol の解決。** `resolve_symbol("EURUSD")` が一覧内に存在する名前を返すこと。
* **map の整合性。** name → index map の長さが symbol 一覧と一致し、重複名がないこと。

---

## 📚 関連項目

* [quote](quote.md)
* [symbol parameter](symbol_params_many.md)
* [symbol の選択（Market Watch）](symbol_select.md)

* **戻る：** [symbol と quote — 概要](Symbols_Quotes.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
