# 10 分鐘完成第一個專案（Python）

> **動手快速開始** — 從零建立可運作的 MetaTrader 4 與 PyMT4 交易專案。

---

## 步驟 0：取得 API Key

若要連線至 MetaRPC 端點（`mt4.mrpc.pro:443`），請先取得 API key：
1. 前往 [https://mrpc.pro/signup](https://mrpc.pro/signup) 免費註冊。
2. 在儀表板 [https://mrpc.pro/my](https://mrpc.pro/my) 產生 API token。
3. 將 token 寫入環境變數或連線設定。

---

## 步驟 1：建立專案

為你的交易機器人建立新目錄：

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

安裝套件：

```bash
pip install MetaRpcMT4
```

---

## 步驟 2：撰寫交易程式碼

建立 `main.py`，並貼上下列完整程式：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect 時會自動產生工作階段 ID 並完成驗證
    account = MT4Account(
        user=12345678,            # 你的 MT4 登入帳號
        password="your_password",   # 你的 MT4 密碼
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # 或使用 mrpc.pro/my 的個人 key
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # 經紀商提供的 MT4 伺服器名稱
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"餘額: {summary.account_balance}, 淨值: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## 步驟 3：執行程式

執行你的應用程式：

```bash
python main.py
```

預期輸出（數值依帳戶而定）：

```text
餘額: 10000.00, 淨值: 10000.00
```

---

## 🚀 下一步

恭喜！你已成功與 MetaTrader 4 建立直接的 gRPC 連線。接下來可以：
- 閱讀 **[gRPC 串流](GRPC_STREAM_MANAGEMENT.md)**，瞭解如何接收即時 tick。
- 查看 **[API 參考](../MT4Account/MT4Account.Master.Overview.md)**，瞭解全部 18 個核心終端機方法。
- 在 **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** 瞭解高階風險管理與自動正規化。
