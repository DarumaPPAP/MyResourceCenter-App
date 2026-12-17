# Resource・SQLite・同期

## 正本と保存責務

MyResourceCenter を Resource 情報の取得元とする前提。実際の Portal・JSON・API、公開範囲、Schema、安定 ID、更新/削除契約を調査し、既存の取得経路を優先する。製品 DB Schema は未確定。

資料本体の外部 Storage は Google Drive API v3（D13）。Drive のファイル ID で資料を参照し、SQLite で Metadata を保持、必要時に実ファイルを取得する案。全量 Download は前提にしない。Cache 容量・Offline 保存・更新判定は未決定。端末内に保存されるデータと Remote の正本を区別する。

## 認証・取得

Google OAuth 2.0 を候補とし、Desktop の Native App フロー・PKCE、Android の公式認証方式、個人利用の Verification 条件を確認する。drive.readonly は Drive 全体の読み取り、drive.file はアプリに許可されたファイルへのアクセスを対象とするため、用途に合う最小 Scope を選ぶ。PDF 等の取得と Google Workspace 文書の Export は区別する。Quota・費用、再認証、Token 保存方法、対象フォルダは未決定。

本人の OAuth Token・実資料・非公開 ID を公開 Git、Cloud の開発 Fixture、Log、Artifact に残さない。

## SQLite

rusqlite bundled を第一候補とする。公式 SQLite CLI は調査用、DB Browser は任意。Core 内部で SQL・接続を管理する。

Transaction、Parameter Binding、実際に必要な制約・Index を使用する。関連 Table があれば Foreign Key 設定を確認する。WAL・FTS5・trigram・日本語 Tokenizer・接続 Pool・Migration は必要性と計測に基づいて決める。ORM、別検索 Engine、Vector DB は初期から追加しない。

## 同期・検証

ID/Revision、全量/差分取得、削除、起動時/手動/定期更新、通信失敗時の既存データ維持、Offline・検索仕様を決定してから実装する。閲覧専用なら競合解消を前提にしない。

Cloud Linux の一時 DB で基本操作、Transaction/Rollback、Parameter Binding を確認し、Windows・Android Build で互換性を検証する。製品仕様確定後は重複・削除・同期失敗・日本語検索・実件数で検証。Drive は本人端末でテスト用資料を利用する。製品 DB の破壊的操作は行わない。

## 公式資料

- [Drive API](https://developers.google.com/workspace/drive/api/guides/about-sdk)
- [Download / Export](https://developers.google.com/workspace/drive/api/guides/manage-downloads)
- [OAuth scopes](https://developers.google.com/workspace/drive/api/guides/api-specific-auth)
- [Native OAuth](https://developers.google.com/identity/protocols/oauth2/native-app)
- [Quota](https://developers.google.com/workspace/drive/api/guides/quotas)
- [SQLite](https://sqlite.org/whentouse.html) / [CLI](https://sqlite.org/cli.html) / [FTS5](https://sqlite.org/fts5.html)
- [rusqlite](https://github.com/rusqlite/rusqlite)
