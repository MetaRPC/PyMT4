# 심볼 선택 (Market Watch)

> Market Watch에 심볼을 추가하거나 제거합니다.

**API 정보:**

* **저수준 API:** `MT4Account.symbol_select(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **페이로드:** `SymbolSelectData`

## 💬 핵심만 보기

* **무엇인가요?** 터미널의 Market Watch에서 심볼을 선택하거나 해제합니다 (선택 = 추가, 해제 = 제거).
* **왜 필요한가요?** 일부 브로커에서는 심볼을 선택하기 전까지 시세 조회나 거래를 허용하지 않습니다.
* **언제 쓰나요?** 아직 Market Watch에 없을 수 있는 심볼의 시세 조회나 거래 전에 사용합니다.

---

## 🎯 용도

* Market Watch에 심볼 추가
* Market Watch에서 심볼 제거
* `success` 값으로 작업 결과 확인

---

## 메서드 시그니처

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch에 추가, False = 제거
}
```

**페이로드 메시지:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbol` | `str` | 심볼 이름입니다. |
| `select` | `bool` | Market Watch에 추가하려면 `True`, 제거하려면 `False`입니다. 기본값은 `True`입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `SymbolSelectData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `success` | `bool` | 심볼 선택 / 해제 작업이 적용되면 True |

---

## 🧩 참고 사항과 팁

* **Market Watch에 없는 심볼은 시세를 조회하거나 거래하기 전에 선택하세요.** 일부 브로커는 선택되지 않은 심볼의 시세 요청이나 주문을 거부합니다.
* **정리가 필요하면 선택을 해제할 수 있습니다** (`select=False`). 단, 미결 주문이나 활성 subscription이 있는 심볼은 제거하지 마세요.
* **반복 호출해도 안전한 동작입니다.** 이미 선택된 심볼을 다시 선택해도 `success=True`를 반환합니다.
* **먼저 [symbols](symbols.md)에서 이름을 확인하세요.** 존재하지 않는 심볼을 선택하면 실패합니다.

---

## 🔗 사용 예제

### 1) 심볼을 사용할 수 있도록 준비

처음 사용하는 심볼을 조회하거나 거래하기 전에 호출하는 helper입니다.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"심볼 {symbol}을(를) 선택하지 못했습니다")
    return res.success

# 사용 예:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) 추가한 뒤 제거

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: Bid={q.bid} Ask={q.ask}")
    await account.symbol_select(symbol, False)   # 정리
```

### 3) 관심 목록 준비

전략에 필요한 모든 심볼을 미리 선택합니다.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("선택하지 못한 심볼:", missing)
    return ok
```

---

## ⚠️ 주의할 점

* **유효하지 않은 심볼.** 계정에 없는 이름을 선택하면 실패하거나 예외가 발생합니다. 먼저 [symbols](symbols.md)에서 확인하세요.
* **사용 중인 심볼은 선택 해제하지 마세요.** 미결 주문이나 활성 스트림이 있는 심볼을 제거하면 해당 작업에 문제가 생길 수 있습니다.
* **선택 성공이 즉시 데이터 제공을 보장하지는 않습니다.** `success=True`는 Market Watch에 추가됐다는 뜻이며 첫 시세가 준비되기까지 잠시 지연될 수 있습니다.

---

## 🧪 테스트 제안

* **유효한 심볼 선택.** `success=True`를 반환하고 이어지는 [quote](quote.md) 호출이 성공하는지 확인합니다.
* **선택 해제.** 선택된 심볼에 `select=False`를 전달하면 `success=True`를 반환하는지 확인합니다.
* **잘못된 이름.** 존재하지 않는 심볼에서 `success=False`를 반환하거나 `ApiExceptionMT4`가 발생하는지 확인합니다.

---

## 📚 관련 문서

* [심볼 목록](symbols.md)
* [시세](quote.md)
* [심볼 파라미터](symbol_params_many.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
