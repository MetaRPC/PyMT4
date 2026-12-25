# PyMT4 入門指南

> **快速設定與總覽** — 幾分鐘內即可使用 PyMT4（面向 MetaTrader 4 的 Python）開始自動化交易。

---

## 🎯 PyMT4 是什麼？

**PyMT4** 是一套可用於生產環境、具型別安全的 Python 用戶端函式庫，可透過高效能 **gRPC** 與 **MetaTrader 4** 終端機互動。它省去複雜的 C++ DLL 包裝，並提供直接、可靠的程式化交易能力。

### 🌟 主要優勢
-  **高吞吐量**：原生 gRPC 串流，價格 tick 與交易執行可低於毫秒級。
-  **三層架構**：低階 gRPC（`MT4Account`）、具型別的包裝方法（`MT4Service`），以及高階便利介面（`MT4Sugar`）。
-  **穩定連線**：自動重新連線、指數退避，以及透明的通道修復。
-  **可用於生產環境**：已在機構帳戶、避險基金系統與自動化零售交易機器人中完整驗證。

---

## 📦 安裝

使用標準 Python 套件管理工具安裝 PyMT4：

```bash
pip install MetaRpcMT4
```

---

## 🔑 API Key 與驗證

連線至 MetaRPC 生產端點（`mt4.mrpc.pro:443`）需要 API key：

1. **註冊**：前往 [https://mrpc.pro/signup](https://mrpc.pro/signup) 免費建立帳戶。
2. **產生 API Key**：在 MetaRPC Portal 儀表板 [https://mrpc.pro/my](https://mrpc.pro/my) 進入 **API Keys**，產生並複製你的個人 API token。
3. **設定連線**：在連線設定中，連同伺服器位址（`mt4.mrpc.pro:443`）一併傳入 API key / token。

---

## 🆔 自動 Account ID 與驗證

MetaRPC 端點需要驗證並管理工作階段：
1. **`APIKey`**：來自 [https://mrpc.pro/my](https://mrpc.pro/my) 的個人驗證 token（先在 [https://mrpc.pro/signup](https://mrpc.pro/signup) 註冊）。此 token 會放在 `APIKey` 標頭中傳送。
2. **`id`**：由 `Connect` / `ConnectEx` 傳回的終端機工作階段 GUID（`terminalInstanceGuid`）。

> 💡 **無縫自動化**：連線時不必呼叫 `GetId`，也不必提供 `id` 標頭。伺服器會在連線成功後自動產生工作階段 GUID，並傳回給呼叫端。SDK 會自動擷取此工作階段 ID，並在後續所有請求與串流訂閱中，與你的 `APIKey` 一併附加。

## 🔌 最簡連線範例

以下示範如何初始化 `MT4Account`、連線至 MetaTrader 終端機，並讀取帳戶餘額：

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"餘額: {summary.account_balance}, 淨值: {summary.account_equity}")
```

---

## 🗺️ 文件閱讀路線

若要充分運用 PyMT4，建議依下列順序閱讀：

1.  **[第一個專案](Your_First_Project.md)** — 10 分鐘內建立並執行可運作的專案。
2.  **[專案地圖](PROJECT_MAP.md)** — 瞭解三個架構層與互動流程。
3.  **[詞彙表](GLOSSARY.md)** — MetaTrader 4 與演算法交易的核心術語。
4.  **[MT4 新手入門](MT4_For_Beginners.md)** — 逐步完成終端機設定與模擬帳戶。
5.  **[gRPC 串流](GRPC_STREAM_MANAGEMENT.md)** — 訂閱 tick、交易事件，以及訂單 ticket / 盈虧更新。
6.  **[傳回碼](RETURN_CODES_REFERENCE.md)** — 經紀商與閘道傳回碼完整參考。
