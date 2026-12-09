# CLI と設定のリファレンス

`cleanarch` コマンドは、Clean Architecture のレイヤ依存検査から形式検証、テスト実行、変異テストまでを一貫して実行する CLI である。設定はプロジェクト直下の `pyproject.toml` 内 `[tool.cleanarch]` テーブルに記述する。

実装の根拠は [cli.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/bootstrap/cli.py)、[project.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/project.py)、[verification.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/verification.py)、[pyproject.toml](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/pyproject.toml) に基づく。導入手順は [Quickstart](https://github.com/watanko/cleanarch-gate/wiki/Quickstart)、診断コードの詳細は [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics) を参照する。

## 目的別コマンド一覧

`cleanarch` は 7 つのサブコマンドを提供する。`init` 以外の各コマンドは `--project` で指定したディレクトリ（既定値はカレントディレクトリ）の `pyproject.toml` を読み込む。

| コマンド | 目的 | 必須プロファイル・前提 | 主な関連ページ |
| --- | --- | --- | --- |
| `init` | 新規ディレクトリにサンプルプロジェクトを生成する | なし | [Quickstart](https://github.com/watanko/cleanarch-gate/wiki/Quickstart) |
| `check` | 全ソースモジュールの静的検査を実行する | なし（`--require-strict` で `strict` 必須） | [Architecture](https://github.com/watanko/cleanarch-gate/wiki/Architecture) |
| `verify` | 厳格ゲート、形式検証、隔離 CI 検査、テスト・検証計画を一括実行する | `profile = "strict"` | [Strict-Python](https://github.com/watanko/cleanarch-gate/wiki/Strict-Python) |
| `model` | `domain` の有限状態機械を抽出し TLC で検査する | `profile = "strict"` | [State-Machines](https://github.com/watanko/cleanarch-gate/wiki/State-Machines) |
| `prove` | Z3 の証明義務と有界 Alloy 検査を実行する | `profile = "strict"` | [Symbolic-Proofs](https://github.com/watanko/cleanarch-gate/wiki/Symbolic-Proofs) / [Alloy-and-Conformance](https://github.com/watanko/cleanarch-gate/wiki/Alloy-and-Conformance) |
| `test` | レイヤ別の `unittest` および Hypothesis テストスイートを実行する | `profile = "strict"` かつ `test-profile = "layered"` | [Layered-Tests](https://github.com/watanko/cleanarch-gate/wiki/Layered-Tests) |
| `mutate` | 実装への変異生成に対してレイヤ別テストを実行する | `profile = "strict"` かつ `test-profile = "layered"` | [Mutation-Testing](https://github.com/watanko/cleanarch-gate/wiki/Mutation-Testing) |

`model` と `prove` は `verification.toml` およびテストインベントリを読み込まず、対象の形式検証のみを実行する。

## フラグとオプション仕様

### 全コマンド共通および `init` / `check`

| フラグ / 引数 | 適用コマンド | 型・値 | 既定値 | 動作と制約 |
| --- | --- | --- | --- | --- |
| `-h`, `--help` | ルートおよび全サブコマンド | フラグ | なし | `argparse` により自動付与されるヘルプメッセージを表示して終了する |
| `directory` | `init` | `Path`（位置引数） | なし（必須） | プロジェクトを作成する新規ディレクトリ |
| `--package` | `init` | `str` | なし（必須） | トップレベルの Python パッケージ名 |
| `--basic` | `init` | フラグ | `False` | 基本的なテストと形式検証のサンプル構成で生成する |
| `--project` | `check`, `verify`, `model`, `prove`, `test`, `mutate` | `Path` | カレントディレクトリ | `pyproject.toml` を含むプロジェクトルート |
| `--format` | `check` | `text` / `json` | `text` | 診断結果の出力形式。`check` 以外のコマンドは常に `text` |
| `--require-strict` | `check` | フラグ | `False` | `pyproject.toml` で `profile = "strict"` が設定されていない場合に設定エラーとする |

### 形式検証・テスト・変異テスト・レポート出力

| フラグ | 適用コマンド | 型・値 | 既定値 | 動作と制約 |
| --- | --- | --- | --- | --- |
| `--require-models` | `verify` | フラグ | `False` | `domain` に `@machine` が 1 つも宣言されていない場合 `CA150` で失敗する |
| `--require-proofs` | `verify`, `prove` | フラグ | `False` | 追加の証明ファミリおよび Alloy relation のいずれかが欠けている場合 `CA160` で失敗する |
| `--emit-models` | `verify` | `Path` | なし | 形式検証の成果物を書き出す新規ディレクトリ（TLC 用ファイルはモデル名のサブディレクトリ配下、Z3 は `smt/`、Alloy は `relations/` 配下） |
| `--emit` | `model`, `prove` | `Path` | なし | 入力ファイルや反例を書き出す新規ディレクトリ（`prove` は配下に `smt/` と `relations/` を作成） |
| `--require-tests` | `verify` | フラグ | `False` | `test-profile = "layered"` を必須にし、テストゲートを有効化・要求する |
| `--mutate` | `verify` | フラグ | `False` | 変異テストの実行を選択する（`test-profile = "layered"` を必須にし、変異テストの分類結果を要求する） |
| `--mutation-budget` | `verify`, `mutate` | `int` | `200`（`DEFAULT_BUDGET`） | 変異テストの予算。変異テスト実行時は 1 以上の正の整数が必須 |
| `--test-report` | `verify`, `test`, `mutate` | `Path` | なし | テスト結果レポートを書き出す新規ファイル。`test-profile = "layered"` が必須 |
| `--require-verification` | `verify` | フラグ | `False` | `verification.toml` の存在と検証を必須にする |
| `--verification-report` | `verify` | `Path` | なし | 検証計画レポートを書き出す新規ファイル。指定時は `verification.toml` も必須となる |

`verify` におけるテストの有効化（`pyproject.toml` の `test-profile = "layered"` の設定や、`--require-tests` / `--test-report` による必須化）と、変異テストの選択（`--mutate` および `--mutation-budget`）は明確に区別される。テストが有効であっても、`--mutate` を指定しない限り `verify` で変異テストは実行されない。一方、`--mutate` を指定すると変異テストが選択されると同時に `test-profile = "layered"` が必須となる。

`--test-report` と `--verification-report` には既存のファイルやシンボリックリンクを指定できない。両方を同時に指定する場合、同一パスを指す指定も拒否される。`verification.toml` の仕様は [Verification-Manifest](https://github.com/watanko/cleanarch-gate/wiki/Verification-Manifest) を参照する。

## 終了コードと出力先

| 終了コード | 意味 | 主な発生条件 |
| --- | --- | --- |
| `0` | 成功 | 診断が 0 件であり、実行した形式検証・CI 検査・テスト・変異テストがすべて通過した |
| `1` | 検証失敗 | アーキテクチャ診断が 1 件以上ある、または TLC・Z3・Alloy・Ruff・ty・Semgrep・テスト・変異テストのいずれかが失敗した |
| `2` | 設定・環境・入出力エラー | `pyproject.toml` の不正、必須プロファイル未設定、外部ツールの起動・設定エラー（`ConfigError` 経由で処理されるツール不足やバージョン不一致を含む）、ファイル I/O エラー、引数構文エラー |

出力先の使い分けは次の通りである。

- **標準出力**: テキスト形式の診断（`path:line:column: CODE message`）、`--format json` 時の JSON（`files_checked` と `diagnostics`）、通過メッセージ（`Clean Architecture check passed (N Python files).`）、各検証ツールの進捗と検出結果
- **標準エラー出力**: `ConfigError` および `OSError` のメッセージ（`cleanarch: <詳細>` の形式）
- **ファイル・ディレクトリ**: `--emit`、`--emit-models`、`--test-report`、`--verification-report` で指定した新規パス

## `pyproject.toml` の設定リファレンス

設定は `[tool.cleanarch]` テーブルに記述する。未定義のキーや、廃止された `[tool.cleanarch.infrastructure]` テーブルが含まれている場合は設定エラー（終了コード 2）で拒否される。

```toml
[tool.cleanarch]
package = "myapp"
source-root = "src"
profile = "strict"
require-models = true
test-profile = "layered"

[tool.cleanarch.test-allow-external]
infrastructure = ["sqlalchemy:create_engine"]
```

| キー | 型 | 既定値 | 認識される値と制約 |
| --- | --- | --- | --- |
| `package` | `str` | なし（必須） | ASCII の Python 識別子。予約語および標準ライブラリ名と重複不可。`profile = "strict"` では `cleanarch_gate` 不可、`test-profile = "layered"` では `tests` 不可 |
| `source-root` | `str` | `"src"` | プロジェクト内の相対パス。絶対パス、`..` を含むパス、空パス、途中にシンボリックリンクを含むパスは不可 |
| `profile` | `str` | `"imports"` | `"imports"` または `"strict"` のみ許可 |
| `allow-external` | `table` | `{}` | `domain` と `application` キーのみ許可（各値はトップレベル import 名の配列、自パッケージ名不可）。`profile = "strict"` では指定不可 |
| `require-models` | `bool` | `false` | `profile = "strict"` の場合のみ `true` を許可。`true` のとき `domain` に `@machine` が無ければ `CA150` |
| `test-profile` | `str` | 未設定 | `"layered"` のみ許可。`profile = "strict"` かつ `package != "tests"` が必須 |
| `test-allow-external` | `table` | `{}` | `test-profile = "layered"` が必須。キーは `adapters`、`infrastructure`、`bootstrap` のみ許可。要素は `module:Symbol` 形式の公開サードパーティ名（先頭 `_` 不可、自パッケージ・`tests`・`cleanarch_gate`・標準ライブラリ不可） |

ソースツリーの走査では、必須パッケージ（パッケージルートおよび 5 レイヤ）に `__init__.py` が無い場合、シンボリックリンクやビルド成果物（`.so`、`.pyd`、`__pycache__` 外の `.pyc`）が含まれる場合、あるいは同名モジュールとパッケージディレクトリが衝突する場合に `CA001` が報告される。`__pycache__` ディレクトリ直下の `.pyc` は `imports`・`strict` の両プロファイルでスキップされ、`__pycache__` ディレクトリの存在自体は違反ではない。`profile = "imports"` では `__pycache__` ディレクトリ配下を走査対象から除外するのに対し、`profile = "strict"` では `__pycache__` 配下に `.py` または `.pyi` ファイルが存在する場合に拒否される。

## 環境変数と解決の優先順位

形式検証の外部ランナーは、同梱 JAR または仮想環境内のバイナリを既定で利用し、環境変数で実行パスを上書きできる。

| 環境変数 | 用途 | 解決の優先順位と既定動作 |
| --- | --- | --- |
| `CLEANARCH_JAVA` | TLC（同梱 1.7.4）および Alloy（同梱 6.2.0）を実行する Java バイナリの指定 | 最優先。ローカル実行には Java 11 以上が必要（CI ワークフローでは Java 21 を選択） |
| `JAVA_HOME` | `CLEANARCH_JAVA` 未設定時の Java 探索先 | 2 番目。設定されていれば `JAVA_HOME/bin/java` を使用し、未設定なら `PATH` 上の `java` を使用する |
| `CLEANARCH_Z3` | Z3 実行ファイル（`z3-solver==4.15.0.0` 由来、バイナリ 4.15.0）の指定 | 最優先。未設定時は仮想環境内の実行ファイル探索にフォールバックする |
| `CLEANARCH_TEST_TLC` | CleanArch Gate 自体のテストスイートで TLC 関連テストを有効化するゲート（`1` で有効） | フレームワーク開発用。通常の `cleanarch verify` 実行時の要件ではない |
| `CLEANARCH_TEST_PROOFS` | CleanArch Gate 自体のテストスイートで証明関連テストを有効化するゲート（`1` で有効） | フレームワーク開発用。通常の `cleanarch verify` 実行時の要件ではない |

Hypothesis は `6.170.35` が開発依存として固定されている。

## `verify` における CI ツールの対象固定

`cleanarch verify` は、静的診断と形式検証を通過したソーススナップショットを一時ディレクトリ（`cleanarch-verify-*`）へ展開してから Ruff、ty、Semgrep を実行する。プロジェクトの `.gitignore` やローカル設定ファイルによる検査回避を防ぎ、検証済みファイル集合と完全に一致する対象を固定するためである。`source-root` が `src` 以外の場合、一時ディレクトリ内では `src/` に配置され、その旨が標準出力へ通知される。

| ツール | 固定バージョン | 実行方法 | 対象固定と設定隔離の仕組み |
| --- | --- | --- | --- |
| Ruff | `0.17.6` | 仮想環境内バイナリを厳密バージョン一致で実行 | `--isolated --no-respect-gitignore --exclude "" --target-version py311 --no-cache` で `format --check` と `check --select E4,E7,E9,F,B,I,SIM,UP` を `src`（およびテスト時は `tests`）へ実行 |
| ty | `1.3.0` | 仮想環境内バイナリを厳密バージョン一致で実行 | 一時生成した `ty.toml`（`python-version = "3.11"`、`root = ["src"]` または `["src", "."]`）を使い、`--python <sys.executable> --no-respect-ignore-files --include-scripts --error-on-warning` で実行 |
| Semgrep | `1.188.0` | `uv tool run --no-config --python 3.12 --from semgrep==1.188.0` で実行 | 同梱 `semgrep.yml` を展開し、`--strict --error --disable-nosem --no-git-ignore --x-ignore-semgrepignore-files --max-target-bytes 0 --metrics off --disable-version-check --json src` を実行。さらに JSON 出力の `paths.scanned` とスナップショット内の全ソース集合を比較し、未スキャンファイルやエラーがあれば終了コード 2 で失敗する |

## 具体的な失敗の読み方

設定ミスやツール要件の不一致は `cleanarch:` プレフィックス付きで標準エラー出力へ出力され、終了コード `2` で停止する。

```text
cleanarch: Verification requires ruff==0.17.6. Run it in the uv project environment.
```

この出力は、`cleanarch verify` が現在の Python 実行環境（`sys.executable` と同じディレクトリ）で `ruff --version` を確認した結果、`0.17.6` と一致しなかったことを示す。仮想環境を `uv` で同期し、要求バージョン（Ruff `0.17.6`、ty `1.3.0`）が揃った環境から再実行する。

一方、アーキテクチャや形式検証の契約違反は標準出力に診断コード付きで出力され、終了コード `1` となる。

```text
pyproject.toml:1:0: CA150 Declare at least one finite @machine in domain.
```

この出力は、`--require-models` または `pyproject.toml` の `require-models = true` が有効であるにもかかわらず、`domain` レイヤに `@machine` が 1 つも宣言されていないことを示す。有限状態機械の記述方法は [State-Machines](https://github.com/watanko/cleanarch-gate/wiki/State-Machines) を参照する。

## 適用範囲と制約

- `cleanarch` の CLI が直接対象とするのは、単一の `[tool.cleanarch]` を持つ Python プロジェクトである。
- `verify` の Semgrep 検査は `uv` コマンドおよび Python 3.12 の利用を前提とする。Ruff と ty は実行中の Python 仮想環境内に厳密なバージョンでインストールされている必要がある。
- `model` と `prove` は `domain` の形式検証に特化しており、テストポリシーや `verification.toml` の検査は行わない。プロジェクト全体の整合性を確認する場合は `verify` を使用する。

関連ページ: [Home](https://github.com/watanko/cleanarch-gate/wiki/Home) / [Quickstart](https://github.com/watanko/cleanarch-gate/wiki/Quickstart) / [Strict-Python](https://github.com/watanko/cleanarch-gate/wiki/Strict-Python) / [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics)
