# 副作用とトランザクションの検証

CleanArch Gate のトランザクション検証は、複数のテーブル更新を伴うユースケースが実 SQLite 上で原子性と冪等性を満たすことを検査する。`verification.toml` に宣言した副作用境界と実装を結び付け、故障注入・並行実行・変異テストによって不整合を検出する。

マニフェスト全体の記法は [Verification-Manifest](https://github.com/watanko/cleanarch-gate/wiki/Verification-Manifest)、マイグレーションの適用規則は [Migrations](https://github.com/watanko/cleanarch-gate/wiki/Migrations) を参照する。

## 副作用境界の宣言と対象

トランザクション検証を使うには、`verification.toml` でポートの種別、ユースケースの副作用モード、および検証対象の SQLite 実装を対応付ける。ひな形の構成は [scaffold_verification.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/scaffold_verification.py#L49-L82) に定義されている。

```toml
[ports]
"app.application.ports.AtomicTaskRepository.commit_task" = "atomic"

[[operations]]
target = "app.application.create_task.CreateTask.execute"
mode = "transactional"
ports = ["app.application.ports.AtomicTaskRepository.commit_task"]

[[transactions]]
target = "app.application.create_task.CreateTask.execute"
implementation = "app.infrastructure.sqlite_updates.SQLiteAtomicTasks.commit_task"
invoke = "tests.verification.drivers.create"
tables = ["tasks", "task_outbox"]
```

| 設定項目 | 役割 |
| --- | --- |
| `[ports]` の `"atomic"` | 複数テーブルを単一トランザクションで更新するポート境界を示す |
| `[[operations]]` の `mode = "transactional"` | ユースケースが `atomic` ポート経由で副作用を行うことを宣言する |
| `[[transactions]].target` | 検証対象となるアプリケーション層のエントリポイント |
| `[[transactions]].implementation` | 実 SQLite への書き込みを担うインフラ層のメソッド |
| `[[transactions]].invoke` | 検証ドライバ（fixture）の完全修飾名 |
| `[[transactions]].tables` | 原子性と行数を監視するテーブル一覧 |

## fixture のシグネチャと実装追跡

検証ワーカーは [verification_worker.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/verification_worker.py#L1-L100) の `_atomic` 関数から `invoke` で指定された fixture を呼び出す。fixture は次の 4 引数を受け取り、処理結果の文字列（例: 作成されたタイトル）を返す必要がある。

```python
def create(
    path: str,
    key: str,
    title: str,
    hook: Callable[[str], None],
) -> str:
    ...
```

| 引数 | 内容 |
| --- | --- |
| `path` | 最新マイグレーションを適用済みの一時 SQLite ファイルパス |
| `key` | 冪等性判定に使うリクエストキー |
| `title` | 永続化するペイロード |
| `hook` | 実装内のチェックポイント名を受け取るコールバック |

呼び出しは `_observe(..., targets)` で包まれ、`spec["target"]` と `spec["implementation"]` の両方が実際に実行経路を通過したかが追跡される。ドライバが対象ユースケースや SQLite 実装を迂回して直接 DB を操作すると検証は失敗する。

## 実 SQLite で実行される 6 シナリオ

`_atomic` は最新のマイグレーションを適用した空の SQLite データベースを用意し、合計 6 つのシナリオを順に検証する。

### 3 つの故障点とリトライ

`between_writes`、`before_commit`、`after_commit` の各チェックポイントごとに独立した SQLite ファイル（`<checkpoint>.sqlite3`）を作成し、まず各テーブルが空であることを確認する。次に、指定チェックポイントで `InjectedFailure` を送出する `hook` を渡して実行し、直後の永続化状態と同一キー・同一ペイロードでのリトライ結果を検証する。

| シナリオ | 故障注入の位置 | 故障直後の期待行数（各テーブル） | リトライ後の期待結果 |
| --- | --- | --- | --- |
| `between_writes` | 1 つ目の書き込み後、2 つ目の書き込み前 | 0 行（ロールバック済み） | `"original title"` を返し、各テーブル 1 行になる |
| `before_commit` | 全書き込み後、`commit()` 直前 | 0 行（ロールバック済み） | `"original title"` を返し、各テーブル 1 行になる |
| `after_commit` | `commit()` 完了後 | 1 行（コミット済み） | `"original title"` を返し、各テーブル 1 行のまま変化しない |

故障が呼び出し元へ到達しない場合、想定外のチェックポイントに到達した場合、あるいは `after_commit` 後のリトライで既存行が書き換わった場合は契約違反となる。

### 競合・別ペイロード・別キー

続いて別の SQLite ファイル（`competing.sqlite3`）を作成し、並行実行と冪等性キーの境界条件を検証する。

| シナリオ | 実行内容 | 合格条件 |
| --- | --- | --- |
| `duplicate_race` | `ThreadPoolExecutor(max_workers=2)` と `Barrier(2, timeout=5)` で同一キー・同一ペイロードを同時実行 | 2 スレッドとも `"parallel title"` を返し、各テーブルの行数が 1 行である |
| `conflicting_payload` | 既存キー（`"competing-key"`）に対し別ペイロード（`"different payload"`）で実行 | `ValueError` を送出し、既存のコミット済み行が一切変化しない |
| `distinct_request` | 別キー（`"distinct-key"`）と別タイトル（`"separate title"`）で実行 | `"separate title"` を返し、各テーブルの行数が 2 行になる |

`conflicting_payload` では `ValueError` 以外の例外や正常終了は不合格となる。ただし内部の `ContractFailure` はそのまま再送出される。

## SQLite 実装と outbox の範囲

[scaffold_verification.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/scaffold_verification.py#L240-L273) の `SQLiteAtomicTasks.commit_task` は、`isolation_level=None` で接続し、`PRAGMA foreign_keys = ON` と `BEGIN IMMEDIATE` のもとで次の手順を実行する。

1. `tasks` テーブルから `(tenant_id, request_id)` で既存レコードを検索する
2. 既存レコードがあればタイトルを比較し、不一致なら `ValueError` を送出、一致ならコミットして既存タイトルを返す
3. 既存レコードがなければ `tasks` に挿入し、`self.checkpoint("between_writes")` を呼ぶ
4. 同一トランザクション内で `task_outbox` にイベント `"TaskCreated"` を挿入し、`self.checkpoint("before_commit")` を呼ぶ
5. `database.commit()` を実行し、`self.checkpoint("after_commit")` を呼ぶ

この検証が保証する outbox の範囲は、業務テーブル（`tasks`）への書き込みと outbox テーブル（`task_outbox`）への `TaskCreated` レコード記録が同一 SQLite トランザクション内で原子的にコミットまたはロールバックされることまでである。outbox をポーリングして外部ブローカーへ配送するワーカーや、配送後の重複排除・再送制御はこの検証の対象外となる。

## 専用変異テスト（`--mutate`）

`--mutate` を指定して検証を実行すると、通常の `transaction` フェーズが `passed` になった対象に対してのみ、2 種類の専用変異が自動生成・実行される。変異の生成ロジックは [transaction_mutation.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/transaction_mutation.py#L1-L97)、実行と判定は [verification_runtime.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/verification_runtime.py#L20-L79) にある。

| 変異オペレータ | ソースへの書き換え内容 | 検証する性質 |
| --- | --- | --- |
| `split-transaction` | `between_writes` チェックポイント呼び出しの直前に `<connection>.commit()` を挿入する | 2 つの書き込みが単一トランザクションに収まっていない場合に `between_writes` シナリオ等で失敗すること |
| `disable-idempotency-lookup` | パラメータ化された `SELECT ... WHERE ... ?` の末尾に ` AND 0` を付加する | 冪等性チェックが無効化された場合にリトライや競合シナリオで失敗すること |

変異が検出された（`passed`）と判定されるのは、変異体の実行結果が `failed` になるか、または `error` かつメッセージが `IntegrityError:` で始まる場合である。

### 変異生成のために実装が満たすべき構文要件

`transaction_mutations` は対象メソッドの AST を解析して変異箇所を 1 箇所ずつ特定するため、次の条件を満たさない場合は `ValueError` で `transaction-mutation` フェーズが `error` になる。

- 引数なしの `<connection>.commit()` 呼び出しが存在すること
- `"between_writes"` を引数に持つチェックポイント呼び出しが独立した行に記述されていること
- `execute(...)` の第 1 引数に文字列リテラルの `SELECT ` クエリがあり、` WHERE ` とプレースホルダ `?` を含むこと
- `split-transaction` と `disable-idempotency-lookup` のそれぞれが、曖昧さなく 1 つの変異箇所に解決されること

変異テスト全体の位置付けは [Mutation-Testing](https://github.com/watanko/cleanarch-gate/wiki/Mutation-Testing) を参照する。

## 出力と失敗の読み方

[verification_runtime.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/verification_runtime.py#L118-L127) は各フェーズの結果を標準出力へ出力する。失敗やエラーが発生した場合は診断コード `CA181` と詳細メッセージが続く。

```text
transaction app.application.create_task.CreateTask.execute: passed
transaction-mutation split-transaction: passed
transaction-mutation disable-idempotency-lookup: passed
```

失敗時は次のように表示される。

```text
transaction app.application.create_task.CreateTask.execute: failed
CA181 between_writes: expected 0 row(s) in each table, saw [1, 0].
```

代表的な失敗メッセージと原因の対応は次のとおりである。

| メッセージの例 | 主な原因 |
| --- | --- |
| `Fault at <checkpoint> was not surfaced to the caller.` | 実装がチェックポイントを呼んでいない、または例外を握り潰している |
| `between_writes: expected 0 row(s) in each table, saw [1, 0].` | 自動コミットが有効になっている、または書き込み間でコミットしている |
| `Two connections racing with the same request must return one committed outcome.` | 並行接続時のロック（`BEGIN IMMEDIATE` 等）や一意制約・冪等性復帰が不足している |
| `Reusing a request key with a different payload must return a conflict.` | 既存キーに対するペイロード不一致時に `ValueError` を送出していない |
| `Use an explicit between_writes checkpoint, connection commit and parameterized idempotency SELECT in the atomic implementation.` | `--mutate` 実行時に AST から 2 種類の変異箇所を特定できなかった |

レポート出力オプションを指定した場合、JSON レポートの `phases` に各フェーズの `status`、`outcome`、`mutant_sha256` などが記録される。診断コードの一覧は [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics)、コマンドオプションの詳細は [CLI-and-Configuration](https://github.com/watanko/cleanarch-gate/wiki/CLI-and-Configuration) を参照する。
