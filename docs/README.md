# 開発ドキュメント

2026-12-17 時点の初期基準線。確定 Decision の正本は decisions.md とし、詳細は責務別の文書へ分離する。未決定事項は承認前に実装契約としない。

| 文書 | 内容 |
|---|---|
| [製品要求・Decision](spec/decisions.md) | 目的、採用技術、未決定事項 |
| [System Architecture](architecture/system.md) | Core と UI の責務、依存境界 |
| [Resource・SQLite・同期](architecture/data.md) | 保存、Drive、検索、同期 |
| [Rune UI・Platform](architecture/platform.md) | UI 方針、Windows・Android、移行基準 |
| [開発計画・Quality Gate](development/roadmap.md) | Phase、検証、完了条件 |
| [Cloud 開発・初期検証](development/cloud-setup.md) | 起動障害、環境の分担、着手手順 |
| [Skill・MCP・外部資料](development/third-party-tools.md) | 固定候補、導入条件、参考実装 |

更新時は影響対象のみ修正し、Decision の変更は台帳へ反映する。外部仕様は公式資料と採用 Revision を優先する。
