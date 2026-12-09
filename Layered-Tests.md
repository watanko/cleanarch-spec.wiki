# レイヤ別のテストと再利用する契約

CleanArch Spec の `test-profile = "layered"` は、テストコードをアーキテクチャのレイヤごとに分離し、import 境界・実行条件・ポート契約・状態機械の自動再生を一括で検証する仕組みである。テストの配置検査は `cleanarch check` で行われ、実行は `cleanarch test` または `cleanarch verify --require-tests` で行う。

```sh
uv run --locked cleanarch test
uv run --locked cleanarch verify --require-models --require-proofs --require-tests --require-verification --mutate --test-report quality-tests.json --verification-report verification-report.json
```

設定項目の全体像は [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration)、本体の依存ルールは [役割、依存グラフと import](https://github.com/watanko/cleanarch-spec/wiki/Architecture) を参照する。

## 有効化とテスト配置

既存プロジェクトでレイヤ別テストを有効にする場合は、依存関係に固定バージョンの `Hypothesis` を追加し、`pyproject.toml` に `profile = "strict"` と `test-profile = "layered"` を設定する。

```sh
uv add --dev hypothesis==6.170.35
```

テストは `tests/` 直下に役割ごとのパッケージとして配置する（[test_project.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/test_project.py)）。

| パッケージ | 役割と検査する境界 | `test_*.py` の扱い |
| --- | --- | --- |
| `tests/domain` | ドメインの公開 API。`Hypothesis` のプロパティテストまたは状態付きテストが必須 | 必須 |
| `tests/application` | ユースケースと実際のドメイン。外向きポートは構造的に適合する Fake を注入 | 必須 |
| `tests/adapters` | 入出力の変換。DTO、ユースケース、ポート、ドメイン型を参照可能 | 必須 |
| `tests/infrastructure` | 実装のポート契約。生成例では一時 SQLite への保存結果を照合 | 必須 |
| `tests/bootstrap` | 実際のエントリーポイントと配線。生成例では CLI を起動 | 必須 |
| `tests/contracts` | 再利用するポート契約（`assert_` で始まる関数）を定義 | 禁止 |
| `tests/verification` | ランタイム検証用のフィクスチャ・ヘルパーを配置 | 禁止 |

配置ルールは `CA170` で検査される。主な要件は次の通りである。

- `tests/` および配下の各パッケージに、`pass` または docstring のみで構成された不活性な `__init__.py` を置く
- シンボリックリンク、`.pyi` / `.pyc` / `.so` / `.pyd`、`conftest.py`、`sitecustomize.py`、`usercustomize.py` は拒否される
- すべての通常レイヤ（`domain` / `application` / `adapters` / `infrastructure` / `bootstrap`）に少なくとも 1 つの `test_*.py` を置く
- `tests/contracts` と `tests/verification` には `test_*.py` を置かず、ランタイム用フィクスチャや契約関数のみを置く

## import 許可リストとテストコードの制約

各テストモジュールおよび共通ヘルパーには、所属する役割ごとの静的検査（`CA171`）が適用される（[test_policy.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/test_policy.py)）。

### プロジェクト内部の参照範囲

テストからの import はモジュール直下の絶対形式 `from module import name` のみに限定され、公開シンボル（`_` で始まらないトップレベル定義）だけが参照できる。

| テストの役割 | 参照できる本体モジュールの役割 | 参照できるテストモジュール |
| --- | --- | --- |
| `domain` | `domain` | `tests.domain.*` |
| `application` | `domain`, `use_case`, `port`, `dto` | `tests.application.*`, `tests.contracts.*` |
| `adapters` | `adapter`, `use_case`, `port`, `dto`, `domain` | `tests.adapters.*` |
| `infrastructure` | `infrastructure`, `port`, `dto`, `domain` | `tests.infrastructure.*`, `tests.contracts.*` |
| `bootstrap` | `bootstrap` | `tests.bootstrap.*` |
| `contracts` | `port`, `dto`, `domain` | `tests.contracts.*` |
| `verification` | すべての役割 | `tests.verification.*` |

### 標準・外部ライブラリの許可リストと `test-allow-external`

全テスト共通で許可される外部・標準シンボルは次の通りである。

- `__future__`: `annotations`
- `collections.abc`: `Callable`, `Iterable`, `Iterator`, `Mapping`, `Sequence`
- `dataclasses`: `dataclass`, `replace`
- `enum`: `StrEnum`
- `hypothesis`: `example`, `given`, `strategies`
- `hypothesis.stateful`: `Bundle`, `RuleBasedStateMachine`, `initialize`, `invariant`, `precondition`, `rule`, `run_state_machine_as_test`
- `typing`: `ClassVar`, `Literal`, `Protocol`, `final`
- `unittest`: `TestCase`

外側の役割では追加の標準シンボルが許可される。

| テストの役割 | 追加で許可される標準シンボル |
| --- | --- |
| `adapters` | `contextlib.redirect_stderr`, `contextlib.redirect_stdout`, `io.StringIO` |
| `infrastructure` | `contextlib.closing`, `pathlib.Path`, `sqlite3.IntegrityError`, `sqlite3.OperationalError`, `sqlite3.connect`, `tempfile.TemporaryDirectory` |
| `bootstrap` | `contextlib.closing`, `pathlib.Path`, `sqlite3.connect`, `subprocess.run`, `sys.executable`, `tempfile.TemporaryDirectory` |
| `verification` | `contextlib.closing`, `sqlite3.connect`, `typing.Any` |

これ以外の外部ライブラリをテストで使う場合は、`pyproject.toml` の `[tool.cleanarch.test-allow-external]` にレイヤごとの公開シンボルを `module:symbol` 形式で登録する。

```toml
[tool.cleanarch.test-allow-external]
infrastructure = ["example_driver:Connection"]
```

### 禁止される記述

`CA171` は import 以外にも次の記述を拒否する。

- コメント（`#`）。テストの意図は docstring に記述する
- `TEST_BUILTINS` に含まれない組み込み名の参照、および `__` で始まる名前の参照（`__path__` を含む）
- `_` で始まる属性へのアクセス（`super().__init__` を除く）
- `unittest` の探索・実行フック（`load_tests`, `setUpModule`, `tearDownModule`, `skipTest`, `run`, `debug`, `defaultTestResult`, `doCleanups`, `doClassCleanups`, `id`, `__call__`, `__getattribute__`, `__getattr__`, `__setattr__`, `__init_subclass__`）の定義

## 再利用するポート契約（`tests/contracts`）

`tests/contracts` 配下の各モジュールには、`assert_` で始まるトップレベル関数を少なくとも 1 つ定義する必要がある。定義が存在しないモジュールは `CA171` で拒否される。

`application` と `infrastructure` のスイート実行時、ランナーは `tests/contracts` にあるすべての `assert_*` 関数を列挙し、`sys.setprofile` で実際の呼び出しを追跡する（[test_runner.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/test_runner.py)）。定義した契約のうち 1 つでも `application`（Fake 実装）または `infrastructure`（実実装）のテストから呼ばれなかった場合、そのレイヤのテストは失敗になる。

## `unittest` と `Hypothesis` の固定実行設定

テスト実行前に、ランナーは `Hypothesis` のバージョンが `6.170.35` と厳密に一致することを確認する。一致しない場合は設定エラーで終了する。

各レイヤは `unittest.TestLoader` と `unittest.TextTestRunner` によって実行され、`Hypothesis` には固定プロファイル `"cleanarch"` が適用される（[test_runner.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/test_runner.py)）。

| 設定項目 | 固定値 | 目的 |
| --- | --- | --- |
| `derandomize` | `True` | 入力生成を再現可能にする |
| `database` | `None` | ローカルの例データベースに依存させない |
| `deadline` | `None` | 実行環境の負荷による時間切れ揺らぎを防ぐ |
| `print_blob` | `True` | 失敗時の再現情報を出力する |
| `max_examples` | `64` | プロパティテストの試行回数を固定する |
| `stateful_step_count` | `20` | 状態付きテストの最大ステップ数を固定する |

`tests/domain` では、`is_hypothesis_test` で検出されるテストまたは `run_state_machine_as_test` を呼び出すテストが 1 件以上実行される必要がある。

## 隔離された実行環境とエラー判定

各レイヤのテストは、ソースとテストを新規の一時ディレクトリへコピーした上で、独立した Python サブプロセスとして実行される（[test_runner.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/test_runner.py)）。

- 起動オプションは `-I -B -X utf8`（隔離モード・バイトコード生成抑止・UTF-8 モード）
- 引き継ぐ環境変数は `PATH`, `SYSTEMROOT`, `WINDIR`, `LD_LIBRARY_PATH`, `DYLD_LIBRARY_PATH` に限定し、`PYTHONPATH`, `HOME`, `PYTHONUTF8` は一時ディレクトリ向けに再設定する
- スイートごとのタイムアウトは 45 秒

ランナーはテストの成否を `passed` / `failed` / `error` / `timeout` で分類する。次のような状態はすべて通過しない。

| 事象 | 判定と出力メッセージの目安 |
| --- | --- |
| `skip`、`expectedFailures`、`unexpectedSuccesses` が 1 件以上ある | `error`（`Layered tests must all execute and assert their promised behavior.`） |
| `setUp` / `tearDown` 等のフィクスチャ段階での失敗（`phase_errors`） | `error`（`A test fixture or suite failed to execute.`） |
| `tests/domain` で `Hypothesis` テストが 0 件 | `error`（`Domain tests must execute a Hypothesis property or state machine.`） |
| `application` / `infrastructure` で未実行の `assert_*` 契約がある | `error`（`Run each port contract in <role>: [...]`） |
| テストメソッド内のアサーション失敗・例外 | `failed` |
| 45 秒超過 | `timeout`（`<role> exceeded 45s.`） |

## 公開 API の model replay（`@machine`）

ドメインに `@machine` で宣言された有限状態機械がある場合、`domain` スイートが `passed` になった直後に公開 API に対する自動再生が実行される（[machine_replay.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/machine_replay.py)）。

1. 宣言された初期化メソッドを呼び出し、返り値の型と各フィールドの実行時型・値がモデルの初期状態と一致するか確認する
2. 初期状態から幅優先探索で到達可能な全状態をたどる
3. 各状態で全述語メソッドを呼び、モデルの受理集合と一致するか確認する
4. 各状態で全アクションメソッドを宣言範囲の引数組み合わせすべてに対して呼び出す
   - モデルに遷移がある場合は返り値が期待状態と一致することを確認し、未訪問なら探索キューに追加する
   - モデルに遷移がない場合は `ValueError` で拒否されることを確認する
   - 呼び出し後に元のインスタンスの状態が変化していないことを確認する

いずれかで不一致が起きると `AssertionError` となり、スイート全体のステータスは `error` になる。自動再生の仕様の前提となる状態機械の書き方は [有限状態機械と TLC](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) を参照する。

## レポートと失敗の読み解き方

各スイートのサブプロセスは `test-result.json` に次の件数を出力し、上位コマンド（`cleanarch test` / `cleanarch mutate` / `cleanarch verify`）が集約する。

| フィールド | 意味 |
| --- | --- |
| `status` | `passed` / `failed` / `error`（タイムアウト時は `timeout`） |
| `executed` | 実行された `unittest` メソッド数 |
| `properties` | 実行された `Hypothesis` プロパティ・状態付きテスト数 |
| `model_checks` | `@machine` の自動再生で検証したチェック件数（変異のテスト検出件数とは分けて記録） |
| `contracts` | 実行された `tests/contracts` の `assert_*` 関数数 |

`CA170` や `CA171` が出た場合は、テスト実行前の静的検査で止まっているため、診断の行番号とメッセージに従って配置・import・禁止構文を修正する。診断コードの一覧は [診断コードの完全な索引](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) を参照する。

実行時の失敗では、まず `status` が `failed` か `error` かを確認する。`failed` はテスト本体または実装の不整合、`error` は `skip` の混入・フィクスチャ失敗・契約の呼び忘れ・`Hypothesis` 不足・`@machine` 自動再生の不一致を示す。変異テストとの連携や JSON レポートの詳細は [変異テストと結果の解釈](https://github.com/watanko/cleanarch-spec/wiki/Mutation-Testing) および [verification.toml 全仕様](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest) を参照する。
