# verification.toml 全仕様

`verification.toml` は、CleanArch Spec v0.9.0 がポートの副作用、ユースケースの書き込み予算、トランザクション契約、Alloy 適合検査、SQLite マイグレーション互換性、および検証ルールの網羅性を一括で検査するためのマニフェストである。プロジェクトルートに通常の UTF-8 ファイル（シンボリックリンク不可、上限 256,000 バイト）として配置する。

定義と読み込みは [verification.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/verification.py) と [verification_plan.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/verification_plan.py)、静的検査は [verification.py (adapters)](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/verification.py)、実行時検証は [verification_runtime.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/verification_runtime.py) に実装されている。CLI の起動オプションや設定全体は [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration) を参照する。

---

## トップレベル構造と命名規則

`verification.toml` には次の 7 つのトップレベル要素を過不足なく宣言する。未知のキーや欠落キーは読み込み時にエラーとなる。

| キー / テーブル | 形式 | 件数・条件 | 役割 |
| :--- | :--- | :--- | :--- |
| `version` | 整数 | `1` のみ（`true` などの真偽値は不可） | マニフェスト仕様バージョン |
| `[ports]` | テーブル | 全ポートメソッドと完全一致 | ポートメソッドの副作用分類 |
| `[[operations]]` | テーブル配列 | 1〜200 件 | 公開ユースケースの書き込みモードと使用ポート |
| `[[transactions]]` | テーブル配列 | 1〜200 件 | `transactional` 操作のアトミック実行契約 |
| `[[conformance]]` | テーブル配列 | 1〜200 件 | Alloy モデルと実装の適合検査 |
| `[migration]` | テーブル | 1 つ | SQLite マイグレーション鎖と前後互換検証 |
| `[[rules]]` | テーブル配列 | 1〜200 件 | 対象ごとの検証根拠（`evidence`）の紐付け |

各キーの値で使われる識別子には共通の構文制約がある。

- **公開 ASCII 識別子**: ASCII 文字のみで構成され、Python の識別子として有効であり、予約語ではなく、`_` で始まらない名前。
- **完全修飾名**: `.` を 1 つ以上含み、`.` で分割したすべての要素が公開 ASCII 識別子である名前（例: `app.application.ports.TaskRepository.save`）。

---

## `[ports]` と `[[operations]]`：副作用と書き込み予算

`[ports]` では、ポート層（`Role.PORT`）に定義されたすべてのメソッドを完全修飾名で列挙し、副作用を `read`、`write`、`atomic` のいずれかに分類する。ポート層の定義と `[ports]` の集合は完全一致する必要があり、宣言漏れや存在しないポートの記載は `CA180` となる。

`[[operations]]` では、ユースケース層（`Role.USE_CASE`）の公開関数および公開メソッド（モジュール名以降の要素に `_` 始まりを含まないもの）を 1 件ずつ重複なく宣言する。

| キー | 型・形式 | 条件 |
| :--- | :--- | :--- |
| `target` | 完全修飾名 | 公開ユースケースと完全一致、配列内で一意 |
| `mode` | 文字列 | `read-only`、`single-write`、`transactional` のいずれか |
| `ports` | 完全修飾名の配列 | 重複不可、空配列 `[]` 可 |

### `mode` ごとの書き込み予算と境界検査

ユースケース本体に対して AST ベースの静的検査が実行され、次の条件を満たさない場合は `CA180` が報告される。

| `mode` | 許可される `write` 呼び出し数 | 許可される `atomic` 呼び出し数 | `read` 呼び出し数 |
| :--- | :--- | :--- | :--- |
| `read-only` | 0 | 0 | 任意 |
| `single-write` | 1 | 0 | 任意 |
| `transactional` | 0 | 1 | 任意 |

- **呼び出し一致**: 本体が呼び出すポートメソッドの集合は `ports` 配列と完全一致する。
- **直接呼び出し**: `self.<port_field>.<method>(...)` の形で直接呼び出す必要がある。ポート属性を別変数へ渡すなど呼び出し以外の参照は拒否される。
- **委譲の禁止**: 他のユースケースモジュールの参照や、`self` 上の兄弟公開メソッドへの委譲は禁止される。
- **非公開メソッドの制約**: `_` 始まりのユースケースメソッドは `[[operations]]` に宣言できず、ポート呼び出しも行えない。
- **反復・遅延の禁止**: `single-write` と `transactional` では、`write` または `atomic` なポート呼び出しを `for`、`async for`、`while`、`lambda`、各種内包表記、ジェネレータ式の中に置けない。

---

## `[[transactions]]`：トランザクション契約

`[[operations]]` で `mode = "transactional"` とした操作は、すべて `[[transactions]]` に 1 対 1 で登録する。詳細は [副作用とトランザクションの検証](https://github.com/watanko/cleanarch-spec/wiki/Transactions) を参照する。

| キー | 型・形式 | 条件 |
| :--- | :--- | :--- |
| `target` | 完全修飾名 | `mode = "transactional"` の操作集合と完全一致、一意 |
| `implementation` | 完全修飾名 | `Role.INFRASTRUCTURE` モジュールの具象メソッドであり、メソッド名が対象操作の `atomic` ポートメソッド名と一致 |
| `invoke` | 完全修飾名 | `tests/verification` 配下の同期・モジュールレベル関数 |
| `tables` | 公開 ASCII 識別子の配列 | 重複不可、2 つ以上のテーブル名が必要 |

---

## `[[conformance]]` と `[[conformance.cases]]`：Alloy 適合検査

Alloy モデルの反例・証人（witness）を使って実装の認可や状態更新を検証する設定である。モデル記述と実行の詳細は [Alloy と実装の適合検査](https://github.com/watanko/cleanarch-spec/wiki/Alloy-and-Conformance) を参照する。

### `[[conformance]]` のキー

| キー | 型・形式 | 条件 |
| :--- | :--- | :--- |
| `target` | 完全修飾名 | `[[operations]]` に登録済みの操作、配列内で一意 |
| `model` | 公開 ASCII 識別子 | `<model>.als` として検出済みの Alloy モデルに存在すること |
| `seed` | 完全修飾名 | `tests/verification` 配下の同期・モジュールレベル関数 |
| `invoke` | 完全修飾名 | `tests/verification` 配下の同期・モジュールレベル関数 |
| `table` | 公開 ASCII 識別子 | 検証対象のテーブル名 |
| `key` | 公開 ASCII 識別子 | レコード特定用のキー列名（`column` と異なること） |
| `binding` | 公開 ASCII 識別子 | 全ケースの `bindings` に含まれるキー名 |
| `column` | 公開 ASCII 識別子 | 更新を観測する列名（`key` と異なること） |
| `value` | 文字列 | 期待する更新値 |
| `cases` | テーブル配列 | `[[conformance.cases]]` を 1〜200 件 |

### `[[conformance.cases]]` のキー

| キー | 型・形式 | 条件 |
| :--- | :--- | :--- |
| `command` | 公開 ASCII 識別子 | 同一 `[[conformance]]` 内で一意 |
| `allow` | 真偽値 | `true` と `false` の両方のケースを最低 1 件ずつ含むこと |
| `bindings` | テーブル | 1 件以上。キーは公開 ASCII 識別子、値は `\$[A-Za-z][A-Za-z0-9_]*` 形式の Alloy skolem 名。親の `binding` キーを必ず含む |

---

## `[migration]`：SQLite マイグレーション互換性

旧スキーマから現行スキーマへの移行と、旧版・現行版それぞれの読み書き互換性を検証する。詳細は [SQLite マイグレーションと旧版互換](https://github.com/watanko/cleanarch-spec/wiki/Migrations) を参照する。

| キー | 型・形式 | 条件 |
| :--- | :--- | :--- |
| `previous` | 整数 | `1 <= previous < current <= 30` |
| `current` | 整数 | `1 <= previous < current <= 30` |
| `previous-sha256` | 文字列 | 64 桁の小文字 16 進数（`[0-9a-f]{64}`） |
| `legacy-write` | 完全修飾名 | `tests/verification` 配下の同期・モジュールレベル関数 |
| `current-write` | 完全修飾名 | `tests/verification` 配下の同期・モジュールレベル関数 |
| `read` | 完全修飾名 | `tests/verification` 配下の同期・モジュールレベル関数 |

読み込み時に `migrations/` ディレクトリ（シンボリックリンク不可）も検査される。`0001.sql` から `{current:04d}.sql` まで欠番なく通常の UTF-8 ファイル（各 256,000 バイト以下）が揃っていること、および `0001.sql`〜`{previous:04d}.sql` の各 SHA-256 バイナリダイジェストを連結してさらに SHA-256 を取った値が `previous-sha256` と一致することが必須である。

---

## `[[rules]]`：検証ルールと全 `evidence` 値

`[[rules]]` は、個別のコード対象に対してどの検証手段を根拠とするかを宣言する。すべての公開ユースケース操作と、すべての Z3 証明対象は、少なくとも 1 つのルールに紐付ける必要がある。未紐付けの対象が残ると `CA180` となる。

| キー | 型・形式 | 条件 |
| :--- | :--- | :--- |
| `name` | 公開 ASCII 識別子 | 配列内で一意 |
| `target` | 完全修飾名 | ソースコード上に存在する定義 |
| `evidence` | 文字列 | `test`、`proof`、`model`、`transaction`、`conformance`、`migration` のいずれか |
| `reference` | 識別子または完全修飾名 | `evidence` ごとの規則に従って解決できること |

### `evidence` ごとの `reference` 仕様

| `evidence` | `reference` の形式 | 静的検査の成立条件 | 関連ページ |
| :--- | :--- | :--- | :--- |
| `test` | 完全修飾名 | `target` の属するレイヤの `tests.<layer>.*` 配下にある `test_*.py` 内の `test_` 始まり関数またはメソッド | [レイヤ別のテストと再利用する契約](https://github.com/watanko/cleanarch-spec/wiki/Layered-Tests) |
| `proof` | 公開 ASCII 識別子 | Z3 証明対象のうち `target` と名前が一致し、証明ファミリ（`contract`、`equivalent`、`law`、`decision_table`、`fold_contract` 等）が `reference` と一致 | [Z3 の関数・決定表・畳み込み検証](https://github.com/watanko/cleanarch-spec/wiki/Symbolic-Proofs) |
| `model` | 完全修飾名 | 有限状態機械のクラス名と一致し、`target` が `<reference>.<predicate>` かつ述語種別が `invariant` / `terminal` / `progress` / `leads_to` / `cover` のいずれか | [有限状態機械と TLC](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) |
| `transaction` | `atomic` 固定 | `target` が `[[transactions]]` に登録されていること | [副作用とトランザクションの検証](https://github.com/watanko/cleanarch-spec/wiki/Transactions) |
| `conformance` | `alloy` 固定 | `target` が `[[conformance]]` に登録されていること | [Alloy と実装の適合検査](https://github.com/watanko/cleanarch-spec/wiki/Alloy-and-Conformance) |
| `migration` | `sqlite` 固定 | `target` が `[[operations]]` に登録されていること | [SQLite マイグレーションと旧版互換](https://github.com/watanko/cleanarch-spec/wiki/Migrations) |

---

## フィクスチャ検査の共通ルール

`[[transactions]].invoke`、`[[conformance]].seed`、`[[conformance]].invoke`、`[migration].legacy-write`、`[migration].current-write`、`[migration].read` に指定する関数は、すべて同一のフィクスチャ検査を受ける。

- `tests/verification` 配下（テストロール `verification`）のモジュールに定義されていること。
- クラスメソッドではなくモジュールレベル関数であること。
- `async def` ではなく同期関数（`def`）であること。

---

## 記述例

スキャフォールド（[scaffold_verification.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/scaffold_verification.py#L45-L185)）が生成する最小構成の抜粋を示す。

```toml
version = 1

[ports]
"app.application.ports.TaskRepository.save" = "write"
"app.application.ports.AtomicTaskRepository.commit_task" = "atomic"

[[operations]]
target = "app.application.add_task.AddTask.execute"
mode = "single-write"
ports = ["app.application.ports.TaskRepository.save"]

[[operations]]
target = "app.application.create_task.CreateTask.execute"
mode = "transactional"
ports = ["app.application.ports.AtomicTaskRepository.commit_task"]

[[transactions]]
target = "app.application.create_task.CreateTask.execute"
implementation = "app.infrastructure.sqlite_updates.SQLiteAtomicTasks.commit_task"
invoke = "tests.verification.drivers.create"
tables = ["tasks", "task_outbox"]

[[conformance]]
target = "app.application.rename_document.RenameDocument.execute"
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

[migration]
previous = 1
current = 2
previous-sha256 = "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
legacy-write = "tests.verification.drivers.legacy_write"
current-write = "tests.verification.drivers.current_write"
read = "tests.verification.drivers.read_titles"

[[rules]]
name = "task_returns_saved_title"
target = "app.application.add_task.AddTask.execute"
evidence = "test"
reference = "tests.application.test_add_task.AddTaskTest.test_saves_the_normalized_task"

[[rules]]
name = "task_and_outbox_commit_once"
target = "app.application.create_task.CreateTask.execute"
evidence = "transaction"
reference = "atomic"
```

---

## 出力、`verification-report.json` と診断コード（`CA180` / `CA181`）

### 実行時出力と `verification-report.json`

実行時検証では、`transaction`（変異テスト有効時は `transaction-mutation` を含む）、`conformance`、`migration`、`test` の各フェーズが順に実行され、標準出力へ `<phase> <tag>: <status>` が表示される。

レポート出力先（例: `verification-report.json`）を指定すると、既存ファイルの上書きを防ぐ排他作成モード（`x`）で JSON が書き出される。JSON には次のトップレベルキーが含まれる。

| キー | 内容 |
| :--- | :--- |
| `scripts_sha256` | `migrations/` 配下の全 SQL スクリプト鎖のダイジェスト |
| `source_sha256` | 検証スナップショットに含まれる各ソースファイルの SHA-256 マップ |
| `fixtures_sha256` | `tests/verification` 配下の各フィクスチャファイルの SHA-256 マップ |
| `alloy_witness_sha256` | 実行に使用した Alloy witness JSON の SHA-256 |
| `phases` | 各フェーズ（`transaction`、`transaction-mutation`、`conformance`、`migration`、`test`）の実行結果一覧 |
| `rules` | `[[rules]]` の各エントリに `status`（`passed` / `failed`）を付与した一覧 |

`proof` と `model` は実行時フェーズを持たず、静的・形式検証を通過していれば `rules` 上で `passed` となる。いずれかの `phases` または `rules` に `passed` 以外の項目が 1 つでもあれば、終了コードは `1` となる。

### `CA180` と `CA181` の読み方

診断コードの一覧は [診断コードの完全な索引](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) にある。`verification.toml` に関連する 2 つのコードは発生段階が異なる。

- **`CA180`（静的計画・契約違反）**: `verification.toml` とソースコード・テスト・モデル・証明の整合性チェックで失敗したときに報告される。たとえば `app.application.add_task.AddTask.execute violates its single-write write budget.` が出た場合、`single-write` と宣言した操作内で `write` ポートを 0 回または 2 回以上呼んでいるか、`atomic` ポートを呼んでいる。対象メソッドのポート呼び出し回数か `[[operations]].mode` を見直す。
- **`CA181`（実行時検証失敗）**: 各検証フェーズが `passed` 以外で終了したときに標準出力へ `CA181 <message または outcome>` として出力される。たとえば `transaction-mutation` フェーズで `CA181` が出た場合、トランザクション実装へ注入した変異（mutant）を `invoke` フィクスチャが検出できなかったことを意味する。フィクスチャの検証条件とロールバック観測を強化する。変異テストの解釈は [変異テストと結果の解釈](https://github.com/watanko/cleanarch-spec/wiki/Mutation-Testing) を参照する。

---

## 関連ページ

- [仕様ガイドの入口](https://github.com/watanko/cleanarch-spec/wiki/Home)
- [副作用とトランザクションの検証](https://github.com/watanko/cleanarch-spec/wiki/Transactions)
- [Alloy と実装の適合検査](https://github.com/watanko/cleanarch-spec/wiki/Alloy-and-Conformance)
- [SQLite マイグレーションと旧版互換](https://github.com/watanko/cleanarch-spec/wiki/Migrations)
- [診断コードの完全な索引](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics)
