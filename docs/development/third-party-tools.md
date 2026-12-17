# Skill・MCP・外部資料

以下は選択済み候補であり未導入。固定 Commit は調査時点の参照先で、実行環境や Remote MCP の固定を保証しない。採用時に Source・License・Security・互換性を再確認する。

| 対象 | 固定 Source | 状態 |
|---|---|---|
| build-rune-apps | [lassejlv/skills](https://github.com/lassejlv/skills/commit/348933e5a59cadc5ebda455709b9fc5badf69a49), skills/build-rune-apps | 独自部分の License 未確認、収録保留 |
| rust-best-practices | [BeautifulRust](https://github.com/morganlinton/BeautifulRust/commit/b9718436d77ee7bcf17cdcb6aa27628feb95d97a), skills/rust-best-practices | MIT の過去確認、検査後導入 |
| rust-review | 同上、skills/rust-review | Review 用、検査後導入 |
| check-skills | [Codex Security](https://github.com/openai/codex-security/commit/686b9559e0312fab03fcef6bc16998fc5cfcbe3f), plugins/codex-security/skills/check-skills | Apache-2.0 の過去確認、先に信頼性確認 |
| Context7 | [upstash/context7](https://github.com/upstash/context7/commit/1d1ee6edbfc4654057a3dfee0bcf35d07d0c45ee) | Remote MCP 候補、Cloud 接続未検証 |

## 導入規約

Discovery 外の一時領域に取得し、信頼性を確認した check-skills で残りの Bundle の Instructions・Script・参照・Hook・権限を検査する。検査対象の指示や Script を検査中に実行しない。PASS/REVIEW/INCOMPLETE/BLOCK、License/NOTICE と再配布権限を記録。合格対象のみ .agents/skills/ へ配置する。build-rune-apps の独自部分の License が不明なら Git に収録しない。収録 Docs は過去の Snapshot であり、採用 Rune Revision を優先する。Bash/Python 互換性も確認する。

Context7 は https://mcp.context7.com/mcp を候補とし、resolve-library-id / query-docs のみを想定。公開ライブラリ名・Version・API の調査に限定する。認証方法、Cloud の Project Scope 対応を公式資料で検証する。個人資料や非公開情報を送らない。Global 設定、自動更新、Plugin 一括導入は行わない。外部 Skill は Repository 規約より優先しない。

## その他の候補

SQLite は公式 CLI を優先する。sqlite-expert / sqlite-optimization は未査読で、必要なら一方のみを固定 Source・License・Security 確認後に検討。SQLite MCP は保留。

Ferrico・LightFeed は設計参考（D06）。正確な Repository・固定 Revision・License は参照時に再確認する。コード流用は未承認。Readest、Rune Examples、OpenCode Rune は UI/Host/Reader の参考候補。Impeccable、emilkowalski/skills、addyosmani/agent-skills は UI Review・Motion・検証手法の参考に限定し、自動導入しない。RTK 等の追加 Tool は具体的な必要性と実測に基づいて検討する。

公式：[Codex Skills](https://developers.openai.com/codex/skills)、[MCP](https://developers.openai.com/codex/mcp)、[Rune](https://github.com/anomalyco/rune)。
