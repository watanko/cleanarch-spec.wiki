# SQLite マイグレーションと旧版互換

CleanArch Spec の SQLite マイグレーション検証は、スキーマ変更時に旧版データと旧版バイナリが新スキーマ上で共存できることを自動で確かめる仕組みである。マイグレーション専用の CLI サブコマンドは存在せず、`verification.toml` の `[migration]` セクションに検証仕様を記述して CleanArch Spec の検証実行の一部として走らせる。マニフェスト全体の書式は [Verification-Manifest](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest)、実行コマンドは [CLI-and-Configuration](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration) を参照する。

## `[migration]` の設定と移行 SQL の配置

[verification_plan.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/verification_plan.py) の `_migration` と `_scripts` が設定と SQL ファイルを検証する。設定例は [scaffold_verification.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/scaffold_verification.py) にある。

```toml
[migration]
previous = 1
current = 2
previous-sha256 = "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
legacy-write = "tests.verification.drivers.legacy_write"
current-write = "tests.verification.drivers.current_write"
read = "tests.verification.drivers.read_titles"
```

### 受理されるキーと条件

| キー | 役割 | 受理条件 |
| --- | --- | --- |
| `previous` | 旧版スキーマのバージョン番号 | `int` 型で `1 <= previous < current` を満たす |
| `current` | 現行スキーマのバージョン番号 | `int` 型で `previous < current <= MAX_SCRIPTS` を満たす |
| `previous-sha256` | 公開済み旧版 SQL 列のハッシュ固定値 | 小文字 16 進 64 桁（`[0-9a-f]{64}`）の `SHA-256` 文字列 |
| `legacy-write` | 旧版書き込みドライバの修飾名 | Python のドット区切り修飾名（例: `pkg.mod.func`） |
| `current-write` | 現行書き込みドライバの修飾名 | Python のドット区切り修飾名 |
| `read` | 現行読み取りドライバの修飾名 | Python のドット区切り修飾名 |

上記 6 キーはすべて必須であり、不足や余分なキーは拒否される。`previous` と `current` は厳密に `int` 型のみ受理され、`bool` などは拒否される。

### 移行 SQL ファイルの規則と `SHA-256` 計算

移行 SQL は `migrations/` ディレクトリ直下に配置する。

- **連番と上限**: `migrations/0001.sql` から `{current:04d}.sql` まで、4 桁ゼロ埋めで欠番なく連続している必要がある。余分な `*.sql` ファイルや欠番があると拒否される。上限は `verification_plan.py` で定義される `MAX_SCRIPTS` である。
- **ディレクトリと文字コード**: `migrations/` はシンボリックリンクではない通常ディレクトリである必要がある。各 SQL ファイルは UTF-8 テキストとして読み込まれ、ファイル読み込み時のサイズや形式チェックは `_read` に従う。
- **ハッシュアルゴリズム**: `migration_digest` は `1` 番から `previous` 番までの各 SQL テキストを UTF-8 エンコードして個別に `SHA-256` の生ダイジェスト（32 バイト）を求め、それらを順序通りに連結したバイト列に対して再度 `SHA-256` を計算した小文字 16 進文字列を返す。この値が `previous-sha256` と一致しない場合、公開済みマイグレーションの改変として拒否される。

## SQLite バージョン管理・禁止操作・整合性検査

マイグレーション適用は [verification_worker.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/verification_worker.py) の `_migrate` が担当する。

1. 現在の `PRAGMA user_version` を取得し、`0 <= version <= target <= len(scripts)` を確認する。
2. `PRAGMA foreign_keys = ON` を有効にする。
3. `version + 1` から `target` まで 1 ファイルずつ `BEGIN IMMEDIATE` で始まるトランザクション内で実行する。
4. 各ファイルの実行後、フレームワークが開始したトランザクションが継続中（`database.in_transaction` が真）であることを確認し、`PRAGMA user_version = <番号>` を設定してコミットする。
5. すべての適用が終わった後、データベース全体の整合性検査を実行する。

### SQL 内で禁止される操作

実行中は SQLite の authorizer が設定され、フレームワーク自身が発行する最初の `BEGIN` を除く次の操作が `SQLITE_DENY` で拒否される。

| 禁止カテゴリ | SQLite authorizer 定数 | 理由 |
| --- | --- | --- |
| トランザクション制御 | `SQLITE_TRANSACTION` | 独自の `BEGIN` / `COMMIT` / `ROLLBACK` による制御の逸脱を防ぐ |
| セーブポイント | `SQLITE_SAVEPOINT` | トランザクション境界の独自操作を防ぐ |
| データベース接続変更 | `SQLITE_ATTACH`, `SQLITE_DETACH` | 外部 DB ファイルへのアクセスを防ぐ |
| PRAGMA 実行 | `SQLITE_PRAGMA` | `user_version` や外部キー設定の書き換えを防ぐ |

### 適用後の整合性チェック

- `PRAGMA integrity_check` の結果が `[("ok",)]` であることを要求する。
- `PRAGMA foreign_key_check` の結果が空であることを要求する。

## 旧→新アップグレードと共存検証（全 4 結果）

`_compatibility` は一時ディレクトリに `upgrade.sqlite3` と `fresh.sqlite3` を作成し、以下の手順で互換性を検証する。

1. `upgrade.sqlite3` を `previous` までマイグレーションし、`legacy-write` で `"old-data"` を書き込む。
2. `upgrade.sqlite3` を `current` までアップグレードする。並行して `fresh.sqlite3` を最初から `current` まで初期化する。
3. 両 DB の `sqlite_master`（`type`, `name`, `tbl_name`, `sql` を `type, name` 順で比較）が完全一致することを確認する。
4. `read` で `upgrade.sqlite3` を読み取り、結果が `["old-data"]` であることを確認する。
5. 拡張済みスキーマの `upgrade.sqlite3` に対し、`legacy-write` で `"old-binary"`、`current-write` で `"new-binary"`、`legacy-write` で `"old-after-new"` を順に書き込む。`current-write` の実行は検証対象（`targets`）の観測対象となる。
6. `upgrade.sqlite3` に対して `current` へのマイグレーションを再度呼び出し、再適用が安全に終わることを確認する。
7. `read` の結果をソートした値が `["new-binary", "old-after-new", "old-binary", "old-data"]` と一致することを確認する。

すべて成功すると、次の 4 つの検証結果が返される。

| 結果識別子 | 確認している内容 |
| --- | --- |
| `previous_data` | `previous` 時点で書き込まれた `"old-data"` を `current` 適用後の `read` が読める |
| `fresh_schema` | `previous` からアップグレードした DB と新規作成した DB の `sqlite_master` が一致する |
| `mixed_writers` | 拡張済みスキーマ上で `legacy-write` と `current-write` が混在して書き込み、全件を `read` が読める |
| `repeat_upgrade` | `current` 到達済みの DB に再度 `_migrate(..., current)` を実行しても破綻しない |

## fixture 契約

`legacy-write`・`current-write`・`read` に指定する関数は、次のシグネチャと振る舞いを満たす必要がある。

| 設定キー | 呼び出し形式 | 期待される振る舞い |
| --- | --- | --- |
| `legacy-write` | `fn(db_path: str, value: str) -> Any` | 旧版バイナリ相当の SQL で `value` を書き込む |
| `current-write` | `fn(db_path: str, value: str) -> Any` | 現行バイナリ相当の SQL で `value` を書き込む（観測対象になる） |
| `read` | `fn(db_path: str) -> Iterable[str]` | 書き込まれた文字列のコレクションを返す（順序は `sorted(...)` で比較される） |

## 失敗メッセージの読み方

| メッセージ | 主な原因と対処 |
| --- | --- |
| `Provide a contiguous regular migrations/0001.sql sequence ending at current.` | `migrations/` がシンボリックリンク、欠番、余分な `.sql` ファイル、または `current` とファイル数の不一致がある |
| `Published migration hashes differ from previous-sha256.` | `migrations/0001.sql` から `previous` 番までの内容が変更された。公開済み SQL は変更せず新しい連番ファイルを追加する |
| `Migration <N> must leave the framework transaction active.` | SQL 内でトランザクションが終了している |
| `SQLite integrity check failed.` / `SQLite foreign key check failed.` | 適用後の DB で `integrity_check` または `foreign_key_check` に違反がある |
| `Upgraded and freshly initialized schema differ.` | アップグレード経路と新規作成経路で `sqlite_master` の定義文が異なる。列追加やインデックス定義の差分を見直す |
| `The current reader must understand previous data.` | `previous` 時点で書かれた `"old-data"` を `read` が復元できていない |
| `Legacy and current writers must coexist on the expanded schema.` | 新スキーマで追加した列に `NOT NULL`（既定値なし）を付けるなどして `legacy-write` の挿入が失敗している、または `read` が混在データを取りこぼしている |

その他の診断コードについては [Diagnostics](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) を参照する。

## 保証範囲と関連ページ

この検証が保証するのは、SQLite の `user_version` に基づく単調な前方アップグレード、公開済み SQL の不変性、`integrity_check` と `foreign_key_check` の通過、および `previous` と `current` の 1 世代間におけるデータ・書き込み共存である。本番環境への自動デプロイ、ダウングレード（ロールバック）、SQLite 以外の RDBMS、複数プロセスからの同時実行ロック競合までは対象としない。

- 仕様ガイドの入口: [Home](https://github.com/watanko/cleanarch-spec/wiki/Home)
- マニフェスト仕様: [Verification-Manifest](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest)
- 副作用とトランザクションの検証: [Transactions](https://github.com/watanko/cleanarch-spec/wiki/Transactions)
- CLI と設定: [CLI-and-Configuration](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration)
- 診断コード索引: [Diagnostics](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics)
