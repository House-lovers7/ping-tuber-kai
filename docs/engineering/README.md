<!-- generated-by: scripts/generate_engineering_docs.py -->
# ping-tuber-kai — Engineering Handbook / Start Here

> 生成日: 2026-07-15 / 対象: `ping-tuber-kai` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 60分で把握する

1. コンセプト: VOICEVOX APIの mora（モーラ）タイミングデータを活用した、AIUEO母音ベースの高精度リップシンクPNGTuber。 / Why I Built This / なぜ作ったか
2. classification: `active_project` / stack: Python, Pydantic
3. install: `python3 -m venv .venv && . .venv/bin/activate`, `python3 -m pip install -e .`
4. run/check: `pytest`
5. entrypoint: `src/ping_tuber_kai/main.py`

## 実装スナップショット

| 項目 | 現在値 | 最初に読むpath |
|---|---:|---|
| package/component | 3 | `scripts` |
| API | 0 | 未検出 |
| entity | 0 | 未検出 |
| screen/entry UI | 0 | 未検出 |
| test files | 5 | `tests/test_player.py` |

## 最初に確認する既存の正典候補

- `README.md`
- `architecture.drawio`
- `docs/ARCHITECTURE.md`
- `docs/VOICEVOX_API.md`
- `docs/TECH_STACK.md`
- `docs/IMPLEMENTATION_PLAN.md`
- `assets/mouth/README.md`

既存ADR、OpenAPI、schema、運用runbookがある場合は、下記generated docsより先に読む。

## 引継ぎblocking / partial

| Priority | Requirement | 状態・理由 | Evidence |
|---|---|---|---|
| P1 | `entrypoints` | partial: entrypoint候補はあるが、利用形態・process・責務を実装pathに結び付けた説明が不足。 | `src/ping_tuber_kai/main.py` |
| P1 | `observability` | missing: 可観測性の実装証拠を特定できない。生成文書の一般要件・提案は現行実装の証拠ではない。 | `docs/engineering/05_nfr_slo.md` |
| P1 | `rollback` | missing: build/deploy可能だが実行可能なrollback手順がない。生成NFRもrelease前に定義としている。 | `docs/engineering/05_nfr_slo.md` |
| P1 | `security` | partial: security control実装signalはあるが、運用契約・owner・検証手順が不足。 | `.claude/settings.local.json` |
| P1 | `startup_and_verification_commands` | partial: commandは検出したが、依存導入→設定→起動→検証を再現できる手順、または起動/検証の片方が不足。 | `pyproject.toml` |

## 読む順番

1. [One Pager](./00_one_pager.md)
2. [技術スタック比較](./01_stack_comparison.md)
3. [アーキテクチャ・システム構成](./02_architecture.md)
4. [ADR](./03_adrs/ADR-0001-current-implementation-baseline.md)
5. [API定義](./04_api.md)
6. [データモデル・ER図](./05_data_model.md)
7. [非機能要件・SLO/SLI](./05_nfr_slo.md)
8. [画面設計](./06_screen_design.md)
9. [P50/P90見積り](./06_estimation.md)
10. [実装トレーサビリティ](./07_traceability.md)
11. [学習・保守ロードマップ](./08_learning_roadmap.md)

## 使い方

- generated docsは実装発見用handbook。既存ADR、OpenAPI、schema、runbookがある場合は既存正典を優先する。
- path・数・versionは静的検出した事実。目的やpath由来の責務は `[中]` の推定を含む。
- production、external console、secret値、migration適用状態は未確認。
