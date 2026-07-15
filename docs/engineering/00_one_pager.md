<!-- generated-by: scripts/generate_engineering_docs.py -->
# ping-tuber-kai — One Pager / オンボーディング概要

> 生成日: 2026-07-15 / 対象: `ping-tuber-kai` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## コンセプト

VOICEVOX APIの mora（モーラ）タイミングデータを活用した、AIUEO母音ベースの高精度リップシンクPNGTuber。 / Why I Built This / なぜ作ったか

## 誰の何を解くか

- 対象領域: データ/分析/ナレッジ/リサーチ
- 想定利用者: リサーチャー/開発者/経営企画
- 価値仮説: 外部/公開データを収集し、正規化・スコアリング・要約して、意思決定用ダッシュボード/レポートに変換。

## 現在地

| 項目 | 観測結果 |
|---|---|
| 技術スタック | Python, Pydantic |
| API | 0 endpoint signal |
| データモデル | 0 unique entity signal |
| 画面 | 0 route/screen signal |
| 実行基盤 | config (`.github/workflows/ci.yml`) |
| package / module | 3 component signal |
| tests | 5 file signal |

## ソースマップ

| Component | Path | 責務 |
|---|---|---|
| `scripts` | `scripts` | CLI・バッチ・運用入口 |
| `src` | `src` | 中核実装。詳細は配下moduleを参照 |
| `main` | `src/ping_tuber_kai/main.py` | 実行entrypoint |

## 最初に使うコマンド

| 目的 | Command |
|---|---|
| `test` | `pytest` |

## 変更箇所の入口

| 変更対象 | 最初に読むpath | 同時に確認するもの |
|---|---|---|
| 実行・配備 | `.github/workflows/ci.yml` | 環境変数、service依存、rollback |
| 回帰検査 | `tests/test_player.py` | 変更対象に近いtestと全体check |

## 引継ぎ時の未解決ギャップ

| Priority | Requirement | 状態・理由 | Evidence |
|---|---|---|---|
| P1 | `entrypoints` | partial: entrypoint候補はあるが、利用形態・process・責務を実装pathに結び付けた説明が不足。 | `src/ping_tuber_kai/main.py` |
| P1 | `observability` | missing: 可観測性の実装証拠を特定できない。生成文書の一般要件・提案は現行実装の証拠ではない。 | `docs/engineering/05_nfr_slo.md` |
| P1 | `rollback` | missing: build/deploy可能だが実行可能なrollback手順がない。生成NFRもrelease前に定義としている。 | `docs/engineering/05_nfr_slo.md` |
| P1 | `security` | partial: security control実装signalはあるが、運用契約・owner・検証手順が不足。 | `.claude/settings.local.json` |
| P1 | `startup_and_verification_commands` | partial: commandは検出したが、依存導入→設定→起動→検証を再現できる手順、または起動/検証の片方が不足。 | `pyproject.toml` |

## スコープ境界

- [高] productionの稼働、外部provider設定、secret値は未確認。
- [高] API・DB・画面が未検出の場合は推測せず、実装入口の追加を課題として残す。
- [中] 初回変更前に `07_traceability.md` の根拠と未確認事項を確認する。
