# 開発計画・Quality Gate

2026-12-17：Repository 作成済み。Cloud 起動障害あり。製品実装・依存導入・Build・実機検証は未実施。Phase の開始はユーザー指示に従う。

| Phase | 範囲 |
|---|---|
| 0 — Planning | 製品要求、正本・Schema、Offline、主要 Decision、Repository 文書 |
| 1 — Foundation | Cloud 起動、Harness・Skill/MCP の確認、固定 Toolchain、Rune Headless、最小 Core/UI Fixture、SQLite 一時 DB、Windows/Android Build・実機経路、OAuth テスト |
| 2 — Core System | 承認済み Resource 仕様、永続化、検索・同期 |
| 3 — Application | 承認済み UI、Core API 利用、画面証拠、Windows 基本機能 |
| 4 — Mobile & Evaluation | Android/Windows 実機、配布更新・性能、Rune 正式採用判断 |

Phase 1 では製品 Schema、製品同期、本格 UI、専用 Server を実装しない。

## Quality Gate

| 項目 | 必要な証拠 |
|---|---|
| 環境 | OS、CPU、Memory/Disk、Git HEAD、固定 Version、Setup 結果 |
| Core 独立 | cargo check/test/tree、UI 型非露出、最小別 Caller |
| 依存 | Cargo.lock と必要 Patch の実測確認 |
| SQLite | 一時 DB 操作、Transaction、製品仕様確定後の回帰 Test |
| UI | 実読した Screenshot、Tree、操作 Script、Native Window |
| Platform | Windows EXE、Android APK、実機操作・更新時のデータ保持 |
| Security | 外部 Tool の License/Source/Security 確認、依存脆弱性、秘密情報非公開 |
| 性能 | 代表端末、件数、操作、測定方法に基づく CPU/GPU/Memory/Scroll の実測 |

Cloud で検証できる項目と実機固有項目を分離する。検証失敗は実際のエラーと影響範囲を記録。未実施は未検証とし、PR Merge は承認を得る。
