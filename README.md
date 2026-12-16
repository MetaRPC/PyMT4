# PyMT4 SDK — Cloud Python SDK for MetaTrader 4 (MT4)

[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docs](https://img.shields.io/badge/docs-PyMT4-0083ff.svg)](https://metarpc.github.io/PyMT4/)
[![Cloud](https://img.shields.io/badge/VPS-Not_Required-success.svg)](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_home&utm_content=pymt4_en)
[![Platform](https://img.shields.io/badge/OS-Linux%20|%20macOS%20|%20Windows%20|%20Docker-brightgreen.svg)](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_home&utm_content=pymt4_en)

> **Python client for the MetaRPC MetaTrader 4 gRPC API.**
> Read account data, stream prices and send trading requests from your application on Windows, macOS or Linux. MetaRPC runs the remote MT4 terminal on Windows; broker access, account permissions and service availability still apply.

**Connect to MT4.** [Find the Python MT4 install command and docs](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_en&platform=mt4#mt4). [Preview the Python REST request in LiveCodes](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt4--python%22) without a key. To check a [connected MT4 demo terminal](https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&utm_source=github&utm_medium=referral&utm_campaign=mt4_first_read&utm_content=pymt4_en), run the copied example privately. Keep keys out of the browser editor. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_en) from Germany and Singapore.

In VS Code, use the [read-only Python snippet](https://github.com/MetaRPC/MetaRPC/tree/main/editor) `mrpc-mt4` to check a connected demo terminal. It prints only the HTTP status.

[Check five sample quotes in Python](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoicHl0aG9uIiwic291cmNlIjoiIyBNZXRhUlBDIHwgU3ludGhldGljIHF1b3RlcyBpbiBpbnRlZ2VyIHBvaW50cywgdGltZXMgaW4gbXMuIE5vIGFjY291bnQgbmVlZGVkLlxuZGVmIGNoZWNrKGJpZCwgYXNrLCBhZ2VfbXMpOlxuICAgIGlmIGFnZV9tcyA8IDA6XG4gICAgICAgIHJldHVybiBcImZ1dHVyZVwiXG4gICAgaWYgYWdlX21zID4gMjAwMDpcbiAgICAgICAgcmV0dXJuIFwic3RhbGVcIlxuICAgIGlmIGFzayA8IGJpZDpcbiAgICAgICAgcmV0dXJuIFwiY3Jvc3NlZFwiXG4gICAgcmV0dXJuIGZcInNwcmVhZD17YXNrIC0gYmlkfVwiXG5cblxuZm9yIGJpZCwgYXNrLCB0aW1lIGluIFtcbiAgICAoMTA4NDIwLCAxMDg0MzIsIDk4MDApLCAoMTA4NDIwLCAxMDg0MzIsIDc5OTkpLFxuICAgICgxMDg0MzIsIDEwODQyMCwgOTkwMCksICgxMDg0MjAsIDEwODQzMiwgMTAwMDEpLFxuICAgICgxMDg0MjAsIDEwODQyMCwgODAwMCksXG5dOlxuICAgIHByaW50KGNoZWNrKGJpZCwgYXNrLCAxMDAwMCAtIHRpbWUpKVxuIiwiZXhlY3V0b3JzIjpbeyJjb21waWxlciI6eyJpZCI6InB5dGhvbjMxMiIsImxpYnMiOltdLCJvcHRpb25zIjoiIn0sInN0ZGluIjoiIiwiYXJndW1lbnRzIjoiIn1dfV19) in Compiler Explorer. Try changing the age of an MT4 quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check).

<details>
<summary>MT4 SDK setup in 16 languages</summary>

[English](https://mrpc.pro/sdks/python?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_en&platform=mt4#mt4) · [Русский](https://mrpc.pro/sdks/python?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_ru&platform=mt4#mt4) · [中文](https://mrpc.pro/sdks/python?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_zh&platform=mt4#mt4) · [日本語](https://mrpc.pro/sdks/python?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_ja&platform=mt4#mt4) · [한국어](https://mrpc.pro/sdks/python?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_ko&platform=mt4#mt4) · [Español](https://mrpc.pro/sdks/python?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_es&platform=mt4#mt4) · [हिन्दी](https://mrpc.pro/sdks/python?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_hi&platform=mt4#mt4) · [Français](https://mrpc.pro/sdks/python?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_fr&platform=mt4#mt4) · [العربية](https://mrpc.pro/sdks/python?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_ar&platform=mt4#mt4) · [Português](https://mrpc.pro/sdks/python?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_pt&platform=mt4#mt4) · [ไทย](https://mrpc.pro/sdks/python?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_th&platform=mt4#mt4) · [বাংলা](https://mrpc.pro/sdks/python?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_bn&platform=mt4#mt4) · [اردو](https://mrpc.pro/sdks/python?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_ur&platform=mt4#mt4) · [Tiếng Việt](https://mrpc.pro/sdks/python?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_vi&platform=mt4#mt4) · [Türkçe](https://mrpc.pro/sdks/python?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_tr&platform=mt4#mt4) · [Bahasa Indonesia](https://mrpc.pro/sdks/python?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=pymt4_id&platform=mt4#mt4)

</details>

---

## ⚡ Why MetaRPC PyMT4?

- **Hosted terminal**: Run your Python application separately from the managed MT4 terminal. Check the [service pricing](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_pricing&utm_content=pymt4_en#pricing) and [terminal-cost calculator](https://mrpc.pro/tools/terminal-cost?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_cost&utm_content=pymt4_en) before connecting.
- **gRPC transport**: Read data and send requests through the hosted gateway. End-to-end timing depends on the network, broker and operation; measure it with your own demo account.
- **Broker compatibility**: Verify the exact server name, account type and permitted operations with a disposable demo account. Availability can differ between brokers and their accounts.
- **Automatic Session Management**: Session GUID (`id`) is generated automatically by the server upon connection and attached to all subsequent requests.
- **Asyncio Native**: Modern asynchronous Python design with automatic reconnection, heartbeat monitoring, and resilience.

---

## 📦 Installation

```bash
pip install MetaRpcMT4
```

---

## 🏃 How to Run Examples

**Porting an MT4 order table?** The [offline migration notebook in 16 languages](https://github.com/MetaRPC/MetaRPC/tree/main/migration) compares six REST response pairs. Start with `/OpenedOrders`. MT4 uses one order list, while MT5 separates pending orders and positions. The notebook runs on sample data without SDK credentials.

Clone the repository and run the examples out-of-the-box:

```bash
git clone https://github.com/MetaRPC/PyMT4.git
cd PyMT4/examples
pip install MetaRpcMT4

# Put your MT4 login/password in examples/0_common/settings.json
# (api_key defaults to "TRIAL"; set your own key to lift the 1-terminal-per-IP limit)

# 1. Interactive menu:
python main.py

# 2. Or run one example directly (by number or alias):
python main.py 1          # low-level general operations
python main.py sugar      # sugar basics

# 3. Override the API key / server via environment (read by demo_helpers):
export MRPC_API_KEY="your_api_key_here"        # Windows PowerShell: $env:MRPC_API_KEY="your_api_key_here"
python main.py
```

---

## 🚀 Quick Start

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 1. Initialize account with your credentials
    # Sign up at https://mrpc.pro/signup to get your free API key
    account = MT4Account(
        user=12345678,                      # Your MT4 Login
        password="your_mt4_password",        # Your MT4 Password
        grpc_server="mt4.mrpc.pro:443",      # Cloud gRPC Endpoint
        api_key="your_mrpc_api_key"          # From https://mrpc.pro/my
    )

    # 2. Connect by broker server name
    print("Connecting to MetaTrader 4 Cloud...")
    await account.connect_by_server_name("MetaQuotes-Demo", base_chart_symbol="EURUSD", timeout_seconds=30)
    print("Connected successfully!")

    # 3. Get real-time account summary
    summary = await account.account_summary()
    print(f"Balance: ${summary.account_balance:,.2f}")
    print(f"Equity:  ${summary.account_equity:,.2f}")
    print(f"Free Margin: ${summary.account_margin_free:,.2f}")

    # 4. Fetch live quotes
    quote = await account.quote("EURUSD")
    print(f"EURUSD Bid: {quote.bid} | Ask: {quote.ask}")

if __name__ == "__main__":
    asyncio.run(main())
```

---

## 🔑 Getting Your API Key & Free Trial

1. **Sign Up**: Create your free account at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=pymt4_en).
2. **Copy API Key**: Open your portal dashboard at [https://mrpc.pro/my](https://mrpc.pro/my) and grab your personal API token.
3. **Connect**: Pass your key in code or set the `MRPC_API_KEY` environment variable:
   ```bash
   export MRPC_API_KEY="your_api_token_here"
   ```

---

## 🌐 Production Endpoints

| Environment | Host / URL | Port | Protocol | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **MT4 Production gRPC** | `mt4.mrpc.pro` | `443` | TLS / gRPC | High-throughput trading & streaming |
| **Interactive API UI (Swagger)** | [https://mt4.mrpc.pro/apiui](https://mt4.mrpc.pro/apiui) | `443` | HTTPS / REST | Interactive REST endpoints & testing |
| **Portal Dashboard** | [https://mrpc.pro/my](https://mrpc.pro/my) | `443` | HTTPS | Manage terminals, copiers & keys |
| **Account Registration** | [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=pymt4_en) | `443` | HTTPS | Create an account; hosted usage has separate service charges |

---

## Broker and service requirements

Use the exact MT4 broker server and credentials for the account you intend to test. Confirm read access, symbol availability, trading permissions and market hours before sending orders. A connection to one server does not establish support for every broker or prop-firm account.

This SDK uses gRPC. The REST API and its interactive console are separate interfaces; REST headers and examples are not interchangeable with gRPC method calls and metadata.

MetaRPC provides APIs and software infrastructure. It does not hold or manage customer trading funds or provide investment advice. The open-source SDK licence does not include free hosted terminal usage.

---

## 📚 Complete Documentation & Code Examples

- 📖 [Comprehensive Documentation](https://metarpc.github.io/PyMT4/)
- 🚀 [10-Minute First Project Guide](https://metarpc.github.io/PyMT4/All_Guides/Your_First_Project/)
- 📡 [Live Tick & Bar gRPC Streaming](https://metarpc.github.io/PyMT4/All_Guides/GRPC_STREAM_MANAGEMENT/)
- 💼 [Order Execution & Position Management](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
- 💡 [Example Scripts & Strategies](https://github.com/MetaRPC/PyMT4/tree/main/examples)

## 📄 License

This SDK is open-sourced under the [MIT License](LICENSE).  
Cloud infrastructure and API services are operated by [MetaRPC](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_home&utm_content=pymt4_en).

