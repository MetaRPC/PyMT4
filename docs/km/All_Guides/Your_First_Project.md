# project ដំបូងរបស់អ្នកក្នុង ១០ នាទី (Python)

> **ចាប់ផ្តើមរហ័សដោយអនុវត្តផ្ទាល់** — បង្កើត project ជួញដូរដែលដំណើរការបានជាមួយ MetaTrader 4 និង PyMT4 ពីសូន្យ។

---

## ជំហានទី ០៖ ទទួល API Key របស់អ្នក

ដើម្បីភ្ជាប់ទៅ endpoint MetaRPC (`mt4.mrpc.pro:443`) សូមទទួល API key របស់អ្នក៖
1. ចុះឈ្មោះដោយឥតគិតថ្លៃនៅ [https://mrpc.pro/signup](https://mrpc.pro/signup)។
2. បង្កើត API token ក្នុងផ្ទាំងគ្រប់គ្រងរបស់អ្នកនៅ [https://mrpc.pro/my](https://mrpc.pro/my)។
3. កំណត់ token របស់អ្នកក្នុងបរិស្ថាន ឬការកំណត់ការភ្ជាប់។

---

## ជំហានទី ១៖ បង្កើត project របស់អ្នក

បង្កើតថតថ្មីសម្រាប់ bot ជួញដូររបស់អ្នក៖

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

ដំឡើងកញ្ចប់៖

```bash
pip install MetaRpcMT4
```

---

## ជំហានទី ២៖ សរសេរកូដជួញដូររបស់អ្នក

បង្កើត `main.py` ហើយបិទភ្ជាប់កម្មវិធីពេញលេញខាងក្រោម៖

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ការបង្កើត Session ID នៅពេល Connect និងការផ្ទៀងផ្ទាត់អត្តសញ្ញាណ ត្រូវបានគ្រប់គ្រងដោយស្វ័យប្រវត្តិ
    account = MT4Account(
        user=12345678,            # គណនីចូល MT4 របស់អ្នក
        password="your_password",   # ពាក្យសម្ងាត់ MT4 របស់អ្នក
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # ឬ key របស់អ្នកពី mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # ឈ្មោះម៉ាស៊ីនមេ MT4 របស់ broker
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"សមតុល្យ៖ {summary.account_balance}, មូលធនសុទ្ធ៖ {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## ជំហានទី ៣៖ ដំណើរការកម្មវិធី

ដំណើរការកម្មវិធីរបស់អ្នក៖

```bash
python main.py
```

លទ្ធផលរំពឹងទុក (តម្លៃអាស្រ័យលើគណនីរបស់អ្នក)៖

```text
សមតុល្យ៖ 10000.00, មូលធនសុទ្ធ៖ 10000.00
```

---

## 🚀 ជំហានបន្ទាប់

អបអរសាទរ! អ្នកបានបង្កើតការភ្ជាប់ gRPC ដោយផ្ទាល់ទៅ MetaTrader 4 ដោយជោគជ័យ។ បន្ទាប់មក៖
- ស្វែងយល់ **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** ដើម្បីស្តាប់ tick ផ្ទាល់។
- ពិនិត្យ **[ឯកសារយោង API](../MT4Account/MT4Account.Master.Overview.md)** សម្រាប់ method ស្នូល terminal ទាំង ១៨។
- សិក្សាពីការគ្រប់គ្រងហានិភ័យកម្រិតខ្ពស់ និងការធ្វើឱ្យស្តង់ដារដោយស្វ័យប្រវត្តិក្នុង **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**។
