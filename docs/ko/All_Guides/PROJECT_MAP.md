# 🗺️ PyMT4 프로젝트 구성도

> 프로젝트 전체 구조와 관련 문서를 트리 형태로 정리했습니다. **링크는 개별 메서드 페이지가 아니라 섹션 개요로 연결됩니다.** 메서드별 상세 내용은 개요 페이지에서 확인하세요.

---

## 🧱 세 계층 구조

PyMT4는 서로 역할이 분리된 세 계층으로 구성됩니다. 필요에 따라 어느 계층에서든 개발을 시작할 수 있습니다.

| 계층 | 소스 | 역할 | 개요 |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service에 편의 기능을 더합니다. pip 단위 SL/TP, 위험 기반 포지션 크기 계산, 가격과 거래량 정규화, 추적 손절과 손익분기점 설정, 일괄 청산/취소, 감시 기능을 제공합니다. | [MT4Sugar 개요](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | 타입이 지정된 파사드(facade)입니다. `timeframe`을 문자열로 받고 `mask`와 정렬 조건을 쉽게 지정할 수 있는 시그니처를 제공합니다. 응답을 원시 protobuf 메시지가 아닌 Python 데이터로 변환해 반환하므로 대부분의 애플리케이션에서 이 계층을 사용합니다. | [MT4Service 개요](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | 저수준 gRPC 계층입니다. protobuf 요청과 응답, 연결 및 세션 관리, 자동 재연결, 스트리밍을 담당하며 다른 모든 계층의 기반이 됩니다. | [MT4Account 개요](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
사용자 코드  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC 게이트웨이 → MT4 터미널
```

---

## 🌳 저장소 구조

- **`PyMT4/`** — 저장소 루트(SDK 계층과 실행 가능한 데모 프로젝트)
  - **`app/`** — 중간 및 고수준 계층
    - `MT4Service.py` — **계층 2** 소스 → [MT4Service 개요](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **계층 3** 소스 → [MT4Sugar 개요](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py`(도메인 예외), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — 프로젝트에 포함된 저수준 gRPC 계층
    - `mt4_account.py` — **계층 1** 소스 → [MT4Account 개요](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — 생성된 gRPC/protobuf 스텁(원본 API 계약)
  - **`Strategy/`** — 전략 라이브러리(오케스트레이터 예제에서 가져와 사용)
    - **`orchestrator/`** — 5개 오케스트레이터 → [Strategies 개요](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — strategy 및 risk preset
  - **`examples/`** — 실행 가능한 데모(번호가 붙은 메뉴)입니다. `main.py`에서 실행합니다.
    - `main.py` — 대화형 메뉴/CLI 실행기 → [시작하기](GETTING_STARTED.md)
    - **`0_common/`** — 공용 도우미(`demo_helpers.py`, `progress_bar.py`)와 `settings.json`(MT4 인증 정보), protobuf inspector(18번 예제) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account 개요](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service 개요](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar 개요](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies 개요](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [사용자 코드 sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — 문서 사이트(아래 구조 참조)
  - `mkdocs.yml` — 문서 사이트 설정 · `.github/workflows/` — CI

---

## 📚 문서 트리

- **`docs/`**
  - [홈](../index.md) — 시작 페이지
  - **`All_Guides/`** — 가이드(시작하기, 첫 프로젝트, 용어집, 동기/비동기, gRPC 스트리밍, ENUM, 반환 코드 등)입니다. 왼쪽 메뉴나 [문서 사이트](https://metarpc.github.io/PyMT4/)에서 찾아볼 수 있습니다.
  - **`MT4Account/`** — 저수준 gRPC 문서 → [개요](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(메서드별 페이지 포함)*
  - **`MT4Service/`** — 타입이 지정된 파사드(facade) 문서 → [개요](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(그룹별 페이지 포함)*
  - **`MT4Sugar/`** — 편의 API 문서 → [개요](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(그룹별 페이지 포함)*
  - **`Strategies/`** — 오케스트레이터 문서 → [개요](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(전략별 페이지 포함)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — 리소스와 테마

> `MT4Account/`, `MT4Service/`, `MT4Sugar/`, `Strategies/` 폴더에는 상세 페이지가 있습니다. 이 구성도에서는 각 폴더의 **개요 페이지만 링크**합니다. 개요 페이지에서 해당 폴더의 하위 페이지로 이동할 수 있습니다.

---

## 🎯 어떤 계층을 선택할까요?

- **대부분의 거래 앱 → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** pip 단위 SL/TP, 위험 기반 포지션 크기 계산, 자동 정규화를 사용해 호가 범위를 벗어난 가격이나 허용되지 않는 거래량으로 인한 주문 거절을 줄일 수 있습니다.
- **주문 실행을 직접 제어하려면 → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** 포지션 크기와 정규화를 직접 관리하면서 타입이 지정된 메서드를 호출할 수 있습니다.
- **프로토콜 수준에서 제어하려면 → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** proto 구조와 스트림을 직접 다룹니다.
