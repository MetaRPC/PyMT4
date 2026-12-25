# PyMT4 を始めよう

> **セットアップと概要** — MetaTrader 4 用の Python ライブラリ PyMT4 を使い、取引自動化を始めましょう。

---

## 🎯 PyMT4 とは

**PyMT4** は、**gRPC** 経由で **MetaTrader 4** に接続する、型安全な Python クライアントライブラリです。複雑な C++ DLL wrapper を使わずに、Python から terminal と直接やり取りし、取引を自動化できます。

### 🌟 主な特長
- **高い処理性能**：ネイティブ gRPC streaming により、価格 tick や取引 execution を低遅延で処理します。
- **3 層アーキテクチャ**：低レベル gRPC（`MT4Account`）、型付き wrapper メソッド（`MT4Service`）、高レベルの便利な機能（`MT4Sugar`）で構成されています。
- **安定した接続**：自動再接続、指数 backoff、channel の自動復旧に対応します。
- **本番環境に対応**：機関投資家の口座、ヘッジファンドのシステム、自動売買 bot で動作が検証されています。

---

## 📦 インストール

Python の package manager を使って PyMT4 をインストールします。

```bash
pip install MetaRpcMT4
```

---

## 🔑 API key と認証

MetaRPC の本番 endpoint（`mt4.mrpc.pro:443`）に接続するには、API key が必要です。

1. **アカウントを作成**：[https://mrpc.pro/signup](https://mrpc.pro/signup) から無料アカウントを登録します。
2. **API key を発行**：MetaRPC Portal の dashboard（[https://mrpc.pro/my](https://mrpc.pro/my)）で **API Keys** を開き、個人用 API token を発行してコピーします。
3. **接続を設定**：接続設定に API key / token と server address（`mt4.mrpc.pro:443`）を指定します。

---

## 🆔 Account ID と認証の自動設定

MetaRPC endpoint への接続には、認証と session 管理が必要です。

1. **`APIKey`**：個人用の認証 token です。[https://mrpc.pro/signup](https://mrpc.pro/signup) から登録し、[https://mrpc.pro/my](https://mrpc.pro/my) で取得します。`APIKey` header に設定して送信します。
2. **`id`**：`Connect` / `ConnectEx` が返す terminal session GUID（`terminalInstanceGuid`）です。

> 💡 **session ID は自動で設定されます**：接続時に `GetId` を呼んだり、`id` header を指定したりする必要はありません。接続が確立すると、server が session GUID を生成して返します。SDK はこの ID を受け取り、以降の request や streaming subscription に `APIKey` とともに自動で付加します。

## 🔌 最小構成の接続例

`MT4Account` を初期化して MetaTrader terminal に接続し、口座残高を取得します。

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"残高: {summary.account_balance}, 有効証拠金: {summary.account_equity}")
```

---

## 🗺️ おすすめの読み進め方

PyMT4 の使い方を学ぶには、次の順に読むと全体像をつかみやすくなります。

1. **[最初のプロジェクト](Your_First_Project.md)** — 10 分で動かせるプロジェクトを作成します。
2. **[プロジェクト構成](PROJECT_MAP.md)** — 3 層アーキテクチャと各層の連携を確認します。
3. **[用語集](GLOSSARY.md)** — MetaTrader 4 とアルゴリズム取引の用語を確認します。
4. **[MT4 入門](MT4_For_Beginners.md)** — terminal の設定方法と demo 口座の使い方を確認します。
5. **[gRPC streaming](GRPC_STREAM_MANAGEMENT.md)** — tick、取引 event、order ticket／profit の更新を受信する方法を説明します。
6. **[Return code リファレンス](RETURN_CODES_REFERENCE.md)** — broker と gateway が返す return code を調べます。
