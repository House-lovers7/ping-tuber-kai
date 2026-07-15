<!-- generated-by: scripts/generate_engineering_docs.py -->
# ping-tuber-kai — ADR-0001 現行アーキテクチャ選択

> 生成日: 2026-07-15 / 対象: `ping-tuber-kai` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## Status

Observed / Accepted as current implementation baseline — 2026-07-15

## Context

`ping-tuber-kai` の後発担当者が、現行コードに埋め込まれた選択を暗黙知のまま変更しないよう、観測できる選択と境界を記録する。当時の会議・採用理由が既存ADRにない項目は「Observed」として扱う。

## Decision

| Decision area | Current decision | Evidence |
|---|---|---|
| Runtime / framework | Python, Pydantic | `pyproject.toml` |
| Code boundary | scripts, src | `package/source layout` |
| Data boundary | 永続schemaをこのcheckoutでは採用していない、または外部管理 | `schema/migration未検出` |
| Integration boundary | X API | `dependency/config filename signal` |
| Quality gate | 5 test files / 1 quality configs | `.github/workflows/ci.yml` |

- 上表を次の設計変更までのbaselineとする。
- 既存ADRがある場合はそちらを優先し、このADRは索引・現況記録として扱う。
- framework、schema、配備単位、外部providerを変更する際は新しいADRで代替案と移行・rollbackを記録する。

## Consequences

- 変更影響: `scripts, src` の境界を跨ぐ変更はAPI/data/UI文書を同時更新する。
- 運用影響: `config (`.github/workflows/ci.yml`)` の変更は検証とrollback確認が必要。
- 未確認: production設定、動的route、外部console、secret値、当初の比較検討理由。

## Evidence

- `pyproject.toml`
