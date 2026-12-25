# Ang Una Mong Proyekto sa 10 Minuto (Python)

> **Hands-on na Mabilisang Simula** - Gumawa mula sa simula ng gumaganang trading project gamit ang MetaTrader 4 at PyMT4.

---

## Hakbang 0: Kunin ang API Key Mo

Para kumonekta sa MetaRPC endpoints (`mt4.mrpc.pro:443`), kunin ang API key mo:
1. Magrehistro nang libre sa [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. Gumawa ng API token sa dashboard mo sa [https://mrpc.pro/my](https://mrpc.pro/my).
3. Ilagay ang token sa environment o sa connection config.

---

## Hakbang 1: Gumawa ng Proyekto

Gumawa ng bagong directory para sa trading bot mo:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

I-install ang package:

```bash
pip install MetaRpcMT4
```

---

## Hakbang 2: Isulat ang Trading Code

Gumawa ng `main.py` at i-paste ang kumpletong programang ito:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Awtomatikong ginagawa ang Session ID sa Connect at ang authentication
    account = MT4Account(
        user=12345678,            # ang MT4 login mo
        password="your_password",   # ang MT4 password mo
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # o ang key mo mula sa mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # pangalan ng MT4 server ng broker mo
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## Hakbang 3: Patakbuhin ang Programa

Patakbuhin ang application:

```bash
python main.py
```

Inaasahang output (nakadepende ang mga value sa account mo):

```text
Balance: 10000.00, Equity: 10000.00
```

---

## 🚀 Mga Susunod na Hakbang

Binabati kita! Matagumpay kang nakapagtatag ng direktang gRPC connection sa MetaTrader 4. Susunod:
- Tuklasin ang **[Pamamahala ng gRPC Stream](GRPC_STREAM_MANAGEMENT.md)** para makinig sa live ticks.
- Tingnan ang **[Sanggunian ng API](../MT4Account/MT4Account.Master.Overview.md)** para sa lahat ng 18 pangunahing method ng terminal.
- Alamin ang high-level risk management at auto-normalization sa **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**.
