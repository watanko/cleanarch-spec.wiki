# Z3 の関数・決定表・畳み込み検証

`domain` モジュール直下の純粋関数に [`cleanarch_gate.domain.proof`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/proof.py) のデコレーターを付与すると、CleanArch Gate は Python 本体を制御フローと `QF_LIA` の論理式へ変換し、Z3 で性質を自動証明する。実行時のデコレーター自体は関数をそのまま返す恒等関数であり、検証は静的解析と SMT ソルバー呼び出しで行う。

対象となるドメインコードの記述制約は [Strict-Python](https://github.com/watanko/cleanarch-gate/wiki/Strict-Python) と [Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language) を参照する。

## 実行方法と環境準備

Z3 による証明は `cleanarch prove`（Z3 と Alloy を実行）または `cleanarch verify`（さらに TLC、Ruff、ty、Semgrep を実行）で呼び出す。

```sh
uv run --locked cleanarch prove --require-proofs --emit proof-results
```

- **必須フラグ**: `--require-proofs` を指定すると、対象プロジェクトに証明宣言が存在することを要求する。生成先の CI ではすべての宣言種別をこのフラグで要求する。
- **Z3 のバージョン**: [`smt.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/smt.py) は Z3 `4.15.0` を要求する。既存プロジェクトでは `uv add --dev z3-solver==4.15.0.0` で導入する。
- **実行バイナリの上書き**: 環境変数 `CLEANARCH_Z3` を設定すると、uv 環境内の `z3` の代わりに指定した実行ファイルを使用する。バージョンが `Z3 version 4.15.0` に一致しない場合は設定エラーになる。

CLI オプションの全体像は [CLI-and-Configuration](https://github.com/watanko/cleanarch-gate/wiki/CLI-and-Configuration) を参照する。

## 証明マーカーと引数・既定値

[`proof.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/proof.py) が提供する 5 種類のマーカーをモジュール直下の関数に 1 つだけ付与する。引数はすべてキーワード引数かつ文字列リテラルで記述する。

| マーカー | 引数と既定値 | 検証する性質 |
| --- | --- | --- |
| `@contract` | `requires="True"`, `ensures`（必須） | 前提条件を満たす入力の存在、正常終了、戻り値 `result` が事後条件を満たすこと |
| `@decision_table` | `requires="True"` | 各行のガード定義性・到達性・戻り値定義性、入力領域の全域性、行間の排他性 |
| `@law` | `requires="True"` | `bool` を返す関数が有効入力で常に `True` を返すこと（例: 値引額の上限適用を二度行う冪等性） |
| `@equivalent` | `other`（必須）, `requires="True"` | 同一モジュール内の別関数と全有効入力で同じ値を返すこと |
| `@fold_contract` | `each="True"`, `invariant`（必須）, `ensures`（必須） | `tuple[int, ...]` の畳み込みを基底ケース・帰納ステップ・事後条件で証明すること |

生成サンプルの `domain/pricing.py` には、これら 5 種類すべての宣言例が含まれている。たとえば `@contract` を用いた最小の記述例は次の通りである。

```python
from __future__ import annotations

from cleanarch_gate.domain.proof import contract


@contract(requires="amount >= 0", ensures="0 <= result <= amount")
def ten_percent_off(amount: int) -> int:
    return amount - (amount * 10) // 100
```

## 受理される型と対象構文

[`smt_python.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/smt_python.py) が認識する型・構文と、拒否される（`CA160` になる）条件は次の通りである。

### 型とシグネチャ

- **対応する型**: `int`、`bool`、およびモジュールから可視な `StrEnum`。
- **通常関数の引数**: 位置引数のみ受理する。位置専用引数、キーワード専用引数、`*args`、`**kwargs`、既定値は不可。すべての引数と戻り値に明示的な型注釈が必要である。
- **予約名**: 引数名やローカル変数名は、同一モジュールの関数名・`StrEnum` 名・`ValueError` と重複してはならない。通常関数では引数名に `result` を使えない。
- **デコレーター**: `cleanarch_gate.domain.proof` からのトップレベル `from ... import ...`（`as` による別名可）で取り込んだマーカーを関数ごとに 1 つだけ付ける。

### 式と制御フロー

| 要素 | 受理される構文 | 制限・拒否される例 |
| --- | --- | --- |
| リテラル | `int`（$-10^{18}$ 〜 $10^{18}$）、`bool`、`StrEnum.MEMBER` | 範囲外の整数リテラル |
| 整数演算 | `+`, `-`, `*`, `//`, `%`, 単項 `+`/`-` | 非線形乗算（`*` は片方が整数リテラル必須）、`//`・`%` の除数が 0 以下または変数 |
| 論理・比較 | `not`, `and`, `or`, `==`, `!=`, `<`, `<=`, `>`, `>=`（連鎖比較可） | 異なる型同士の比較、`int` 以外への順序比較 |
| 条件式・呼び出し | `a if c else b`、同一モジュールの型付き純粋関数呼び出し | キーワード引数付き呼び出し、両分岐で型が異なる条件式 |
| 制御フロー | 分岐、局所代入、文字列リテラル 1 引数の `raise ValueError("...")` | `from` 句付きの `raise`、サイズ上限超過（述語 AST 128 ノード、`MAX_TERM_LENGTH=100000`（式長 100,000 文字）、`MAX_STEPS=1024`（1024 ステップ）） |

### 決定表と畳み込みの専用構文

- **`@decision_table`**: 関数本体は 1 つ以上の平坦な `if 条件: return 値`（`elif`/`else` なし、各 `if` 内に `return` 1 文のみ）を並べ、末尾に `raise ValueError("...")` を置く。
- **`@fold_contract`**: 引数は `tuple[int, ...]` の 1 つ、戻り値は `int` に固定される。本体は docstring を除き「アキュムレータの初期代入」「対象タプルを回す単一の `for` ループ（中身はアキュムレータへの再代入 1 文のみ）」「アキュムレータの `return`」の 3 文で構成する。アキュムレータ名、要素変数名、タプル引数名、`prefix_sum`、`count`、`result` の 6 つはすべて異なる名前にする。

## 各マーカーの証明条件と SAT / UNSAT の解釈

Z3 は各証明義務（obligation）を SMT-LIB2 の `(check-sat)` として評価する。

- **`UNSAT`**: 違反入力が存在しないこと（反例なし）を表す。事後条件や正常終了など、性質の成立を確かめる義務の期待値である。
- **`SAT`**: 条件を満たす具体入力が存在することを表す。期待値が `unsat` の義務で `SAT` が返れば反例の発見（失敗）となり、期待値が `sat` の義務（前提条件の非空性や決定表の到達性）では存在証明（成功）となる。
- **`unknown`**: ソルバーが判定を完了できなかった状態である。`unknown` やタイムアウト（ソルバー 10 秒、サブプロセス 20 秒）は検証成功とみなさずエラーにする。

### マーカーごとの証明義務一覧

| マーカー | 証明義務（`report.json` の `obligation`） | 期待値 |
| --- | --- | --- |
| 共通（`@fold_contract` 以外） | `precondition is defined` | `unsat` |
| 共通（`@fold_contract` 以外） | `precondition has an input` | `sat` |
| `@contract` | `implementation returns normally`, `postcondition`（`ensures` 内で `result` 参照必須） | 各 `unsat` |
| `@decision_table` | 各行の `row N guard is defined` / `row N is reachable`（`sat`） / `row N result is defined`、`decision table covers the input domain`、`decision rows are mutually exclusive` | 到達性のみ `sat`、他 `unsat` |
| `@law` | `implementation returns normally`, `law holds` | 各 `unsat` |
| `@equivalent` | `implementation returns normally`, `reference returns normally`, `results are equal` | 各 `unsat` |
| `@fold_contract` | `item precondition is defined`, `item precondition has a witness`（`sat`）, `induction base`, `inductive step`, `postcondition for arbitrary tuple length` | witness のみ `sat`、他 `unsat` |

### 同値性と前提条件の扱い

`@equivalent(other="ref", requires="...")` は、`requires` を満たす全入力について対象関数と `other` の双方が正常終了し、戻り値が等しいことを証明する。`other` には同一モジュール内の別の関数名を指定し、戻り値の型が一致している必要がある。

前提条件 `requires` は呼び出し側が保証する有効入力の領域であり、その外側での例外送出は検査対象に含めない。なお、変異テストの等価ミュータント判定で使われる `mutation_equivalence`（[`smt_python.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/smt_python.py#L101-L138)）は、例外詳細をモデル化しないため全域関数（両方が常に正常終了する関数）に対してのみ同値性を証明する。変異テストの詳細は [Mutation-Testing](https://github.com/watanko/cleanarch-gate/wiki/Mutation-Testing) を参照する。

## 任意長データの帰納証明と有限スコープ検証の違い

`@fold_contract` は、`tuple[int, ...]` の要素数に上限を設けずに性質を証明する。仕様式では処理済み要素の数学的な合計 `prefix_sum` と件数 `count`（`count >= 0`）を参照できる。

1. **基底ケース（`induction base`）**: 空タプル（`prefix_sum == 0`、`count == 0`）と初期値で `invariant` が成立する。
2. **帰納ステップ（`inductive step`）**: `count >= 0`、`invariant`、および要素条件 `each` が成り立つとき、次の要素を加えた更新後のアキュムレータ・`prefix_sum + item`・`count + 1` でも `invariant` が成立する。
3. **事後条件（`postcondition for arbitrary tuple length`）**: `count >= 0` と `invariant` から、最終結果 `result` に関する `ensures` が従う。

これに対し、Alloy（`formal/*.als`）は `for 1` から `for 12` までの有限スコープで関係モデルを探索し、TLC は有限状態空間を探索する。有限スコープの網羅探索は [Alloy-and-Conformance](https://github.com/watanko/cleanarch-gate/wiki/Alloy-and-Conformance) と [State-Machines](https://github.com/watanko/cleanarch-gate/wiki/State-Machines) を参照する。

## 出力ファイルと失敗の読み方

`--emit DIR`（`cleanarch verify` では `--emit-models DIR`）を指定すると、証明ごとに出力ディレクトリ `<連番3桁>-<モジュール.関数名>/` が作られる。

- **`001.smt2`, `002.smt2`, ...**: 各証明義務に対して Z3 へ渡した `.smt2` スクリプト。
- **`report.json`**: `family`、`source`（パス・行・列）、`source_sha256`、および各義務の `obligation`・`expected`・`actual`・`counterexample` を記録した JSON。

### 診断コード `CA160` と `CA161`

- **`CA160`**: 証明デコレーターの記述誤り、未対応の構文・型、予算超過など、Z3 実行前の変換段階で発生する。
- **`CA161`**: Z3 による証明義務の失敗を表す。期待値が `unsat` なのに `SAT` になった場合は具体的な反例（`counterexample {...}`）が出力され、期待値が `sat` なのに `UNSAT` になった場合は `no witness exists` が出力される。

たとえば `@contract` の事後条件が破れた場合、次のように出力される。

```text
src/app/domain/pricing.py:42: CA161 app.domain.pricing.discounted_price / postcondition: counterexample {"amount": 100, "rate": 120}.
```

この出力は、`amount=100, rate=120` が `requires` を満たすにもかかわらず `ensures` に違反したことを示す。`requires` の条件が緩すぎるのか、実装の境界処理が誤っているのかを、同じディレクトリの `.smt2` と `report.json` で確認する。すべての診断コードは [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics) を参照する。

## 関連ページ

- [Home](https://github.com/watanko/cleanarch-gate/wiki/Home)
- [Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language)
- [Alloy-and-Conformance](https://github.com/watanko/cleanarch-gate/wiki/Alloy-and-Conformance)
- [State-Machines](https://github.com/watanko/cleanarch-gate/wiki/State-Machines)
- [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics)
