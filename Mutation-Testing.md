# 変異テストと結果の解釈

CleanArch Gate の変異テストは、プロジェクト内の Python ソースコードに AST ベースの小さな変更（変異）を加え、各レイヤのテストや形式検証がその変化を検出できるかを検査する。実行には `cleanarch mutate` または `cleanarch verify --mutate` を使う。CLI オプションの全体は [CLI-and-Configuration](https://github.com/watanko/cleanarch-gate/wiki/CLI-and-Configuration)、各レイヤのテスト構成は [Layered-Tests](https://github.com/watanko/cleanarch-gate/wiki/Layered-Tests) を参照する。

## 実行方法と変異予算

```sh
uv run --locked cleanarch mutate --test-report mutations.json
uv run --locked cleanarch mutate --mutation-budget 300 --test-report mutations.json
```

変異テストを始める前に、まず無変更のソースに対して全レイヤの基準テストを実行する。基準テストが 1 つでも失敗すると変異解析は行わず、JSON レポートに `"mutation_status": "baseline-failed"` を記録して終了コード 1 で終了する。

基準テストが通過すると、生成した変異を先頭から順に実行する。1 回の実行で評価する上限は `--mutation-budget` で指定し、既定値は `200` である。予算を超えた変異は実行されず `unexecuted` となり、コマンド全体は失敗する。変異箇所が 1 件も見つからない場合も失敗として扱う。

## 変異の対象と生成順序

変異の計画は [mutation.py (adapters)](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/mutation.py#L46-L86) の `plan_mutations` が担当する。対象と順序の規則は次の通りである。

- ファイルパスの昇順にスナップショットを走査する。
- `.py` 以外のファイル、`__init__.py`、およびポリシー上でレイヤに属さないモジュールは除外する。
- ソースファイルのエンコーディングは BOM なしの UTF-8 に限る。それ以外のエンコーディングは設定エラーで停止する。
- 対象となる定義は、モジュール直下の関数・非同期関数と、モジュール直下のクラスに定義されたメソッド（`ClassName.method_name`）である。
- 各定義の本体を AST で走査し、一致した演算子ごとに変異を生成する。各変異にはパス・関数名・演算子・編集範囲の SHA-256 先頭 16 文字を ID として付与する。

## AST 変異演算子の一覧

通常の変異テストで適用される 11 種類の演算子を以下に示す。実装は [mutation.py (adapters)](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/mutation.py#L102-L248) にある。

| 演算子 | 対象レイヤ | 認識する構文と変異内容 |
| --- | --- | --- |
| `comparison` | `domain`, `application` | 単一演算子の比較式で `>` と `>=`、`<` と `<=`、`==` と `!=` を互いに入れ替える |
| `boolean` | `domain` | 論理演算の `and` と `or` を入れ替える |
| `arithmetic` | `domain` | 加算 `+` を減算 `-` に置き換える |
| `shift-matched-threshold` | `domain` | 同一関数内で同じ左辺と同一の整数リテラルを比較する対（`>=` と `<`、または `>` と `<=`）の閾値をまとめて `+ 1` する |
| `enum-result` | `domain` | ローカル定義の Enum メンバーを返す `return Enum.MEMBER` を同じ Enum の別メンバーに変える |
| `omit-normalization` | `domain` | 引数なしの `.strip()` 呼び出しを取り除き、レシーバ式そのままに置き換える |
| `omit-port-command` | `application` | `self._<port>.<method>(...)` の単独式文を `pass` に置き換える |
| `omit-sql-write` | `infrastructure` | 先頭が `DELETE `、`INSERT `、`REPLACE `、`UPDATE ` で始まる文字列リテラルを渡す `.execute(...)` または `.executemany(...)` の式文を `pass` に置き換える |
| `default-option` | `adapters` | `.add_argument(...)` のキーワード引数 `default` が文字列リテラルのとき、末尾に `.mutated` を付加する |
| `exit-code` | `adapters`, `bootstrap` | 整数リテラルを返す `return <int>` の値を `+ 1` する |
| `resource-wiring` | `bootstrap` | `.database` 属性参照を文字列リテラル `':memory:'` に置き換える |

## 独立実行と所有層・別層の判定

実行制御は [mutation.py (infrastructure)](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/mutation.py#L149-L176) の `_exercise` が行う。

各変異は、その都度作成する一時ディレクトリ（`cleanarch-mutant-`）にスナップショットを展開し、別プロセスで独立して実行する。最初に実行するのは、変異が属するレイヤ（所有層）のテストスイートである。所有層のテストが失敗すれば `test-detected` となり、その変異の検査は終了する。

所有層のテストが通過し、`domain` 層の形式判定でも検出・同値証明ができなかった変異は `survived` となる。このとき CleanArch Gate は、所有層より外側のレイヤ（`LAYERS` 配列で後続の層）のテストスイートをそれぞれ独立した一時ディレクトリで追加実行する。外側の層で失敗が起きた場合、そのレイヤ名を `other_layers` に記録する。

`other_layers` にレイヤ名が記録されても、その変異の状態は `survived` のままであり、コマンド全体は失敗する。これは「所有層自身のテストや仕様で欠陥を閉じ込められておらず、外側の結合テストに依存している」ことを示すためである。

## ドメイン層の証明判定と同値性の範囲

所有層が `domain` でテストを通過した変異は、`SymbolicTriage`（[mutation.py (infrastructure)](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/mutation.py#L179-L339)）が形式検証による分類を試みる。対象言語の仕様は [Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language)、[State-Machines](https://github.com/watanko/cleanarch-gate/wiki/State-Machines)、[Symbolic-Proofs](https://github.com/watanko/cleanarch-gate/wiki/Symbolic-Proofs) を参照する。

### 有限状態機械（`@machine`）のメソッド

変異先が `@machine` クラスのメソッドである場合、次の順で判定する。

1. 変異後のソースから状態機械を再抽出する。言語制約の診断が出た場合は `survived`、対象機械が抽出できない場合は `inconclusive` とする。
2. 元の機械で初期状態から到達可能な状態集合（`reachable_states`）を計算し、変更前後で対象述語が受理する到達可能状態の集合が一致すれば `equivalent` と判定する。
3. 到達可能状態上で差がある場合は TLC を実行する。元のモデルが失敗すれば `inconclusive`、変異後モデルが失敗すれば `proof-detected`、両方通過すれば `survived` とする。

### 通常のドメイン関数

状態機械以外の関数は、まず `collect_proofs` で証明義務を再収集する。元の証明義務と比較して変化したクエリがあれば、元の義務が成り立つことを確認したうえで変異後の義務を Z3 で検査する。期待結果と異なれば反例付きで `proof-detected` とする。元の義務が未解決または違反している場合や、Z3 が `sat` / `unsat` 以外を返した場合は `inconclusive` となる。

証明義務で検出されず、かつ `collect_proofs` に診断が出ていない場合、`mutation_equivalence` で変異前後の関数同値性を Z3 に問い合わせる。

- `unsat`: すべての型付き入力に対して結果と全域性が一致すると証明されたため `equivalent` とする。
- `sat`: 振る舞いの違いまたは拒否の差を生む型付き入力が見つかったため、反例を `counterexample` に格納して `survived` とする。
- それ以外: `inconclusive` とする。

変異によってサポート対象の証明言語から外れた場合（診断あり）は `survived` となる。また、Z3 実行環境などの `ConfigError` が発生した場合は `inconclusive` となる。

## 結果状態と失敗の解釈

すべての変異が `test-detected`、`proof-detected`、`equivalent` のいずれかに分類された場合のみ、変異テストは成功（終了コード 0）する。それ以外の状態が 1 件でもあれば失敗（終了コード 1）する。

| 状態 | 成否 | 意味と対処 |
| --- | --- | --- |
| `test-detected` | 成功 | 所有層のテストが失敗し、変異を検出した |
| `proof-detected` | 成功 | Z3 の証明義務または TLC のモデル検査が変異を検出した |
| `equivalent` | 成功 | Z3 の関数同値性または到達可能状態上の述語比較で等価と証明された |
| `survived` | 失敗 | 所有層のテストも形式検証も変異を通過させた。所有層にテストや証明義務を追加する |
| `unexecuted` | 失敗 | `--mutation-budget` の上限に達して未実行。予算を増やすか対象を見直す |
| `timeout` | 失敗 | テストランナーが時間切れになった。無限ループを誘発した変異や重いテストを確認する |
| `inconclusive` | 失敗 | ソルバの結果不定、元の証明義務や TLC モデルの失敗、設定エラーなどで判定できなかった |

標準出力には各変異が `<path>:<line>: <role> <operator> <id>: <status>` の形式で出力される。`counterexample` がある場合は状態名の後ろに辞書形式で表示され、`other_layers` がある場合は `(detected by other layers: ...)` が付く。

たとえば次のような出力が出た場合、`domain` 層の `comparison` 変異が所有層のテストを通過し、`x=10` の入力で挙動が変わることが Z3 により示されている。`application` 層では検出されているものの、`tests/domain` 側に境界値 `x=10` を検証するテストまたは証明義務を追加する必要がある。

```text
src/app/domain/rules.py:42: domain comparison 9a1b2c3d4e5f6071: survived {'x': 10} (detected by other layers: application).
```

末尾にはレイヤごとの集計が `Mutation results for <layer>: {...}` として出力される。

## JSON レポートの構造

`--test-report <path>` を指定すると、基準テストと変異テストの証跡を JSON で出力する。出力ファイルは排他作成モード（`"x"`）で開くため、既存のファイルパスを指定するとエラーになる。

トップレベルのキーは次の通りである。

| キー | 内容 |
| --- | --- |
| `tests` | レイヤごとの基準テスト結果 |
| `source_sha256` | 検査対象ソースの相対パスと SHA-256 ハッシュの対応 |
| `tests_sha256` | テストファイルの相対パスと SHA-256 ハッシュの対応 |
| `mutations` | 各変異の結果レコード配列（基準テスト通過時） |
| `mutation_status` | 基準テスト失敗時のみ `"baseline-failed"` を記録 |

`mutations` 配列の各要素は次のフィールドを持つ。

| フィールド | 内容 |
| --- | --- |
| `id` | 変異の一意な 16 桁ハッシュ ID |
| `path`, `line` | 変異箇所のファイルパスと行番号 |
| `role`, `function`, `operator` | 所有層、対象関数またはメソッド名、適用した演算子名 |
| `mutant_sha256` | 変異後ファイル全体の SHA-256 ハッシュ |
| `edits` | `start`、`end`、`replacement` から成るバイトオフセット編集一覧 |
| `status` | 結果状態（`test-detected`、`survived` など） |
| `detail` | テスト出力、証明義務名、失敗理由などの詳細テキスト |
| `counterexample` | Z3 から得られた反例の変数割り当て辞書（ない場合は `{}`） |
| `other_layers` | 所有層以外で検出した外側レイヤ名の配列 |

## 専用のトランザクション変異

SQLite を用いる原子的なトランザクション実装に対しては、上記の一般的な AST 変異とは別に、トランザクション分割と冪等性チェック無効化を検査する専用変異（[transaction_mutation.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/transaction_mutation.py#L1-L97)）が用意されている。設定方法と検査の詳細は [Transactions](https://github.com/watanko/cleanarch-gate/wiki/Transactions) を参照する。
