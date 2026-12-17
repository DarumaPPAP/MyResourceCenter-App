# System Architecture

## 確定した責務境界（D03）

```text
Rune UI / Platform Host
          |
          v
      Rust Core
      |       |
   SQLite    外部 API
             MyResourceCenter / Google Drive
```

UI は入力、画面状態、Layout、描画を担当する。Core は要求に必要な Resource 取得・検索・同期・永続化を担当する。Core は Rune/Tauri/Slint、Window/Widget、UI Runtime、描画処理に依存しない。公開 API には通常の Rust 型・結果・エラーを使い、SQLite 固有型を UI に露出させない。重い Network/DB 処理を UI Thread で Blocking しない。非同期 Runtime は未決定。

## Repository 構成候補（D11）

```text
core/              # UI 非依存 Library
apps/rune/         # Application
docs/
.agents/skills/
.codex/config.toml
.github/workflows/
```

Core と Rune App を独立 Cargo Workspace に分け、Path Dependency で接続する案。現時点ではディレクトリ・Manifest 未作成。Rune のパッチは採用 Revision の Workspace Root 設定に従う。Cargo の patch は依存グラフに影響するため、Core 単独と統合時の両方の解決結果を検証する。

## 制約

機能別 Crate の乱立、汎用 UI Wrapper、不要な Trait・Repository Pattern を導入しない。将来の UI 移行では UI の書き直しを許容し、Core を再利用する。専用 Backend は初期には不要とする案。Go・Cloudflare は不採用。

## 検証

Core 単体と統合の cargo check/test/tree、公開型・依存の確認。最小の別 Caller から Core を利用する検証候補（別の製品 UI は並行実装しない）。

参考：[Cargo Workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)、[Dependency overrides](https://doc.rust-lang.org/cargo/reference/overriding-dependencies.html)、[Rune](https://github.com/anomalyco/rune)。
