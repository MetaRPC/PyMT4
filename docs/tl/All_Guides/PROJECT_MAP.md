# 🗺️ Mapa ng Proyekto ng PyMT4

> Ang buong proyekto bilang isang annotated tree, may mga link. **Ang mga link ay tumuturo sa *pangkalahatang-ideya* ng seksyon, hindi sa mga page ng indibidwal na method** — buksan ang isang pangkalahatang-ideya para tingnan ang mga method nito.

---

## 🧱 Ang tatlong layer

Binuo ang PyMT4 sa tatlong magkakahiwalay na layer. Puwedeng pumasok ang code mo sa alinmang antas.

| Layer | Source | Ano ang ginagawa | Pangkalahatang-ideya |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Convenience sa ibabaw ng Service: SL/TP batay sa pips, sizing batay sa risk, normalization ng presyo/volume, trailing/breakeven, batch close/cancel, watchers. | [Pangkalahatang-ideya ng MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | Typed facade: madaling lagda (string timeframes, masks, sort), unpacked na Python data (walang raw proto). Ito ang ginagamit ng karamihan ng code. | [Pangkalahatang-ideya ng MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | Low-level gRPC: proto request/reply, connect/session, auto-reconnect, streaming. Dito nakabatay ang lahat ng iba pa. | [Pangkalahatang-ideya ng MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
Ang code mo  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 Tree ng repository

- **`PyMT4/`** — ugat ng repo (mga layer ng SDK + runnable demo project)
  - **`app/`** — ang mid-level / high-level na mga layer
    - `MT4Service.py` — source ng **Layer 2** → [Pangkalahatang-ideya ng MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — source ng **Layer 3** → [Pangkalahatang-ideya ng MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (domain exceptions), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — low-level gRPC layer (kasama sa repo)
    - `mt4_account.py` — source ng **Layer 1** → [Pangkalahatang-ideya ng MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — generated gRPC / protobuf stubs (ang raw contract)
  - **`Strategy/`** — ang strategy library (ini-import ng mga orchestrator example)
    - **`orchestrator/`** — ang limang orchestrator → [Pangkalahatang-ideya ng Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — mga preset ng strategy at risk
  - **`examples/`** — runnable demos (ang numbered menu), pinapatakbo mula sa `main.py`
    - `main.py` — interactive menu / CLI runner → [Pagsisimula](GETTING_STARTED.md)
    - **`0_common/`** — shared helpers (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (ang MT4 credentials mo) · protobuf inspector (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [Pangkalahatang-ideya ng MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [Pangkalahatang-ideya ng MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [Pangkalahatang-ideya ng MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Pangkalahatang-ideya ng Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [Gabay sa User Code Sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — ang documentation site na ito (tingnan ang mapa sa ibaba)
  - `mkdocs.yml` — config ng docs site · `.github/workflows/` — CI

---

## 📚 Tree ng dokumentasyon

- **`docs/`**
  - [Unang Pahina](../index.md) — unang pahina ng site
  - **`All_Guides/`** — ang mga gabay (Pagsisimula, Ang Una Mong Proyekto, Talasalitaan, Sync vs Async, gRPC Streaming, ENUMs, Mga Return Code, …); i-browse ang mga ito sa kaliwang navigation o sa [site ng dokumentasyon](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — low-level gRPC docs → [pangkalahatang-ideya](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(mga page bawat method sa loob)*
  - **`MT4Service/`** — typed facade docs → [pangkalahatang-ideya](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(mga page bawat grupo sa loob)*
  - **`MT4Sugar/`** — convenience API docs → [pangkalahatang-ideya](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(mga page bawat grupo sa loob)*
  - **`Strategies/`** — ang mga orchestrator → [pangkalahatang-ideya](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(mga page bawat strategy sa loob)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — assets at theme

> Ang mga folder na `MT4Account/`, `MT4Service/`, `MT4Sugar/` at `Strategies/` ang naglalaman ng mga detail page. Sa disenyo, ang mapang ito ay nagli-link lamang sa kanilang **mga pangkalahatang-ideya** — ang bawat pangkalahatang-ideya ang index papunta sa sarili nitong mga page.

---

## 🎯 Aling layer ang dapat mong gamitin?

- **Karamihan ng trading apps → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** Pinoprotektahan ka ng SL/TP batay sa pips, risk sizing, at auto-normalization mula sa off-quote at invalid-volume na pagtanggi.
- **Custom execution → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** Typed calls kapag ikaw mismo ang namamahala sa sizing/normalization.
- **Kontrol sa antas ng protocol → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** Raw proto structures at streams.
