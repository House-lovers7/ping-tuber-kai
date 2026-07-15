<!-- generated-by: scripts/generate_engineering_docs.py -->
# ping-tuber-kai — 非機能要件・SLO/SLI

> 生成日: 2026-07-15 / 対象: `ping-tuber-kai` / 確度: [高]
> 実装・manifest・既存資料の静的棚卸しに基づく。外部サービスの稼働状態と本番構成は未検証。

## 現在コード化されている品質ゲート

| Gate | Command | 根拠 |
|---|---|---|
| test | `pytest` | manifest script |

- test files: 5（`tests/test_player.py`, `tests/test_lipsync.py`, `tests/__init__.py`, `tests/test_voicevox.py`, `scripts/test_pygame_display.py`）
- quality/CI config: `.github/workflows/ci.yml`
- security/resilience signal: resilience (`src/ping_tuber_kai/voicevox/client.py`)

## 計測すべきSLI

| Boundary | SLI | 最初の計測根拠 |
|---|---|---|
| CLI/Job | exit code・処理件数・失敗件数・処理時間 | `src/ping_tuber_kai/main.py` |

## SLOの状態

[高] 合意済みSLO数値はrepository内の実装・資料から確認できていない。任意の99%や2秒を現在要件として記載しない。利用者、運用時間帯、障害コスト、予算を確認してから、上記SLIごとにtarget/window/error budgetを決める。

## 運用境界

- runtime/config: config (`.github/workflows/ci.yml`)
- required config names: example/sourceから未検出
- 外部integration: X API
- rollbackはcode、schema、generated artifact、provider設定を分ける。production操作は人間承認後に行う。
