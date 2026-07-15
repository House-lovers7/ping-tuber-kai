<!-- generated-by: scripts/generate_engineering_docs.py -->
# ping-tuber-kai — 実装トレーサビリティ

> 生成日: 2026-07-15 / 対象: `ping-tuber-kai` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 根拠台帳

| 種別 | Path | 状態 |
|---|---|---|
| manifest | `pyproject.toml` | 静的確認済み |
| entrypoint | `src/ping_tuber_kai/main.py` | 静的確認済み |
| package/source | `scripts` | 静的確認済み |
| package/source | `src` | 静的確認済み |
| test | `tests/test_player.py` | 静的確認済み |
| test | `tests/test_lipsync.py` | 静的確認済み |
| test | `tests/__init__.py` | 静的確認済み |
| test | `tests/test_voicevox.py` | 静的確認済み |
| test | `scripts/test_pygame_display.py` | 静的確認済み |
| quality/CI | `.github/workflows/ci.yml` | 静的確認済み |
| existing docs | `README.md` | 静的確認済み |
| existing docs | `architecture.drawio` | 静的確認済み |
| existing docs | `docs/ARCHITECTURE.md` | 静的確認済み |
| existing docs | `docs/VOICEVOX_API.md` | 静的確認済み |
| existing docs | `docs/TECH_STACK.md` | 静的確認済み |
| existing docs | `docs/IMPLEMENTATION_PLAN.md` | 静的確認済み |
| existing docs | `assets/mouth/README.md` | 静的確認済み |

## 検出した検証command

- **test**: `pytest`

## 設定契約（名前のみ）

- example/sourceから環境変数名を検出できず

値、credential、顧客データは収集していない。設定のrequired/optional、format、取得元は各entrypointとruntimeで確認する。

## 既存文書との関係

- `README.md`
- `architecture.drawio`
- `docs/ARCHITECTURE.md`
- `docs/VOICEVOX_API.md`
- `docs/TECH_STACK.md`
- `docs/IMPLEMENTATION_PLAN.md`
- `assets/mouth/README.md`

既存ADR・公式schema・運用runbookがある場合はそれらを正典とし、generated docsは発見用索引として扱う。矛盾を見つけたら実装・正式文書・生成器のどれを直すかをreviewで決める。

## 未確認事項

- 動的route/schema/plugin、external gateway、mobile native設定。
- secret manager、provider console、production runtimeの値と適用version。
- migration適用状態、SLO実績、実データ量、owner/on-call。

## 更新ルール

- route/schema/screen/runtime構成を変更した差分では、対応する文書を同時更新する。
- 生成し直す前に手書き文書を正典へ昇格するか、生成対象外へ分離する。
- このディレクトリの `generated-by` marker付きファイルは本スクリプトで再生成できる。
