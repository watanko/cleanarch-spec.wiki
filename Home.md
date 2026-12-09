# cleanarch-gate v0.8.0 Wiki

`watanko/cleanarch-gate` は、Python プロジェクトにクリーンアーキテクチャの5層構成を導入し、依存ルール・テスト・形式検証をまとめて検査するためのツールである。ソースコードは [GitHub リポジトリ](https://github.com/watanko/cleanarch-gate)、技術仕様は [README.md](https://github.com/watanko/cleanarch-gate/blob/main/README.md) にまとまっている。

このページでは、初めて使う Python 開発者が手元でサンプルプロジェクトを生成して動かし、日々の検査とレポート確認まで進める手順を順にまとめる。

## 目的

Python でクリーンアーキテクチャを採用しても、実装が進むにつれて層をまたぐ import や責務の混在が起きやすい。`cleanarch-gate` は次の2点を自動化することで、設計と実装のずれを防ぐ。

- 5層構造のひな形生成と、依存方向・静的ルールの機械的な検査（`cleanarch init` / `cleanarch check`）
- ユニットテスト、プロパティベーステスト、変異テスト、形式検証の一括実行（`cleanarch test` / `cleanarch mutate` / `cleanarch verify`）

## クイックスタート

まずは手元でタスク保存デモを生成し、`Saved: 最初のタスク` と出力されるところまで動かす。

### 事前に用意するもの

- Python 3.11 以上
- Git
- uv
- Java 21（全検査を実行する場合。生成される CI 設定と同じバージョン）

### 実行手順

公開リポジトリをクローンして wheel をビルドし、生成したデモプロジェクトへ組み込んで検査・実行する。

```bash
git clone https://github.com/watanko/cleanarch-gate.git
cd cleanarch-gate
uv sync --locked
uv build --wheel
uv run --locked cleanarch init ../task-demo --package task_demo
mkdir -p ../task-demo/vendor
cp dist/cleanarch_gate-0.8.0-py3-none-any.whl ../task-demo/vendor/
cd ../task-demo
uv add vendor/cleanarch_gate-0.8.0-py3-none-any.whl
uv run --locked cleanarch check
uv run --locked python -m task_demo.bootstrap "最初のタスク" --db demo.sqlite3
```

最後のコマンドで次の出力が返れば成功である。

```text
Saved: 最初のタスク
```

この時点で、5層構成のプロジェクト生成、静的ルール検査、SQLite へのタスク保存までが一通り動作している。

## タスク保存を例にした5層の分担

先ほど実行した `task_demo` では、「最初のタスク」を保存する処理が次の5層に分かれている。

- `domain`: 業務のルールを置く層。外部ライブラリや保存先に依存しない。
- `application`: 処理手順（ユースケース）とポートを置く層。タスクの保存は `TaskRepository` ポートを通して呼び出す。
- `adapters`: CLI の入力受け取りや出力整形を担う層。
- `infrastructure`: SQLite などの具体実装を置く層。`TaskRepository` の実装をここに配置する。
- `bootstrap`: 各層の部品を組み立てて起動する層。

依存は外側から内側へ向かうのが原則である。たとえば `domain` や `application` から外側の層へ依存するような外向き依存を書くと、`uv run --locked cleanarch check` で `CA101` のようなルール違反として検出される。

## 日々の検査とレポートの見方

開発中は目的に応じてコマンドを使い分ける。

- `uv run --locked cleanarch check`: ディレクトリ構成と静的ルールを検査する。
- `uv run --locked cleanarch test`: 5層それぞれの `unittest`、Hypothesis によるプロパティテスト、ポート契約テストを実行する。
- `uv run --locked cleanarch mutate`: 変異テストを実行し、テストが実装の変更を検知できるか確認する。
- `uv run --locked cleanarch verify`: ツール全体の検査、形式検証、設定済みテストをまとめて実行する。

### 全検査の実行

形式検証と変異テストを含む全検査を実行するときは、次のコマンドを使う。レポート出力先（`--test-report` と `--verification-report`）には毎回新しいパスを指定する。

```bash
uv run --locked cleanarch verify \
  --require-models \
  --require-proofs \
  --require-tests \
  --require-verification \
  --mutate \
  --test-report quality-tests.json \
  --verification-report verification-report.json
```

### レポートと形式検証の見方

検査結果は2つの JSON レポートに出力される。ユースケースと検証項目の対応はプロジェクト内の `verification.toml` で定義されている。

- `quality-tests.json`: レイヤ別のテスト結果と変異テストの結果を記録する。
- `verification-report.json`: ユースケース別のルール、副作用、適合、移行の検証結果を記録する。

`cleanarch verify` が内部で扱う形式検証の役割は次の通りである。

- **TLC**: 有限モデルに対する状態遷移の検査を行う。
- **Z3**: 対応する Python 部分言語で書かれた契約などを検証する。
- **Alloy**: 指定範囲の関係モデルを検査し、名前付きの具体例を実際の実装に流す適合検査を行う。生成例では SQLite が観測対象の DB になる。

検査が失敗した場合は、出力やレポートから「失敗した場所」「対象のルール」「具体的な反例」の3点を確認すると原因を追いやすい。

## つまずいたとき

### 長いパッケージ名で Ruff の import 整形が指摘された

`cleanarch init` で長いパッケージ名を指定した際に Ruff の import 整形エラーが出た場合は、生成先のプロジェクトディレクトリで次の2つを順に実行する。

```bash
uv run --locked ruff check --fix src tests
uv run --locked ruff format src tests
```

### 全検査で Java を見つけられない

`cleanarch verify` で Java が見つからないエラーが出た場合は、Java 21 の環境を用意したうえで実行する。PATH から自動検出されない場合は、環境変数 `CLEANARCH_JAVA` に Java 実行ファイルへのパスを指定する。

```bash
CLEANARCH_JAVA=/path/to/java uv run --locked cleanarch verify ...
```
