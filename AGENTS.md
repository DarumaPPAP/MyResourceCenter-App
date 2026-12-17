# MyResourceCenter-App — Development Instructions

## 適用範囲

この Repository 全体に適用する。依頼された作業の対象範囲を守り、実装・調査・Review を区別する。

## 正本

- [開発ドキュメント Index](docs/README.md)
- [製品要求と Decision](docs/spec/decisions.md)
- [Architecture](docs/architecture/system.md)
- [開発計画](docs/development/roadmap.md)

着手前に対象に関係する文書と既存 Source を確認する。確定 Decision と候補・未検証を区別し、未承認の案を製品仕様として固定しない。重要な Decision の変更、範囲拡大、破壊的操作、PR Merge は承認を得る。

## 実装方針

- Rust Core は UI Framework に依存させない。UI から Core への一方向依存を維持する。
- Go・Cloudflare は採用しない。現在の要求を満たす最も単純な構成を採る。
- 既存 API・標準機能を優先し、不要な抽象化、依存、Fallback、例外的処理を追加しない。既存改修では無関係な Rename・Formatting・Refactoring を行わない。
- 既存規約と現行の固定 Source を確認する。Rust の API を推測で作らない。選択済み外部 Skill は検査と License 確認の後に導入する。

## 開発環境・検証

Codex Cloud を主開発環境、GitHub Actions を Platform 別 Build/CI、Local を実機検証に利用する。環境起動が未解決の場合は原因を記録し、未実施の検証を成功扱いしない。製品実装開始はユーザーの指示に従う。

変更に必要な Compiler・rustfmt・Clippy・Test・CI を実行し、UI は実際の描画を確認する。検証のためだけの機能を製品コードに追加しない。実施コマンド、固定 Version、結果、未検証事項を報告する。

## 公開 Repository の安全性

個人資料、Drive の非公開識別子、OAuth Token・秘密情報、Android 署名鍵を Source、Fixture、Log、PR、Artifact に含めない。実データに触れる認証検証は本人の端末で行う。第三者 Source の転載・配布権限を確認する。
