# 10 நிமிடங்களில் உங்கள் முதல் project (Python)

> **செய்முறை விரைவு தொடக்கம்** - MetaTrader 4 மற்றும் PyMT4 உடன் செயல்படும் வர்த்தக project-ஐ தொடக்கத்திலிருந்து உருவாக்குங்கள்.

---

## படி 0: உங்கள் API Key-ஐப் பெறுங்கள்

MetaRPC endpoint-களுடன் (`mt4.mrpc.pro:443`) இணைவதற்கு, உங்கள் API key-ஐப் பெறுங்கள்:
1. [https://mrpc.pro/signup](https://mrpc.pro/signup)-இல் இலவசமாகப் பதிவு செய்யுங்கள்.
2. [https://mrpc.pro/my](https://mrpc.pro/my)-இல் உள்ள உங்கள் dashboard-இல் API token-ஐ உருவாக்குங்கள்.
3. உங்கள் சூழலிலோ இணைப்பு உள்ளமைவிலோ token-ஐ அமைக்கவும்.

---

## படி 1: உங்கள் project-ஐ உருவாக்குங்கள்

உங்கள் வர்த்தக bot-க்கான புதிய கோப்பகத்தை உருவாக்குங்கள்:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

package-ஐ நிறுவுங்கள்:

```bash
pip install MetaRpcMT4
```

---

## படி 2: உங்கள் வர்த்தக code-ஐ எழுதுங்கள்

`main.py`-ஐ உருவாக்கி, பின்வரும் முழுமையான நிரலை ஒட்டுங்கள்:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect-இல் Session ID உருவாக்கமும் அங்கீகாரமும் தானாகக் கையாளப்படும்
    account = MT4Account(
        user=12345678,            # உங்கள் MT4 login
        password="your_password",   # உங்கள் MT4 கடவுச்சொல்
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # அல்லது mrpc.pro/my-இலிருந்து உங்கள் key
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # உங்கள் broker-இன் MT4 server பெயர்
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}, Equity: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## படி 3: நிரலை இயக்குங்கள்

உங்கள் பயன்பாட்டை இயக்குங்கள்:

```bash
python main.py
```

எதிர்பார்க்கப்படும் வெளியீடு (மதிப்புகள் உங்கள் கணக்கைப் பொறுத்தவை):

```text
Balance: 10000.00, Equity: 10000.00
```

---

## 🚀 அடுத்த படிகள்

வாழ்த்துக்கள்! MetaTrader 4-உடன் நேரடி gRPC இணைப்பை வெற்றிகரமாக நிறுவியுள்ளீர்கள். அடுத்து:
- நேரடி tick-களைக் கேட்க **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)**-ஐ ஆராயுங்கள்.
- 18 முக்கிய terminal method-களுக்கும் **[API குறிப்பு](../MT4Account/MT4Account.Master.Overview.md)**-ஐப் பாருங்கள்.
- **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**-இல் உயர்நிலை risk மேலாண்மை மற்றும் தானியங்கி normalization பற்றி அறியுங்கள்.
