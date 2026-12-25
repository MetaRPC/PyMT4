# 심볼 목록

> 계정에서 사용할 수 있는 전체 심볼 목록과 각 심볼의 이름 및 인덱스를 제공합니다.

**API 정보:**

* **저수준 API:** `MT4Account.symbols(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **페이로드:** `SymbolsData`

## 💬 핵심만 보기

* **무엇인가요?** 브로커가 이 계정에 제공하는 모든 종목을 `(name, index)` 쌍으로 반환합니다.
* **왜 필요한가요?** 실행 중 거래 가능한 심볼을 확인하고 사용자 입력이 유효한지 검사할 수 있습니다.
* **언제 쓰나요?** 시작 시 심볼 선택 목록을 만들거나, 처음 보는 이름의 시세를 조회하거나 거래하기 전에 사용합니다.

---

## 🎯 용도

* 브로커가 제공하는 전체 심볼 목록
* 사용 전에 심볼 이름 검증
* 다른 호출에서 사용할 이름 → 인덱스 조회표 구성

---

## 메서드 시그니처

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message SymbolsRequest {
}
```

**페이로드 메시지:**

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

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `SymbolsData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | 사용 가능한 모든 심볼 |

각 `SymbolNameInfo` 항목:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `symbol_name` | `str` | 심볼 이름 (예: `"EURUSD"`) |
| `symbol_index` | `int` | 브로커가 지정한 인덱스 |

---

## 🧩 참고 사항과 팁

* **필드 이름에 유의하세요.** 반복 필드명은 PascalCase인 `SymbolNameInfos`입니다. `symbol_name_infos`가 아니라 `data.SymbolNameInfos`를 사용하세요.
* **심볼 이름은 브로커가 정합니다.** 심볼에 접미사 (`EURUSD.m`, `EURUSD-ECN`)가 붙을 수 있으므로 `"EURUSD"`가 그대로 있다고 가정하지 말고 목록을 확인하세요.
* **이 메서드는 목록을 제공하며 매매 규칙은 제공하지 않습니다.** 랏 제한, 소수 자릿수, 거래 모드는 [symbol_params_many](symbol_params_many.md)에서, 가격은 [quote](quote.md)에서 확인하세요.
* **Market Watch.** 일부 브로커에서는 시세 조회 전에 심볼을 선택해야 합니다. [symbol_select](symbol_select.md)를 참고하세요.

---

## 🔗 사용 예제

### 1) 심볼 목록과 개수 확인

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"심볼 {len(names)}개, 예: {names[:8]}")
    return names
```

### 2) 접미사를 고려해 심볼 존재 여부 확인

브로커가 붙인 접미사를 고려해 원하는 심볼이 있는지 확인합니다.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # 기본 심볼 이름으로 시작하는 첫 번째 항목을 대신 선택합니다
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}'을(를) 찾지 못해 '{matches[0]}'을(를) 사용합니다")
        return matches[0]
    raise ValueError(f"{wanted!r}에 맞는 심볼이 없습니다")
```

### 3) 이름 → 인덱스 매핑

다른 곳에서 재사용할 조회표를 만듭니다.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ 주의할 점

* **필드명을 잘못 쓰지 마세요.** 필드명은 대문자 S와 복수형을 사용하는 `SymbolNameInfos`입니다. 흔히 `AttributeError`가 발생하는 원인입니다.
* **접미사.** `"EURUSD"`를 고정값으로 사용하지 말고 실제 목록을 기준으로 찾아 접미사를 사용하는 브로커에도 대응하세요.
* **심볼 목록만 제공합니다.** 가격이나 매매 규칙은 포함되지 않으므로 [quote](quote.md) 및 [symbol_params_many](symbol_params_many.md)와 함께 사용하세요.

---

## 🧪 테스트 제안

* **목록이 비어 있지 않은지 확인.** 연결된 데모 계좌의 `SymbolNameInfos`에 여러 항목이 있고 이름이 고유한지 확인합니다.
* **심볼 확인.** `resolve_symbol("EURUSD")`가 목록에 실제로 존재하는 이름을 반환하는지 확인합니다.
* **매핑 무결성.** 이름 → 인덱스 매핑 길이가 심볼 목록과 같고 중복 이름이 없는지 확인합니다.

---

## 📚 관련 문서

* [시세](quote.md)
* [심볼 파라미터](symbol_params_many.md)
* [심볼 선택 (Market Watch)](symbol_select.md)

* **돌아가기:** [심볼 및 시세 — 개요](Symbols_Quotes.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
