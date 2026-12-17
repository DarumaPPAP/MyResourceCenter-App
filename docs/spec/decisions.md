# 製品要求・Decision

## 目的

自分が収集した Resource を Desktop・Mobile で閲覧する個人用アプリ。既存 MyResourceCenter を置き換えることは目的としない。Rust/Rune によるアプリ開発も実験目的に含む。Repository 名は MyResourceCenter-App、アプリ表示名は未決定。

## Decision 台帳

| ID | Decision | 状態 |
|---|---|---|
| D01 | System 開発は Rust | 確定 |
| D02 | UI Framework は Rune | 実験採用 |
| D03 | UI 非依存 Core、UI 交換可能な責務境界 | 確定 |
| D04 | Codex Cloud を主開発環境、GitHub Actions を Platform 別 Build/CI、Codex Local を実機検証・固有問題調査に利用 | 確定（2026-12-17、Local 中心の旧方針を更新） |
| D05 | PC・Mobile 展開 | 方針確定 |
| D06 | Ferrico・LightFeed を参考実装とする | 確定、Source・License の確認は別途 |
| D07 | SQLite | 方針確定、Binding は候補 |
| D08 | 選択済み 4 Skills と Context7 | 導入候補、未導入 |
| D09 | Tauri・Slint | UI 移行候補 |
| D10 | 閲覧専用 MVP・Local-first | 推奨、未承認 |
| D11 | 独立 Cargo Workspace | 推奨、未検証 |
| D12 | Windows・Android を優先、iOS は当面保留。Foundation で両対象の Build と実機検証経路を早期確認 | 方針確定（2026-12-17）、詳細な開発順は未決定 |
| D13 | 個人専用アプリ・資料本体は Google Drive API。Cloudflare R2/Workers は採用しない | 確定（2026-12-12） |
| D14 | Go は不採用。製品・新規開発支援 Tool の Go 実装や Go Toolchain は追加しない | 確定（2026-12-12） |

## MVP 候補（未承認）

一覧、詳細、検索、カテゴリ・タグ Filter、Resource 更新、必要時の資料閲覧。登録・編集・削除、全量 Download、RAG、AI 分析、専用 HTTP Server、独自アカウント管理は初期範囲外とする案。

## 未決定事項

閲覧専用か編集も含むか、資料種別と本文表示、MyResourceCenter の取得経路・Schema・安定 ID、認証 Scope と対象範囲、Offline・Cache・同期仕様、検索、UI、配布方法、アプリ表示名。依存する Decision は上流の要求確定後に行う。

現時点では環境構築と製品実装は未完了。技術採用方針と実際の動作保証を混同しない。
