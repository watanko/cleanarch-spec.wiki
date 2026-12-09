# Alloy と実装の適合検査

CleanArch Spec は、リレーショナルなアクセス制御や所有関係の仕様を Alloy で有限スコープ検証し、そのモデルが生成した具体例を SQLite 上の実装へ流し込んで適合検査（conformance）を行う。モデルの不整合と、モデルと実装の乖離をひとつの検証フローで検出できる。

このページでは、Alloy 仕様の配置規約と実行条件、診断コード `CA162` の解釈、そして `verification.toml` で定義する実 DB 適合検査の仕組みを扱う。`verification.toml` 全体の構造は [Verification-Manifest](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest)、トランザクションやマイグレーションの検証は [Transactions](https://github.com/watanko/cleanarch-spec/wiki/Transactions) と [Migrations](https://github.com/watanko/cleanarch-spec/wiki/Migrations) を参照する。

## Alloy 仕様の配置と実行環境

Alloy 仕様はプロジェクト直下の `formal/` ディレクトリに配置する。読み込み処理は [alloy.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/alloy.py#L22-L44) で定義されている。

| 項目 | 規約 |
| --- | --- |
| ディレクトリ | プロジェクト直下の通常ディレクトリ `formal/`（シンボリックリンク不可、存在しない場合はスキップ） |
| ファイル名 | `formal/<identifier>.als`（通常ファイルのみ、拡張子を除いた名前が ASCII かつ Python 識別子） |
| 文字コード・上限 | UTF-8、1 ファイルあたり 100,000 文字以下 |
| 実行ランタイム | Java 11 以上（`CLEANARCH_JAVA`、`JAVA_HOME/bin/java`、`java` の順で解決） |
| 同梱 Alloy とソルバ | Alloy `6.2.0`（同梱 `alloy.jar` の SHA-256 を検証）、ソルバは `SAT4J`（`-s sat4j`） |
| 実行制限 | ヒープ `-Xmx512m`、1 ファイルあたりタイムアウト 60 秒 |

実行時は `alloy.jar` の `exec -q -c * -s sat4j` で全コマンドを評価し、結果ディレクトリ内の `receipt.json` を読み取る。適合検査が不要なときは `-t json`、適合検査でインスタンスを取り出すときは `-t xml` を指定する。証跡出力先（`emit`）が有効な場合は、`<stem>/` 配下に `receipt.json` を含む実行結果一式、元の `.als` ファイル、`source.sha256` が保存される。

## `run` と `check` の対・スコープ・診断 `CA162`

CleanArch Spec は「前提条件が矛盾して空虚に成立する `check`」を防ぐため、すべての `.als` ファイルに `run` と `check` の両方を要求する。検証ロジックは [alloy.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/alloy.py#L183-L234) にある。

### 受理される条件と拒否される条件

- 1 ファイルにつき、少なくとも 1 つの `run` コマンドと 1 つの `check` コマンドが必要である。片方だけでは設定エラーとなる。
- すべてのコマンドに 1 以上 12 以下の明示的な全体スコープ（`overall`）を指定する。範囲外または未指定は設定エラーとなる。
- 各 `check` コマンドには、**まったく同じスコープ**（`overall`、`bitwidth`、`maxseq`、`minprefix`、`maxprefix`、個別 `scopes` の組が一致）で充足可能な `run` コマンドが最低 1 つ必要である。

### 失敗時の出力と `CA162` の解釈

モデル側の失敗はすべて診断コード `CA162` として出力される。

| 出力メッセージ | 原因と対処 |
| --- | --- |
| `formal/<file>: CA162 witness <name> has no instance in the declared scope.` | `run` コマンド `<name>` が指定スコープ内で充足不能である。制約が過剰か、スコープが小さすぎる。 |
| `formal/<file>: CA162 check <name> needs a satisfiable run in the same scope.` | `check` コマンド `<name>` と同一スコープで充足する `run` が存在しない。同じ `for ...` 条件の `run` を追加するか、既存の `run` が充足するように修正する。 |
| `formal/<file>: CA162 counterexample for <name>: {...}` | `check` コマンド `<name>` に反例が見つかった。末尾の JSON に反例インスタンスが出力されるため、述語やアサーションの条件を見直す。 |

診断コードの一覧は [Diagnostics](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) にある。

## 実 DB 適合検査（`[[conformance]]`）の設定

`verification.toml` に `[[conformance]]` を書くと、Alloy の `run` コマンドが生成した具体例を実際の SQLite データベースへ投入し、対象ユースケースの許可・拒否と行更新を検査できる。スキーマ検証は [verification_plan.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/verification_plan.py#L185-L235) で行われる。

### `[[conformance]]` の全キー

すべてのキーが必須であり、余分なキーは拒否される。

| キー | 型・制約 | 役割 |
| --- | --- | --- |
| `target` | 完全修飾名 | 実行を観測する対象メソッド（例: `pkg.application.rename_document.RenameDocument.execute`） |
| `model` | 識別子 | 参照するモデル名（`formal/<model>.als` に対応） |
| `seed` | 完全修飾名 | Alloy インスタンスから SQLite へ初期データを投入する関数 |
| `invoke` | 完全修飾名 | 対象操作を呼び出して成否の `bool` を返すドライバ関数 |
| `table` | 識別子 | 変更を観測する SQLite テーブル名 |
| `key` | 識別子 | 対象行を一意に特定する主キー列名（`column` と異なる名前） |
| `binding` | 識別子 | 対象行のキー値に対応する `bindings` 内の引数名（全ケースに存在必須） |
| `column` | 識別子 | 許可時に更新される列名（`key` と異なる名前） |
| `value` | 文字列 | 許可時に `column` へ書き込まれる期待値 |
| `cases` | テーブル配列 | 検証する `[[conformance.cases]]` の一覧 |

### `[[conformance.cases]]` の全キーと `skolem` 制約

| キー | 型・制約 | 役割 |
| --- | --- | --- |
| `command` | 識別子 | `formal/<model>.als` 内の `run` コマンド名（ケース間で重複不可） |
| `allow` | 真偽値 | 操作が許可されるべきなら `true`、拒否されるべきなら `false` |
| `bindings` | テーブル | ドライバへ渡す引数名と Alloy の `skolem` 変数名（`$Name` 形式）の対応 |

適合検査全体として、`cases` には `allow = true` と `allow = false` の両方が少なくとも 1 つずつ必要である。また、各 `bindings` には 1 つ以上のエントリが必要で、値は正規表現 `\$[A-Za-z][A-Za-z0-9_]*` に一致する `skolem` 名でなければならない。

## XML から `seed`・`invoke`・テーブル検証までの流れ

適合検査の実行は [verification_worker.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/verification_worker.py#L251-L327) が担う。各ケースは独立した SQLite ファイル `instance-<index>.sqlite3` で実行される。

1. **XML インスタンスの抽出**: `alloy.py` の `_xml_instance` が `<command>-solution-0.xml` を読み込み、次の辞書形式へ変換する。
   - `signatures`: `{シグネチャ名: [アトム名, ...]}`（組み込みシグネチャを除外し、`this/` 接頭辞を除去）
   - `fields`: `{"シグネチャ名.フィールド名": [[アトム名, ...], ...]}`
   - `skolems`: `{"$変数名": {"arity": 次数, "data": [[アトム名, ...], ...]}}`
2. **`bindings` の解決**: `case["bindings"]` の各 `skolem` が `arity == 1` かつ 1 要素タプル 1 件（単一の文字列アトム）であることを検証し、`{引数名: アトム名}` の辞書を作る。単一アトムでない場合は失敗する。
3. **マイグレーションと `seed`**: 一時 SQLite DB を最新バージョンまでマイグレーションした後、`seed(db_path, instance)` を呼び出してモデル上のアトムと関係をテーブルへ投入する。
4. **`invoke` の実行と観測**: `table` の事前スナップショットを取得した上で `invoke(db_path, bindings)` を呼び出す。このとき `target` が実際に呼び出されたことも検証される。戻り値は厳密な `bool`（`actual is case["allow"]`）で照合される。
5. **対象行と `column` の検証**:
   - **`allow = true` の場合**: `PRAGMA table_info` で列位置を取得し、事前スナップショットから `row[key] == bindings[binding]` に一致する行が**ちょうど 1 行**存在することを確認する。さらに、更新前の値がすでに `value` と同一でないこと、そして実行後のテーブルがその 1 行の `column` だけを `value` に書き換えた結果と完全一致することを検証する。
   - **`allow = false` の場合**: 実行前後のテーブル内容が完全一致すること（対象テーブルに一切の変更がないこと）を検証する。

## 3 例の構成パターン（`allowed` / `crossTenant` / `missingDelegation`）

スキャフォールド（[scaffold_verification.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/scaffold_verification.py#L25-L106)）では、マルチテナントの文書リネーム権限を 1 つの許可例と 2 つの拒否例で検証する構成を示している。

```alloy
sig Tenant {}
sig Member { owner: one Tenant }
sig Document { workspace: one Tenant, delegates: set Member }

pred mayRename[m: Member, d: Document] {
  m.owner = d.workspace and m in d.delegates
}

assert TenantIsolation {
  all m: Member, d: Document | mayRename[m, d] implies m.owner = d.workspace
}

allowed: run { some actor: Member, document: Document | mayRename[actor, document] }
  for 4 but exactly 2 Tenant
crossTenant: run { some actor: Member, document: Document |
  actor.owner != document.workspace and actor in document.delegates }
  for 4 but exactly 2 Tenant
missingDelegation: run { some actor: Member, document: Document |
  actor.owner = document.workspace and actor not in document.delegates }
  for 4 but exactly 2 Tenant
check TenantIsolation for 4 but exactly 2 Tenant
```

対応する `verification.toml` の抜粋は次の通りである。

```toml
[[conformance]]
target = "__PACKAGE__.application.rename_document.RenameDocument.execute"
model = "tenant_access"
seed = "tests.verification.drivers.seed"
invoke = "tests.verification.drivers.rename"
table = "documents"
key = "id"
binding = "document"
column = "title"
value = "renamed"

[[conformance.cases]]
command = "allowed"
allow = true
bindings = { actor = "$allowed_actor", document = "$allowed_document" }

[[conformance.cases]]
command = "crossTenant"
allow = false
bindings = { actor = "$crossTenant_actor", document = "$crossTenant_document" }

[[conformance.cases]]
command = "missingDelegation"
allow = false
bindings = { actor = "$missingDelegation_actor", document = "$missingDelegation_document" }
```

この 3 例は、権限条件の各項を個別に押さえている。

- `allowed`: 同一テナントかつ委任ありの正常系。`documents` テーブルの該当 `id` 行の `title` 列だけが `"renamed"` に更新されることを検証する。
- `crossTenant`: 委任はあるがテナントが異なる拒否系。`documents` テーブルが無変更であることを検証する。
- `missingDelegation`: 同一テナントだが委任がない拒否系。同じく `documents` テーブルが無変更であることを検証する。

## 検証範囲と限界

Alloy 検証は指定した全体スコープ（1〜12）内の有界モデル検査であり、スコープを超える規模の反例は探索しない。また、適合検査が検証するのは各 `run` コマンドの最初の解（`<command>-solution-0.xml`）に対する `table` の単一列更新または無変更であり、複数テーブルの原子性や旧スキーマ互換はそれぞれ [Transactions](https://github.com/watanko/cleanarch-spec/wiki/Transactions) と [Migrations](https://github.com/watanko/cleanarch-spec/wiki/Migrations) が担当する。

## 関連ページ

- [Home](https://github.com/watanko/cleanarch-spec/wiki/Home) — 仕様ガイドの入口
- [Verification-Manifest](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest) — `verification.toml` 全仕様
- [Transactions](https://github.com/watanko/cleanarch-spec/wiki/Transactions) — 副作用とトランザクションの検証
- [Migrations](https://github.com/watanko/cleanarch-spec/wiki/Migrations) — SQLite マイグレーションと旧版互換
- [Diagnostics](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) — 診断コードの完全な索引
