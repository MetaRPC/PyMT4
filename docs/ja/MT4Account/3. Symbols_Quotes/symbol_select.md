# symbol の選択（Market Watch）

> Market Watch に symbol を追加したり、削除したりします。

**API 情報：**

* **low-level API：** `MT4Account.symbol_select(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 要点

* **概要：** terminal の Market Watch で symbol を選択または解除します（select = 追加、deselect = 削除）。
* **利点：** symbol を選択するまで quote の取得や取引ができない broker があります。
* **用途：** Market Watch にない可能性がある symbol で quote / 取引を行う前に使います。

---

## 🎯 目的

* Market Watch に symbol を追加
* Market Watch から symbol を削除
* `success` で操作結果を確認

---

## method の形式

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request message：**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch に追加、False = 削除
}
```

**Payload message：**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbol` | `str` | symbol 名。 |
| `select` | `bool` | `True` で Market Watch に追加、`False` で削除。default は `True`。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `SymbolSelectData`

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `success` | `bool` | 選択 / 解除に成功すると True |

---

## 🧩 補足とヒント

* Market Watch にない symbol で quote / 取引を行う前に**選択してください**。未選択の symbol に対する data / order を拒否する broker があります。
* **不要になったら選択を解除**できます（`select=False`）。ただし、未決済注文や有効な subscription がある symbol は削除しないでください。
* **ほぼ冪等です。** 選択済みの symbol を再度選択すると `success=True` が返ります。
* [symbols](symbols.md) で**先に名前を検証**します。存在しない symbol の選択は失敗します。

---

## 🔗 使用例

### 1）symbol を利用可能な状態にする

初めて使う symbol で quote / 取引を行う前に呼び出す helper です。

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"{symbol} を選択できませんでした")
    return res.success

# 使用例：
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2）追加してから削除

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: Bid={q.bid} Ask={q.ask}")
    await account.symbol_select(symbol, False)   # 後片付け
```

### 3）watchlist を準備

strategy で使う symbol をあらかじめすべて選択します。

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("選択できなかった symbol:", missing)
    return ok
```

---

## ⚠️ 注意点

* **無効な symbol。** 口座にない名前の選択は失敗または exception になります。先に [symbols](symbols.md) で確認してください。
* **使用中の symbol を解除しないでください。** 未決済注文や live stream がある symbol を削除すると、それらに影響することがあります。
* **選択しても data がすぐ届くとは限りません。** `success=True` は Market Watch に追加されたことを示します。最初の quote が届くまで少し時間がかかる場合があります。

---

## 🧪 確認項目

* **有効な symbol を選択。** `success=True` が返り、その後の [quote](quote.md) が成功すること。
* **選択を解除。** 選択済み symbol に `select=False` を指定すると `success=True` が返ること。
* **無効な名前。** 存在しない symbol では `success=False` または `ApiExceptionMT4` が返ること。

---

## 📚 関連項目

* [symbol 一覧](symbols.md)
* [quote](quote.md)
* [symbol parameter](symbol_params_many.md)

* **戻る：** [symbol と quote — 概要](Symbols_Quotes.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
