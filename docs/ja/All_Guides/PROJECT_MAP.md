# 🗺️ PyMT4 プロジェクト構成

> プロジェクト全体の構成を、リンク付きのツリーで示します。リンク先は各 section の **overview ページ**です。個別 method のページへは直接移動しないため、overview から目的の説明を開いてください。

---

## 🧱 3つの layer

PyMT4 は、役割の異なる3つの layer で構成されています。用途に応じて、どの layer からでも利用できます。

| 層 | ソース | 役割 | 概要 |
| ----- | ------ | ---- | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | MT4Service を基盤にした便利な高レベル機能を提供します。pip 単位の SL/TP、risk に応じた lot size の計算、price / volume の正規化、trailing / breakeven、一括 close / cancel、監視処理を利用できます。 | [MT4Sugar overview](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | 型付き facade を提供します。文字列の timeframe、mask、sort など分かりやすい引数を使え、raw proto ではなく展開済みの Python data を受け取れます。多くのコードではこの layer が使いやすいでしょう。 | [MT4Service overview](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | low-level gRPC を担当します。proto request / reply、接続と session、自動再接続、streaming を扱い、他の layer の土台になります。 | [MT4Account overview](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
Your code  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 repository の構成

- **`PyMT4/`** — repository の root（SDK layer と実行可能な demo project）
  - **`app/`** — 中・高レベルの layer
    - `MT4Service.py` — **Layer 2** の source → [MT4Service overview](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **Layer 3** の source → [MT4Sugar overview](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py`（domain exception）、`rate_limit.py`
  - **`package/MetaRpcMT4/`** — low-level gRPC layer（vendor code）
    - `mt4_account.py` — **Layer 1** の source → [MT4Account overview](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — 生成された gRPC / protobuf stub（raw contract）
  - **`Strategy/`** — strategy library（orchestrator の例から import）
    - **`orchestrator/`** — 5つの orchestrator → [Strategies overview](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — strategy と risk の preset
  - **`examples/`** — 実行可能な demo（番号付き menu）。`main.py` から起動します。
    - `main.py` — 対話式 menu / CLI runner → [Getting Started](GETTING_STARTED.md)
    - **`0_common/`** — 共通 helper（`demo_helpers.py`、`progress_bar.py`）、`settings.json`（MT4 の認証情報）、protobuf inspector（18）→ [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account overview](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service overview](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar overview](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies overview](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [UserCode Sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — このドキュメント site（下の構成図を参照）
  - `mkdocs.yml` — docs site の設定 · `.github/workflows/` — CI

---

## 📚 ドキュメントの構成

- **`docs/`**
  - [Home](../index.md) — トップページ
  - **`All_Guides/`** — guide（Getting Started、Your First Project、Glossary、Sync vs Async、gRPC Streaming、ENUM、Return Code など）。左の nav または [docs site](https://metarpc.github.io/PyMT4/) から閲覧できます。
  - **`MT4Account/`** — low-level gRPC の説明 → [overview](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)（個別 method のページを含む）
  - **`MT4Service/`** — 型付き facade の説明 → [overview](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)（group ごとのページを含む）
  - **`MT4Sugar/`** — 便利な API の説明 → [overview](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)（group ごとのページを含む）
  - **`Strategies/`** — orchestrator の説明 → [overview](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)（strategy ごとのページを含む）
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — asset と theme

> `MT4Account/`、`MT4Service/`、`MT4Sugar/`、`Strategies/` の各 folder には詳細ページがあります。この構成図のリンク先は、設計上それぞれの **overview のみ**です。各 overview から個別ページへ進めます。

---

## 🎯 どの layer を使うべき？

- **一般的な取引 app → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)。** pip 単位の SL/TP、risk に応じた lot size 計算、自動正規化を利用できます。quote の範囲外の price や無効な volume による reject を避けやすくなります。
- **独自の execution 処理 → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)。** lot size の計算や値の正規化を自分で制御しながら、型付き call を利用したい場合に適しています。
- **protocol を直接制御 → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)。** raw proto structure と stream を直接扱いたい場合に適しています。
