# Cloud 開発・初期検証

## 現在の Blocker（2026-12-17、利用者報告）

対象 Repository の main は Cloud Environment に登録済み。初回起動で実行環境の機能情報の取得に失敗し、その後も起動中のまま接続不可。原因を確定できる診断記録はない。Clone、依存導入、App 起動、Test、環境公開は未実施。これは製品の Build 失敗を意味しない。

既存 Environment を削除せず起動を再試行する。必要に応じ [OpenAI Status](https://status.openai.com/) と公式サポートを確認する。障害の原因を推測で断定しない。

## 責務分担（D04）

| 環境 | 担当 |
|---|---|
| Codex Cloud | Linux で設計・実装、Core/SQLite Test、Headless UI、PR |
| GitHub Actions | Platform 別 Build/CI、Windows EXE、Android APK |
| Codex Local / 実機 | Native Window、日本語 IME、Android ADB、Google OAuth、性能計測 |

Cloud の容量・Network・Setup・MCP の対応は実際の環境で確認する。Android SDK/NDK を Cloud の通常タスクへ無条件に導入しない。GitHub Actions の利用条件は Repository の現行公開設定と Runner 種別に応じて確認し、課金変更は承認を得る。

## 着手手順（未実行）

### Gate 0：接続の読み取り専用検証

OS/Architecture、CPU/Memory/Disk、Clone 状態、Git status/HEAD、Rust/Cargo/Git の有無、Network 設定を確認する。失敗時は実際のエラーを報告。依存導入、Git 変更、環境公開はこの Gate の対象外。

### Goal A：Harness Setup

Gate 0 成功後、ユーザーの着手指示に従って AGENTS.md と既存設定を確認する。[外部 Tool 方針](third-party-tools.md) に従い検査・License 確認を通過した候補のみ Project Scope へ導入する。Cloud 上の Skill/MCP 利用可否を実測する。

### Goal B：Foundation

Goal A の結果を確認後、Rust/Rune の固定 Revision・Toolchain・全 Patch を決定して最小 Fixture で検証。Cloud の Headless 画像/Tree/Script を実読し、CI の Windows/Android Build と Local の実機検証を区別する。rusqlite bundled 一時 DB と本人端末での OAuth/PDF 取得を検証する。製品同期や本格 UI は対象外。

各 Goal の完了報告には固定 Version/SHA、実行コマンド、結果、画面証拠、未検証、残存リスクを含める。

参考：[Codex](https://developers.openai.com/codex/)、[AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)、[GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)、[GitHub Actions security](https://docs.github.com/en/actions/reference/security/secure-use)。
