# 10분 만에 첫 프로젝트 만들기 (Python)

> **직접 따라 하는 빠른 시작** — MetaTrader 4와 PyMT4를 사용해 처음부터 실행 가능한 거래 프로젝트를 만들어 봅니다.

---

## 0단계: API 키 발급

MetaRPC 엔드포인트(`mt4.mrpc.pro:443`)에 연결하려면 API 키가 필요합니다.
1. [https://mrpc.pro/signup](https://mrpc.pro/signup)에서 무료로 가입합니다.
2. [https://mrpc.pro/my](https://mrpc.pro/my) 대시보드에서 API 토큰을 생성합니다.
3. 환경 변수나 연결 설정에 토큰을 지정합니다.

---

## 1단계: 프로젝트 만들기

트레이딩 봇용 새 디렉터리를 만듭니다.

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

패키지를 설치합니다.

```bash
pip install MetaRpcMT4
```

---

## 2단계: 거래 코드 작성

`main.py`를 만들고 다음 프로그램 전체를 붙여 넣습니다.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect에서 세션 ID 생성과 인증을 자동으로 처리합니다.
    account = MT4Account(
        user=12345678,            # MT4 로그인 ID
        password="your_password",   # MT4 비밀번호
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # 또는 mrpc.pro/my에서 발급한 API 키
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # 브로커의 MT4 서버 이름
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"잔액: {summary.account_balance}, 자산: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## 3단계: 프로그램 실행

애플리케이션을 실행합니다.

```bash
python main.py
```

예상 출력(값은 계좌에 따라 다릅니다):

```text
잔액: 10000.00, 자산: 10000.00
```

---

## 🚀 다음 단계

축하합니다! MetaTrader 4에 직접 gRPC로 연결했습니다. 다음 자료도 살펴보세요.
- 실시간 tick을 구독하려면 **[gRPC 스트리밍](GRPC_STREAM_MANAGEMENT.md)**을 확인합니다.
- 터미널의 핵심 메서드 18개는 **[API 참조](../MT4Account/MT4Account.Master.Overview.md)**에서 살펴봅니다.
- **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**에서 고수준 위험 관리와 자동 정규화 방법을 알아봅니다.
