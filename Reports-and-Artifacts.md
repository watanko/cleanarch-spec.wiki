# レポートと生成ファイルの仕様

CleanArch Gate v0.8.0 は、静的検査の診断結果を標準出力へ JSON 形式で出力するほか、形式検証モデルや実行ログ、ユースケース検証レポート、レイヤ別テスト・変異テストレポートをファイルとして保存できる。各出力の生成条件、ディレクトリ構成、JSON フィールドの意味と精査手順をまとめる。

コマンド全体のオプション体系は [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-gate/wiki/CLI-and-Configuration)、診断コード一覧は [診断コードの完全な索引](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics) を参照する。

## 出力の全体像と指定方法

レポートや生成ファイルを保存するには、対応する CLI オプションを指定する。

| 目的 | オプション / 出力先 | 主な生成物 |
| --- | --- | --- |
| 静的検査の機械可読診断 | `check --format json`（標準出力） | `files_checked`、`diagnostics` を含む JSON |
| TLA+ / Z3 / Alloy のモデルと実行記録 | `--emit-models <DIR>` | `.tla`、`.cfg`、`source-map.json`、`tlc.txt`、`counterexample.json`、`.smt2`、`report.json`、`receipt.json`、`source.sha256` |
| `verification.toml` の実行証跡 | `--verification-report <FILE>` | ユースケース検証レポート JSON |
| レイヤ別テストと変異テストの証跡 | `--test-report <FILE>` | テスト・変異テストレポート JSON（雛形では `quality-tests.json`） |

`--emit-models` の出力先ディレクトリは存在しない新規パスである必要がある（[tlc.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/tlc.py#L34-L35)、[cli.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/bootstrap/cli.py#L342-L343)）。同様に `--verification-report` と `--test-report` は排他作成モード（`"x"`）で開かれるため、既存ファイルの上書きは拒否される（[verification_runtime.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/verification_runtime.py#L140)、[mutation.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/mutation.py#L94)）。

## 静的検査の JSON 診断

`cleanarch check --format json` を実行すると、標準出力に単一の JSON オブジェクトが出力される（[cli.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/bootstrap/cli.py#L316-L326)）。終了コードは診断が 0 件なら `0`、1 件以上なら `1` である。

| フィールド | 型 | 意味 |
| --- | --- | --- |
| `files_checked` | `int` | 検査対象となった Python モジュール数 |
| `diagnostics` | `list[object]` | ソート済みの診断配列。違反がなければ空配列 |

`diagnostics` の各要素は診断オブジェクトであり、少なくとも `code`、`message`、`location` を持つ。`location` には対象ファイルの `path`、`line`、`column` が格納される。JSON 出力モードでは静的検査の結果を出力した時点で終了し、後続のモデル検査やテスト実行には進まない。

## 状態機械の TLA+ 成果物

`--emit-models <DIR>` を指定して状態機械検証を実行すると、各状態機械名ごとのサブディレクトリ `<DIR>/<machine.name>/` に以下のファイルが書き出される（[tlc.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/tlc.py#L46-L108)）。状態機械の記述規則は [有限状態機械と TLC](https://github.com/watanko/cleanarch-gate/wiki/State-Machines) を参照する。

| ファイル | 生成タイミング | 内容 |
| --- | --- | --- |
| `CleanArchModel.tla`（`.tla`） | TLC 実行前 | 生成された TLA+ 仕様本体 |
| `CleanArchModel.cfg`（`.cfg`） | TLC 実行前 | TLC の構成ファイル（不変条件や公平性の設定） |
| `source-map.json` | TLC 実行前 | Python ソースと TLA+ 演算子の対応表 |
| `tlc.txt` | TLC 実行後 | TLC の標準出力と標準エラー出力を結合した生ログ |
| `counterexample.json` | 違反検出時のみ | 反例トレースを Python のフィールド名・引数名へ復号した JSON 配列 |

`source-map.json` は [tla.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/application/tla.py#L152-L179) で生成され、次のフィールドを持つ。

- `machine`: 状態機械名
- `source`: 定義位置（`path`、`line`、`column`）
- `source_sha256`: 対象ソースファイルの SHA-256 ダイジェスト
- `initializer`: 初期化メソッド名
- `fields_in_tuple_order`: 状態タプル `s` の各要素に対応するフィールド定義
- `declared_state_count`: 宣言された状態空間の総数
- `action_operators`: `Action_1` などの TLA+ 演算子名とメソッド名・定義位置・引数・`weak_fairness` の対応
- `predicate_operators`: `Predicate_1` などの演算子名と述語メソッド名・`kind`・`goal`・定義位置の対応

TLC が終了コード 10〜14（`TLC_VIOLATIONS`）を返すと `CA151` が出力され、`counterexample.json` が生成される。各要素は `fields`（復号された状態フィールドの辞書）と `via`（直前の状態から遷移しうるメソッド名・行番号・引数の配列）で構成される。

## Z3 と Alloy の成果物

`--emit-models <DIR>` は、Z3 の記号検証と Alloy の関係検証の成果物もそれぞれ `<DIR>/smt/` と `<DIR>/relations/` に保存する（[cli.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/bootstrap/cli.py#L344-L349)）。

### Z3（`<DIR>/smt/<proof.name>/`）

Z3 の各証明単位について、証明義務ごとの `.smt2` スクリプトと集計用の `report.json` が生成される（[smt.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/smt.py#L64-L115)）。詳細は [Z3 の関数・決定表・畳み込み検証](https://github.com/watanko/cleanarch-gate/wiki/Symbolic-Proofs) を参照する。

- `001.smt2`、`002.smt2` ...（`.smt2`）: 1 始まりの連番で保存される SMT-LIB 2 クエリ
- `report.json`: `family`、`source`、`source_sha256`、`obligations` を含む JSON。`obligations` の各要素は `obligation`（義務名）、`expected`（期待結果 `sat` / `unsat`）、`actual`（実測結果）、`counterexample`（反例変数の割り当て辞書）を持つ

期待結果と実測結果が一致しない場合は `CA161` が表示され、その証明単位の全義務を確認したうえで `report.json` が書き出される。

### Alloy（`<DIR>/relations/<stem>/`）

`formal/*.als` ごとに Alloy の実行ディレクトリが `<DIR>/relations/<ファイル名幹>/` へ複製され、元の `.als` ファイルと `source.sha256` が追加される（[alloy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/alloy.py#L146-L152)）。詳細は [Alloy と実装の適合検査](https://github.com/watanko/cleanarch-gate/wiki/Alloy-and-Conformance) を参照する。

- `receipt.json`: Alloy CLI が出力するコマンド実行レシート。`commands` 配下に各 `run` / `check` コマンドの結果が記録される
- 解インスタンスファイル: 適合検査の witness が必要な場合は XML（`<command>-solution-0.xml`）、それ以外は JSON 形式で保存される
- `<source.name>`: 検証に使用した `.als` ファイルのコピー
- `source.sha256`: `.als` ファイル本文の SHA-256 ハッシュ

## ユースケース検証レポート（`--verification-report`）

`verification.toml` に基づく検証（トランザクション、適合検査、マイグレーション、ルール紐づけテスト）の結果は、`--verification-report <FILE>` で JSON に保存できる（[verification_runtime.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/verification_runtime.py#L140-L162)）。設定仕様は [verification.toml 全仕様](https://github.com/watanko/cleanarch-gate/wiki/Verification-Manifest) を参照する。

| フィールド | 内容 |
| --- | --- |
| `scripts_sha256` | マイグレーション SQL スクリプト群のダイジェスト |
| `source_sha256` | 検証スナップショットに含まれる全ソースファイルの相対パスと SHA-256 の対応 |
| `fixtures_sha256` | `role == "verification"` のフィクスチャファイルの相対パスと SHA-256 の対応 |
| `alloy_witness_sha256` | 適合検査に渡した Alloy witness 辞書をキー順ソートして JSON 化した SHA-256 |
| `phases` | 実行した各フェーズの結果配列 |
| `rules` | `verification.toml` の各ルール定義に最終 `status`（`passed` / `failed`）を付与した配列 |

`phases` の各要素には `phase`（`transaction`、`transaction-mutation`、`conformance`、`migration`、`test`）と `status`、対象を示す `target` などが含まれる。`--mutate` 有効時に `transaction` フェーズが通過すると `transaction-mutation` フェーズが実行され、各変異体ごとに `operator`、`status`、`outcome`、`mutant_sha256`（変異後ソースの SHA-256）が記録される。いずれかのフェーズが `passed` 以外の場合は標準出力に `CA181` が出力される。

## テスト・変異テストレポート（`--test-report`）

レイヤ別テストと変異テストの結果は `--test-report <FILE>` で保存される（[mutation.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/mutation.py#L70-L148)）。テスト構造は [レイヤ別のテストと再利用する契約](https://github.com/watanko/cleanarch-gate/wiki/Layered-Tests)、変異状態の分類は [変異テストと結果の解釈](https://github.com/watanko/cleanarch-gate/wiki/Mutation-Testing) を参照する。

| フィールド | 出力条件 | 内容 |
| --- | --- | --- |
| `tests` | 常に出力 | レイヤ名ごとの `TestResult`（`status`、`executed`、`properties`、`output`、`model_checks`、`contracts`） |
| `source_sha256` | 常に出力 | 対象ソースファイル群の相対パスと SHA-256 の対応 |
| `tests_sha256` | 常に出力 | 全テストファイルの相対パスと SHA-256 の対応 |
| `mutations` | `--mutate` 指定かつベースライン全通過時 | 変異体ごとの解析結果配列 |
| `mutation_status` | `--mutate` 指定かつベースライン失敗時 | 固定値 `baseline-failed`（変異解析は実行されない） |

`tests` の各レイヤ構造は [test_runner.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/test_runner.py#L18-L25) の `TestResult` に一致する。`mutations` の各要素には `id`、`path`、`line`、`role`、`operator`、`function`、`mutant_sha256`、`edits` に加え、検出結果の `status`、`counterexample`、`other_layers`（他レイヤのテストで検出されたレイヤ名の配列）が含まれる。

`mutations[].status` には、形式検証によって変異体が検出された `proof-detected`、所有レイヤのテストによって検出された `test-detected`、等価変異体と判定された `equivalent`、および未検出のまま生存した `survived` が記録される。所有レイヤ以外のテストで検出された場合は `other_layers` に該当レイヤ名が記録されるが、所有レイヤ自身のテストや検証では検出されていないため、`status` は `survived` のままとなる。

## 失敗段階とファイル生成の有無

`cleanarch verify` はパイプラインの前段で失敗すると後段を打ち切る（[cli.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/bootstrap/cli.py#L327-L385)）。どの段階で止まったかによって、生成されるファイルが異なる。

| 失敗した段階 | `--emit-models` | `--verification-report` | `--test-report` |
| --- | --- | --- | --- |
| 静的検査（診断あり） | 未生成 | 未生成 | 未生成 |
| TLA+ モデル検査（`CA150` / `CA151`） | 該当状態機械の `.tla` / `.cfg` / `source-map.json` / `tlc.txt` / `counterexample.json`（`CA150` は生成前失敗） | 未生成 | 未生成 |
| Z3 / Alloy 検証（`CA161` など） | `smt/` と `relations/` に実行済み分を保存 | 未生成 | 未生成 |
| ソース検証（`verify_source`） | 前段の成果物は保存済み | 未生成 | 未生成 |
| ユースケース検証（`CA181`） | 前段の成果物は保存済み | 生成される | `layered_tests` 有効なら後続テストも実行され生成される |
| レイヤ別テスト失敗（`--mutate` あり） | 前段の成果物は保存済み | 実行済みなら生成済み | 生成される（`mutation_status: "baseline-failed"`） |
| 変異テスト失敗（未分類・生存など） | 前段の成果物は保存済み | 実行済みなら生成済み | 生成される（`mutations` に詳細記録） |

## 失敗を精査する順序

複数の成果物が出力された場合、上流の事実から順に確認すると原因の切り分けが速い。

1. **標準出力の診断コード**: まず `CA150` / `CA151`（TLC）、`CA161`（Z3）、`CA181`（ユースケース検証）、またはテスト失敗ログを確認し、どの段階で止まったかを特定する。
2. **形式モデルの反例**:
   - TLC 失敗時は `counterexample.json` で状態遷移と `via` のメソッド呼び出しを追い、必要なら `source-map.json` と `tlc.txt` で対応する述語（`Predicate_N`）を確認する。
   - Z3 失敗時は `report.json` の `obligations` から `actual != expected` の項目と `counterexample` を確認し、対応する連番の `.smt2` を読む。
   - Alloy 失敗時は `receipt.json` で失敗コマンドを特定する。
3. **ユースケース検証の `phases` と `rules`**: `--verification-report` の `phases` で `status != "passed"` の要素を探し、トランザクション変異失敗なら `outcome` と `mutant_sha256` を確認する。最後に `rules` でどの仕様ルールが落ちたかを照合する。
4. **テストと変異の `tests` / `mutations`**: `--test-report` で `mutation_status` が `baseline-failed` になっていないか確認する。ベースラインが通っている場合は `mutations` から `status` が `survived` の変異体（`other_layers` に他レイヤでの検出記録がある場合も含む）を抽出し、`path`、`line`、`operator`、`other_layers` を見て所有レイヤに不足しているテストを補う。

## GitHub Actions での配布単位

`cleanarch init` が生成する `.github/workflows/quality.yml` では、Python バージョンごとのマトリクス実行で `--test-report quality-tests.json` を出力し、`actions/upload-artifact` で配布する構成になっている（[scaffold.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/scaffold.py#L131-L162)）。

```yaml
- run: uv run --locked cleanarch verify --require-models --require-proofs --require-tests --mutate --test-report quality-tests.json
- uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4.6.2
  if: always()
  with:
    name: quality-tests-${{ matrix.python-version }}
    path: quality-tests.json
```

`if: always()` が指定されているため、テストや変異テストで失敗した場合でも `quality-tests.json` が生成されていれば、Python バージョン別のアーティファクト `quality-tests-<python-version>` として回収できる。ただし静的検査や形式検証の段階で失敗した場合は `quality-tests.json` 自体が未生成のまま終了する。導入手順と CI 全体像は [導入、利用と CI](https://github.com/watanko/cleanarch-gate/wiki/Quickstart) および [仕様ガイドの入口](https://github.com/watanko/cleanarch-gate/wiki/Home) を参照する。
