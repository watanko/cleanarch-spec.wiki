# 導入、利用と CI

CleanArch Spec `0.9.0` を公開リポジトリから取得し、サンプルプロジェクト `task_demo` を生成して検証・実行するまでの手順をまとめる。あわせて生成先の CI 設定、既存プロジェクトへの段階導入、よくある失敗の対処も示す。

全体像は [仕様ガイドの入口](https://github.com/watanko/cleanarch-spec/wiki/Home)、コマンドと設定の詳細は [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration) を参照する。

## 前提ツール

| ツール | 用途 | 備考 |
| --- | --- | --- |
| Git | リポジトリの取得と管理 | 公開リポジトリの `git clone` に使う |
| uv | 依存解決、仮想環境管理、wheel 生成 | `uv.lock` に基づく再現実行に使う |
| Python | 実行・検査ランタイム | `>=3.11`（生成 CI では 3.11 と 3.14 を対象にする） |
| Java | TLC と Alloy の実行 | 生成 CI では Temurin の Java 21 を使用する |

CleanArch Gate からの更新では配布名と import 名を入れ替える。[移行手順](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/README.md#cleanarch-gate-から移行する)

## 公開リポジトリの取得と wheel の作成

フレームワーク本体を取得し、依存環境を同期して wheel を生成する。手順は [README.md](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/README.md) に基づく。

```sh
git clone https://github.com/watanko/cleanarch-spec.git
cd cleanarch-spec
uv sync --locked
uv build --wheel
```

`uv build --wheel` を実行すると、`dist/cleanarch_spec-0.9.0-py3-none-any.whl` が生成される。

## サンプルプロジェクトの生成と実行

### 1. プロジェクト生成と wheel の導入

フレームワークのルートで `task_demo` を生成し、ビルドした wheel を `vendor/` にコピーして `uv add` で依存に追加する。

```sh
uv run --locked cleanarch init ../task-demo --package task_demo
mkdir -p ../task-demo/vendor
cp dist/cleanarch_spec-0.9.0-py3-none-any.whl ../task-demo/vendor/

cd ../task-demo
uv add vendor/cleanarch_spec-0.9.0-py3-none-any.whl
```

`uv add` により `pyproject.toml` と `uv.lock` が更新される。

`cleanarch init` の挙動は [scaffold.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/scaffold.py) で定義されている。

| オプション・指定 | 認識される内容 | 拒否される内容 |
| --- | --- | --- |
| `--package` | 小文字英数字とアンダースコアからなる有効な Python パッケージ名（例: `task_demo`） | 大文字・ハイフン始まりなどの不正名、または `cleanarch-spec`、`ruff`、`ty`、`tests`、`hypothesis`、`z3-solver` と衝突する名前 |
| 既定（`--basic` なし） | `verification.toml`、`migrations/0001.sql`、`migrations/0002.sql`、検証用ドライバとテスト、および `--require-verification` を含む CI を生成する | 既存ディレクトリへの上書き生成 |
| `--basic` | 最小構成のテンプレートを生成し、検証マニフェスト・マイグレーション・`--require-verification` を省く | 既存ディレクトリへの上書き生成 |

### 2. 静的検査、SQLite CLI 実行、総合検証

生成先ディレクトリで、`check`、SQLite を使う CLI 実行、`verify` の順に試す。この公開リポジトリ取得から `task_demo` の一連の操作は実行確認済みである。

```sh
uv run --locked cleanarch check
uv run --locked python -m task_demo.bootstrap "仕様を読む" --db tasks.sqlite3
uv run --locked cleanarch verify --require-models --require-proofs --require-tests --require-verification --mutate --test-report quality-tests.json --verification-report verification-report.json
```

各コマンドの役割は次の通りである。

- `cleanarch check` は `profile = "strict"` に従い、レイヤ依存や strict 制約を検査する。
- `python -m task_demo.bootstrap "仕様を読む" --db tasks.sqlite3` は `tasks.sqlite3` にタスクを保存し、`Saved:` を含む結果を出力する。
- `cleanarch verify` はモデル検査（`--require-models`）、Z3/Alloy 証明（`--require-proofs`）、レイヤ別テスト（`--require-tests`）、`verification.toml` に基づく副作用・適合・移行検証（`--require-verification`）、および変異テスト（`--mutate`）をまとめて実行し、`quality-tests.json` と `verification-report.json` を書き出す。

各項目の詳細は [レイヤ別のテストと再利用する契約](https://github.com/watanko/cleanarch-spec/wiki/Layered-Tests)、[変異テストと結果の解釈](https://github.com/watanko/cleanarch-spec/wiki/Mutation-Testing)、[verification.toml 全仕様](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest) を参照する。

## CI とアーティファクト

生成された `.github/workflows/quality.yml`（[scaffold.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/scaffold.py#L125-L163)）は、Python `3.11` と `3.14` のマトリクスで Java 21（Temurin）と uv をセットアップし、`uv sync --locked` の後に `cleanarch verify` を実行する。

- 既定生成では `--require-models --require-proofs --require-tests --require-verification --verification-report verification-report.json --mutate --test-report quality-tests.json` を実行し、`quality-tests.json` と `verification-report.json` を `if: always()` でアーティファクト `quality-tests-<python-version>` として保存する。
- `--basic` で生成した場合は `--require-verification` と `verification-report.json` が除かれ、`quality-tests.json` のみを保存する。
- CI でオフライン解決や再現性を保つため、`uv.lock` と `vendor/cleanarch_spec-0.9.0-py3-none-any.whl` をリポジトリにコミットする。`.gitignore` では `quality-tests.json`、`verification-report.json`、`*.sqlite3` が除外される。

フレームワーク本体の CI 定義は [.github/workflows/architecture.yml](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/.github/workflows/architecture.yml) にあり、本体のテストに加えて生成プロジェクトの `verify` も実行する構成になっている。

## 既存プロジェクトへの段階導入

既存の Python プロジェクトでは、`pyproject.toml` に `[tool.cleanarch]` を追加して段階的に厳格化できる。

```toml
[tool.cleanarch]
package = "orders"
source-root = "src"
profile = "imports"
```

| 段階 | 設定・実行 | 検査範囲 |
| --- | --- | --- |
| 1. 依存境界の導入 | `profile = "imports"`（省略時の既定） | 外側から内側への依存方向と `[tool.cleanarch.allow-external]` の許可リストを検査する |
| 2. strict 化 | `profile = "strict"` | 依存境界に加え、strict の Python 宣言・制約を検査する |
| 3. 形式検証の必須化 | `require-models = true` と CI での `verify --require-models --require-proofs` | 形式モデルと証明の通過を必須にし、`imports` への緩和やプロファイル削除も失敗にする |

レイヤ設計は [役割、依存グラフと import](https://github.com/watanko/cleanarch-spec/wiki/Architecture)、strict の制約は [strict の Python 宣言と制約](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) を参照する。

## よくある失敗と対処

### 長いパッケージ名による `I001` とフォーマット差分

生成時に長いパッケージ名を指定すると、`tests/verification/drivers.py` で Ruff の import 並び替え診断 `I001` やフォーマット差分が発生することがある。生成先ディレクトリで次の順に自動修正を適用する。

```sh
uv run --locked ruff check --fix src tests
uv run --locked ruff format src tests
```

### `--package` の命名エラー

`--package` にハイフンや大文字を含む名前、あるいは `tests` や `cleanarch-spec` など依存と衝突する名前を渡すと、`cleanarch init` は設定エラーで停止する。`task_demo` のような小文字スネークケースの独立した名前を指定する。

### `uv sync --locked` の失敗

`vendor/cleanarch_spec-0.9.0-py3-none-any.whl` や `uv.lock` がリポジトリに含まれていないと、別環境や CI での `uv sync --locked` が失敗する。ローカルで `uv add` した後の `uv.lock` と `vendor/` の wheel を両方コミットする。

### Java 未導入によるモデル・証明検証の失敗

`--require-models` や `--require-proofs` を付けて `verify` を実行する際、Java が入っていない環境では TLC や Alloy の起動に失敗する。ローカルでも Java 21 を用意するか、CI 環境で実行する。その他の診断コードの読み方は [診断コードの完全な索引](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) を参照する。
