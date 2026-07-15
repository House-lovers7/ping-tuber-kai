<!-- generated-by: scripts/generate_engineering_docs.py -->
# ping-tuber-kai — アーキテクチャ・システム構成

> 生成日: 2026-07-15 / 対象: `ping-tuber-kai` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 論理アーキテクチャ

```mermaid
flowchart LR
    User["利用者 / Operator"]
    User --> System["Project boundary"]
    System --> C1_scripts["scripts\nscripts"]
    System --> C2_src["src\nsrc"]
    System --> C3_main["main\nsrc/ping_tuber_kai/main.py"]
    System -.-> E1["X API"]
    Tests["Tests: 5 files"] -. verifies .-> System
```

## 配備・実行構成

```mermaid
flowchart TB
    Source["Source + manifests"] --> Build["Build / validation"]
    Build --> R1["config (`.github/workflows/ci.yml`)"]
    Gate["Human approval: deploy / migration / external send"] -. controls .-> Build
```

## コンポーネント責務

| Component | Path | 責務 |
|---|---|---|
| `scripts` | `scripts` | CLI・バッチ・運用入口 |
| `src` | `src` | 中核実装。詳細は配下moduleを参照 |
| `main` | `src/ping_tuber_kai/main.py` | 実行entrypoint |

### 検出したruntime / service

- `config (`.github/workflows/ci.yml`)`

## 実装境界

- UI/入口: UI route未検出
- API: API route未検出
- Data: 永続schema未検出
- External: X API

## セキュリティ境界

- 認証・回復性の実装シグナル: resilience (`src/ping_tuber_kai/voicevox/client.py`)
- 設定名: example/sourceから未検出（値は収集していない）
- deploy、migration、外部送信、課金はHuman Approval Gate対象。
