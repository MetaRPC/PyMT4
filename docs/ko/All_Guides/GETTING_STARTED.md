# PyMT4 시작하기

> **빠른 설치와 개요** — MetaTrader 4용 Python 라이브러리 PyMT4로 몇 분 만에 거래 자동화를 시작해 보세요.

---

## 🎯 PyMT4란?

**PyMT4**는 고성능 **gRPC**를 통해 **MetaTrader 4** 터미널과 통신하는 실서비스 환경에 적합하며 타입 안정성을 갖춘 Python 클라이언트 라이브러리입니다. 복잡한 C++ DLL 래퍼 없이 거래 기능을 직접, 안정적으로 실행할 수 있습니다.

### 🌟 주요 장점
- **높은 처리량:** 네이티브 gRPC 스트리밍으로 밀리초 미만의 지연으로 시세 틱을 전달하고 거래를 실행합니다.
- **3계층 구조:** 저수준 gRPC(`MT4Account`), 타입이 지정된 래퍼 메서드(`MT4Service`), 고수준 편의 기능(`MT4Sugar`)으로 구성됩니다.
- **안정적인 연결:** 자동 재연결, 지수형 재시도 대기와 자동 채널 복구를 지원합니다.
- **운영 환경을 고려한 설계:** 기관 계좌와 헤지펀드 시스템, 개인 트레이더용 자동매매 봇에서 검증되었습니다.

---

## 📦 설치

평소 사용하는 Python 패키지 관리자로 PyMT4를 설치합니다.

```bash
pip install MetaRpcMT4
```

---

## 🔑 API 키 및 인증

MetaRPC 프로덕션 엔드포인트(`mt4.mrpc.pro:443`)에 연결하려면 API 키가 필요합니다.

1. **가입:** [https://mrpc.pro/signup](https://mrpc.pro/signup)에서 무료 계정을 만듭니다.
2. **API 키 생성:** MetaRPC Portal([https://mrpc.pro/my](https://mrpc.pro/my))에 로그인해 **API Keys** 메뉴에서 개인 API 토큰을 생성하고 복사합니다.
3. **연결 설정:** 서버 주소(`mt4.mrpc.pro:443`)와 함께 API 키 또는 토큰을 연결 설정에 전달합니다.

---

## 🆔 세션 ID 자동 발급 및 인증

MetaRPC 엔드포인트를 사용하려면 인증과 세션 관리가 필요합니다.
1. **`APIKey`:** [https://mrpc.pro/my](https://mrpc.pro/my)에서 발급받는 개인 인증 토큰입니다. 먼저 [https://mrpc.pro/signup](https://mrpc.pro/signup)에서 가입해야 합니다. `APIKey` 헤더로 전송됩니다.
2. **`id`:** `Connect` / `ConnectEx`가 반환하는 터미널 세션 GUID(`terminalInstanceGuid`)입니다.

> 💡 **자동 처리:** 연결할 때 `GetId`를 호출하거나 `id` header를 직접 지정할 필요가 없습니다. 연결되면 서버가 세션 GUID를 생성해 반환합니다. SDK는 이 세션 ID를 자동으로 저장한 뒤, 이후의 모든 요청과 스트리밍 구독에 `APIKey`와 함께 첨부합니다.

## 🔌 최소 연결 예제

`MT4Account`를 초기화해 MetaTrader 터미널에 연결하고 계좌 잔액을 조회하는 기본 예제입니다.

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"잔액: {summary.account_balance}, 자산: {summary.account_equity}")
```

---

## 🗺️ 문서 읽기 순서

PyMT4를 효율적으로 익히려면 다음 순서로 살펴보세요.

1. **[첫 프로젝트 만들기](Your_First_Project.md)** — 10분 안에 작동하는 프로젝트를 만들고 실행합니다.
2. **[프로젝트 구성도](PROJECT_MAP.md)** — 3개 아키텍처 계층과 호출 흐름을 파악합니다.
3. **[용어집](GLOSSARY.md)** — MetaTrader 4 및 알고리즘 거래의 주요 용어를 확인합니다.
4. **[MT4 초보자 안내](MT4_For_Beginners.md)** — 터미널 설정과 데모 계좌 준비를 단계별로 진행합니다.
5. **[gRPC 스트리밍](GRPC_STREAM_MANAGEMENT.md)** — 시세 틱, 거래 이벤트, 주문 티켓 및 손익 업데이트를 구독합니다.
6. **[반환 코드](RETURN_CODES_REFERENCE.md)** — 브로커와 게이트웨이가 반환하는 코드를 모두 확인합니다.
