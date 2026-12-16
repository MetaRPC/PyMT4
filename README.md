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

[Check five sample quotes in Python](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoicHl0aG9uIiwic291cmNlIjoiIyBNZXRhUlBDIHwgU3ludGhldGljIHF1b3RlcyBpbiBpbnRlZ2VyIHBvaW50cywgdGltZXMgaW4gbXMuIE5vIGFjY291bnQgbmVlZGVkLlxuZGVmIGNoZWNrKGJpZCwgYXNrLCBhZ2VfbXMpOlxuICAgIGlmIGFnZV9tcyA8IDA6XG4gICAgICAgIHJldHVybiBcImZ1dHVyZVwiXG4gICAgaWYgYWdlX21zID4gMjAwMDpcbiAgICAgICAgcmV0dXJuIFwic3RhbGVcIlxuICAgIGlmIGFzayA8IGJpZDpcbiAgICAgICAgcmV0dXJuIFwiY3Jvc3NlZFwiXG4gICAgcmV0dXJuIGZcInNwcmVhZD17YXNrIC0gYmlkfVwiXG5cblxuZm9yIGJpZCwgYXNrLCB0aW1lIGluIFtcbiAgICAoMTA4NDIwLCAxMDg0MzIsIDk4MDApLCAoMTA4NDIwLCAxMDg0MzIsIDc5OTkpLFxuICAgICgxMDg0MzIsIDEwODQyMCwgOTkwMCksICgxMDg0MjAsIDEwODQzMiwgMTAwMDEpLFxuICAgICgxMDg0MjAsIDEwODQyMCwgODAwMCksXG5dOlxuICAgIHByaW50KGNoZWNrKGJpZCwgYXNrLCAxMDAwMCAtIHRpbWUpKVxuIiwiZXhlY3V0b3JzIjpbeyJjb21waWxlciI6eyJpZCI6InB5dGhvbjMxMiIsImxpYnMiOltdLCJvcHRpb25zIjoiIn0sInN0ZGluIjoiIiwiYXJndW1lbnRzIjoiIn1dfV19) in Compiler Explorer. Try changing the age of an MT4 quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check). [Check a live MT4 tick with on_symbol_tick](docs/MT4Account/5.%20Streaming_Methods/on_symbol_tick.md).

<details>
<summary>MT4 SDK setup and demo videos in 16 languages</summary>
<p>Choose your language to install the SDK. The video shows how to connect to MT4, read an account, open and close a trade, then disconnect. Follow along only on a demo account.</p>
<ul>
<li lang="en" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_en&amp;platform=mt4#mt4">English</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_en">Your first MT4 console workflow (4:51)</a></li>
<li lang="es" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_es&amp;platform=mt4#mt4">Español</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_es">Tu primer flujo de trabajo con MT4 (5:55)</a></li>
<li lang="pt" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_pt&amp;platform=mt4#mt4">Português</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_pt">Seu primeiro fluxo de trabalho no MT4 (5:41)</a></li>
<li lang="fr" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_fr&amp;platform=mt4#mt4">Français</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_fr">Votre premier parcours dans la console MT4 (5:50)</a></li>
<li lang="ru" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_ru&amp;platform=mt4#mt4">Русский</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_ru">Первый сценарий работы с MT4 (5:41)</a></li>
<li lang="zh" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_zh&amp;platform=mt4#mt4">中文</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_zh">首次使用 MT4 控制台 (5:45)</a></li>
<li lang="ja" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_ja&amp;platform=mt4#mt4">日本語</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_ja">MT4 コンソールを使ってみましょう (5:57)</a></li>
<li lang="ko" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_ko&amp;platform=mt4#mt4">한국어</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_ko">MT4 콘솔의 첫 번째 작업 흐름 (5:42)</a></li>
<li lang="vi" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_vi&amp;platform=mt4#mt4">Tiếng Việt</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_vi">Quy trình đầu tiên trên bảng điều khiển MT4 (4:51)</a></li>
<li lang="id" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_id&amp;platform=mt4#mt4">Bahasa Indonesia</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_id">Alur kerja pertama Anda di konsol MT4 (5:24)</a></li>
<li lang="th" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_th&amp;platform=mt4#mt4">ไทย</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_th">เริ่มใช้งานคอนโซล MT4 ครั้งแรก (5:03)</a></li>
<li lang="tr" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_tr&amp;platform=mt4#mt4">Türkçe</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_tr">MT4 konsolunda ilk iş akışınız (5:27)</a></li>
<li lang="ar" dir="rtl"><a href="https://mrpc.pro/sdks/python?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_ar&amp;platform=mt4#mt4">العربية</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_ar">خطواتك الأولى في وحدة تحكم MT4 (5:42)</a></li>
<li lang="hi" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_hi&amp;platform=mt4#mt4">हिन्दी</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_hi">MT4 कंसोल में आपका पहला वर्कफ़्लो। (5:32)</a></li>
<li lang="bn" dir="ltr"><a href="https://mrpc.pro/sdks/python?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_bn&amp;platform=mt4#mt4">বাংলা</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_bn">MT4 কনসোলে আপনার প্রথম কাজের ধাপ। (5:32)</a></li>
<li lang="ur" dir="rtl"><a href="https://mrpc.pro/sdks/python?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=pymt4_ur&amp;platform=mt4#mt4">اردو</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=pymt4_ur">MT4 کنسول میں آپ کا پہلا ورک فلو۔ (5:19)</a></li>
</ul>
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

