# 🗺️ PyMT4 專案地圖

> 以一棵附註解的目錄樹與連結呈現整個專案。**連結只指向各區段的*總覽*，不會指向個別方法頁面** — 開啟總覽後，即可再深入查看其中的方法。

---

## 🧱 三層架構

PyMT4 由三個彼此解耦的層構成。你的程式碼可從任一層進入。

| 層級 | 原始檔 | 功能 | 總覽 |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service 之上的便利介面：依 pip 設定 SL/TP、依風險計算部位大小、價格／交易量正規化、移動停損／保本、批次平倉／取消，以及監看器。 | [MT4Sugar 總覽](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | 具型別的包裝層：友善簽章（字串 timeframe、mask、排序），以及已解開的 Python 資料（不必處理原始 proto）。大多數程式碼使用這一層。 | [MT4Service 總覽](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | 低階 gRPC：proto 請求／回覆、連線／工作階段、自動重新連線、串流。其餘功能都建立在這一層之上。 | [MT4Account 總覽](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
你的程式碼  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 儲存庫目錄樹

- **`PyMT4/`** — 儲存庫根目錄（SDK 各層與可執行的示範專案）
  - **`app/`** — 中階／高階層
    - `MT4Service.py` — **第 2 層**原始檔 → [MT4Service 總覽](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **第 3 層**原始檔 → [MT4Sugar 總覽](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py`（領域例外）、`rate_limit.py`
  - **`package/MetaRpcMT4/`** — 低階 gRPC 層（隨儲存庫提供）
    - `mt4_account.py` — **第 1 層**原始檔 → [MT4Account 總覽](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — 產生的 gRPC / protobuf stub（原始契約）
  - **`Strategy/`** — 策略庫（由 orchestrator 範例匯入）
    - **`orchestrator/`** — 五個 orchestrator → [Strategies 總覽](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — 策略與風險 preset
  - **`examples/`** — 可執行的示範（編號選單），由 `main.py` 啟動
    - `main.py` — 互動式選單 / CLI 執行器 → [入門指南](GETTING_STARTED.md)
    - **`0_common/`** — 共用輔助工具（`demo_helpers.py`、`progress_bar.py`）與 `settings.json`（你的 MT4 憑證）· protobuf inspector（18）→ [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account 總覽](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service 總覽](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar 總覽](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies 總覽](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [UserCode 沙箱](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — 本文件網站（見下方文件地圖）
  - `mkdocs.yml` — 文件網站設定 · `.github/workflows/` — CI

---

## 📚 文件目錄樹

- **`docs/`**
  - [首頁](../index.md) — 登陸頁
  - **`All_Guides/`** — 各份指南（入門指南、第一個專案、詞彙表、同步與非同步、gRPC 串流、ENUM、傳回碼等）；可從左側導覽或[文件網站](https://metarpc.github.io/PyMT4/)瀏覽
  - **`MT4Account/`** — 低階 gRPC 文件 → [總覽](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(內含各方法頁面)*
  - **`MT4Service/`** — 具型別包裝層文件 → [總覽](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(內含各群組頁面)*
  - **`MT4Sugar/`** — 便利 API 文件 → [總覽](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(內含各群組頁面)*
  - **`Strategies/`** — orchestrator → [總覽](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(內含各策略頁面)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — 資源與主題

> `MT4Account/`、`MT4Service/`、`MT4Sugar/` 與 `Strategies/` 資料夾存放詳細頁面。此地圖依設計只連結這些區段的**總覽** — 每個總覽都是通往其自身頁面的索引。

---

## 🎯 該使用哪一層？

- **大多數交易應用 → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)。** 依 pip 設定 SL/TP、依風險計算部位大小並自動正規化，可避免因報價偏離或交易量無效而被拒單。
- **自訂執行邏輯 → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)。** 當你自行管理部位計算與正規化時，使用具型別的呼叫。
- **通訊協定層級控制 → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)。** 直接處理原始 proto 結構與串流。
