# 有限状態機械と TLC

CleanArch Gate は、`domain` 層の frozen・slots・キーワード専用 dataclass に `@machine` を付けることで、実行時の Python メソッドそのものから有限状態機械を抽出し、TLC で形式検証する。TLA+ の仕様を別途手で同期する必要はない。

このページでは、全9種のマーカーとオプション、型と範囲の制約、状態機械の文法、TLC の検査内容とアーティファクト、Python 再生、および推論範囲を解説する。

## マーカーとオプション

マーカーは [`domain/formal.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/formal.py) で定義されている。`@machine` は `@final` の下、`@dataclass` の上に配置する。

| マーカー | オプション | 役割 |
| --- | --- | --- |
| `@machine` | `bounds`、`terminating=True` | 状態機械クラスを宣言し、整数フィールドの上下限と終了モデルかどうかを指定する |
| `@initial` | なし（`@staticmethod` と併用） | 唯一の初期状態を返す。引数を持たない |
| `@transition` | `bounds`、`fair=False` | 状態遷移を宣言し、整数イベント引数の上下限と弱公平性を指定する |
| `@invariant` | なし | 初期状態とすべての到達可能状態で成立すべき不変条件 |
| `@terminal` | なし | 終了状態を表す述語。既定の終了モデルでは必須 |
| `@progress` | なし | 実行中に繰り返し成立すべき条件（`[]<>P`） |
| `@leads_to` | `goal="述語名"` | トリガー述語が成立するたび、指定した目標述語がいずれ成立する応答条件（`P ~> Q`） |
| `@predicate` | なし | `@leads_to` の目標などから参照する名前付き状態述語 |
| `@cover` | なし | 述語が成立する到達可能状態が存在することを確認するカバレッジ条件 |

`@machine`、`@transition`、`@leads_to` は引数付き呼び出し形式で記述する。`@initial`、`@invariant`、`@terminal`、`@progress`、`@predicate`、`@cover` は括弧なしのベアなデコレーターとして記述する。オプションの値はすべてリテラルで指定する。

```python
from __future__ import annotations

from dataclasses import dataclass
from enum import StrEnum
from typing import final

from cleanarch_gate.domain.formal import (
    cover,
    initial,
    invariant,
    machine,
    terminal,
    transition,
)


@final
class Phase(StrEnum):
    OPEN = "open"
    DONE = "done"


@final
@machine(bounds={"attempts": (0, 2)})
@dataclass(frozen=True, slots=True, kw_only=True)
class TaskMachine:
    phase: Phase
    attempts: int

    @staticmethod
    @initial
    def create() -> TaskMachine:
        return TaskMachine(phase=Phase.OPEN, attempts=0)

    @transition(fair=True)
    def record_attempt(self) -> TaskMachine:
        if self.phase != Phase.OPEN:
            raise ValueError("Task is already closed.")
        if self.attempts >= 2:
            raise ValueError("Attempt limit reached.")
        return TaskMachine(phase=self.phase, attempts=self.attempts + 1)

    @transition(fair=True)
    def complete(self) -> TaskMachine:
        if self.phase != Phase.OPEN:
            raise ValueError("Task is already closed.")
        if self.attempts == 0:
            raise ValueError("At least one attempt is required.")
        return TaskMachine(phase=Phase.DONE, attempts=self.attempts)

    @invariant
    def done_requires_attempt(self) -> bool:
        return self.phase != Phase.DONE or self.attempts > 0

    @terminal
    def is_done(self) -> bool:
        return self.phase == Phase.DONE

    @cover
    def reached_limit(self) -> bool:
        return self.attempts == 2
```

## 型・範囲・評価予算

状態機械の抽出ルールは [`adapters/formal_python.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/formal_python.py#L190-L282) で検証される。

- **許可される型**: 状態フィールドとイベント引数は `bool`、`StrEnum`、上下限を宣言した `int` のみを受け付ける。自由な文字列や業務データは状態機械の外側のレコードに分離する。
- **整数範囲の厳密一致と端点の制限**: `@machine(bounds=...)` はクラス内のすべての `int` フィールドと過不足なく一致させる必要がある。`@transition(bounds=...)` も同様に、その遷移の `int` 引数と過不足なく一致させる。宣言する個別の整数端点は `-1000000` から `1000000`（両端を含む、`INTEGER_LIMIT = 1000000`）の範囲に収める必要がある。
- **TLC の整数制約**: TLA+ 出力時、整数値は `-(2**31) < value < 2**31` の範囲に収まる必要がある。範囲外の場合は `CA150` で失敗する。
- **評価予算の上限**: 1つの状態機械あたりの総評価回数（状態空間の直積 × 各ルールのイベント引数直積の総和）は `20000` 件（`LIMIT = 20000`）が上限である。これを超えると宣言エラーとなる。単一の整数範囲であっても `20001` 個の値を含む宣言は拒否される。

## 機械の形とメソッド文法

クラス本体には、デフォルト値を持たない型注釈付きフィールド、マーカー付きメソッド、および任意の docstring のみを置ける。`@machine` を付けていないクラスに形式的マーカーや `StrEnum` 型の状態フィールドを置いた場合も宣言エラーになる。

| 対象 | 受理される形 | 拒否される例 |
| --- | --- | --- |
| クラス全体の構成 | `@initial` 1つ、`@transition` 1つ以上、`@invariant` 1つ以上 | 初期状態が複数、遷移や不変条件が0件 |
| `@initial` | `@staticmethod` の直下に `@initial`、引数なし、戻り値注釈は自クラス名 | `self` を取る、他デコレーターを併用する |
| `@transition` | 第1引数が `self`、イベント引数は型注釈付き位置引数のみ、戻り値注釈は自クラス名 | デフォルト引数、`*args`、`**kwargs`、キーワード専用引数 |
| 述語系マーカー | 第1引数 `self` のみ、戻り値注釈は `bool` | 追加引数を取る、戻り値注釈が `bool` 以外 |
| 遷移メソッド本体 | 任意個の `if 条件: raise ValueError("リテラル")` に続き、全フィールドをキーワード指定した `return 自クラス(...)` | `else`/`elif` 付きガード、変数メッセージの `ValueError`、位置引数での生成 |
| 初期化・述語本体 | docstring を除き単一の `return` 文のみ（`@initial` は `self` 参照不可） | 途中の代入文や `if` 文 |

イベント引数名には、列挙型名、クラス名、`ValueError` と重複する名前を使えない。式として使える部分言語の詳細は [Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language) を参照する。

## フェアネス・終端・常駐

### 弱公平性（`fair=True`）

`@transition(fair=True)` を指定すると、生成される TLA+ の `Spec` にそのアクションに対する弱公平性 `WF_s(Action_i)` が追加される。これは「その遷移が継続して有効である限り、いずれ実行される」というスケジューリング仮定である。同一遷移の特定のイベント引数組み合わせが必ず選ばれることまでは仮定しない。

### 終了モデルと常駐モデル（`terminating=False`）

既定では `terminating=True` であり、終了状態を表す `@terminal` をちょうど1つ宣言する。TLC はすべての公平な実行がいずれ終了状態へ到達すること（`Termination == <>Terminal`）を検証する。

常駐型のモデルでは `@machine(terminating=False)` を指定する。この場合、`@terminal` は宣言できない。代わりに `@progress` または `@leads_to` を用いて活性（liveness）を記述する。

## 実行時検査

[`domain/formal.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/formal.py#L56-L126) の `@machine` デコレーターは、クラスの `__init__` と `@initial` / `@transition` メソッドをラップし、実行時にも境界を守る。

- **構築の閉鎖**: `ContextVar` により、`__init__` はそのクラスの `@initial` または `@transition` の実行中しか呼び出せない。外部から直接コンストラクターを呼ぶと `TypeError` になる（直接呼び出しは静的検査でも検出される）。
- **厳密な型と範囲の検査**: フィールド値およびイベント引数について、`type(value) is expected` の厳密な型一致と `bounds` の上下限を検査する。違反すると `ValueError` を送出する。

## TLC による検査・アーティファクト・診断

`cleanarch verify` または `cleanarch model` を実行すると、[`application/tla.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/application/tla.py) が TLA+ モデルを生成し、[`infrastructure/tlc.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/tlc.py) が同梱の TLC v1.7.4 を起動する。

Java 11 以上が必要であり、実行ファイルは `CLEANARCH_JAVA`、`JAVA_HOME`、`PATH` の順に解決される。同梱の `tla2tools.jar` は起動前に SHA-256 を照合し、TLC プロセスのタイムアウトは 120 秒である。モデルだけを再検証し、生成物を出力するには次を実行する。

```sh
uv run --locked cleanarch model --emit formal-results
```

`cleanarch verify --emit-models DIR` でも同様に既存の親ディレクトリ配下へ新規ディレクトリを作成して出力できる。CLI オプションの詳細は [CLI-and-Configuration](https://github.com/watanko/cleanarch-gate/wiki/CLI-and-Configuration) を参照する。

### TLC が自動検証する組み込み不変条件と性質

生成される `CleanArchModel.tla` では `CHECK_DEADLOCK FALSE` を設定した上で、以下の組み込み不変条件と時相性質を検証する。

| 名前 | 内容 |
| --- | --- |
| `TypeOK` | 状態タプルの長さと各フィールドの型・範囲 |
| `NoDeadEnd` | 終了状態でないすべての到達可能状態に、有効な遷移が1つ以上存在する |
| `NoIdleTransition` | 状態が変化しない自己ループ遷移が存在しない |
| `ClosedTerminal` | 終了状態ではどの業務遷移も有効にならない |
| ユーザー定義不変条件 | `@invariant` で宣言した各述語 |
| 時相性質 | `@terminal` の `Termination`、`@progress` の `[]<>P`、`@leads_to` の `P ~> Q` |

TLC の走査完了後、Python 側でも到達可能状態を探索し、TLC が報告した到達状態数と一致することを照合する。

### 出力アーティファクト

`--emit` 指定時、各状態機械名のサブディレクトリに以下が書き出される。

- `CleanArchModel.tla` / `CleanArchModel.cfg`: 生成された TLA+ モジュールと設定
- `source-map.json`: 元ソースのパス・行番号・SHA-256、フィールド順序、宣言状態数、`Action_i` と `Predicate_i` の対応表
- `tlc.txt`: TLC の標準出力・標準エラーのログ
- `counterexample.json`: TLC が反例を発見した場合のみ生成。各ステップのデコード済みフィールド値と、直前の状態から遷移しうる候補メソッド・引数の一覧を記録する

### 診断コードと反例の読み方

状態機械検証に関連する診断コードは次の4つである。全一覧は [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics) にある。

| コード | 原因 | 対処の目安 |
| --- | --- | --- |
| `CA150` | モデル宣言または TLA+ 生成時の制約違反（整数範囲外など） | 宣言の型・範囲・文法を修正する |
| `CA151` | TLC が不変条件または時相性質の反例を発見 | 出力されたトレースと `counterexample.json` で違反ステップの `fields` と `via` を確認する |
| `CA152` | カバレッジ違反（到達不能な `@transition`、一度も真にならない `@cover` / `@leads_to`、全宣言状態で常に真となる自明な述語） | ガード条件や述語を見直し、到達可能かつ非自明な仕様にする |
| `CA153` | Python 再生時の不一致 | モデル抽出結果と実際の Python クラス実行の乖離を確認する |

たとえば `CA151` が発生すると、コンソールに最大20ステップのトレースと TLC ログが出力される。`counterexample.json` の各要素は `fields`（デコード済みの状態名・値）と `via`（その状態へ到達するメソッド名・行番号・引数）を持つため、どの操作列で `NoDeadEnd` や `@invariant` が破られたかを Python の語彙で直接追跡できる。

## Python 再生

[`infrastructure/machine_replay.py`](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/machine_replay.py) は、抽出したモデル仕様を実際の Python クラスに対して再生する。

初期状態から到達可能なすべての状態とイベント引数の組み合わせについて、実際のメソッドを呼び出し、以下を検証する。

- 初期化と遷移が宣言した型そのもののインスタンスを返し、元の状態インスタンスを変更しないこと
- 各述語がモデル上の真偽値と一致すること
- モデルにない遷移入力は `ValueError` で拒否され、モデルにある遷移入力は期待通りの次状態を返すこと

不一致があれば `CA153` として報告される。

## 静的・実行時の差と推論範囲

- **静的検査と実行時検査の差**: 静的抽出では AST から全状態・全入力を列挙し、TLC で到達可能性・不変条件・時相性質・カバレッジを網羅検証する。実行時デコレーターはコンストラクター閉鎖と型・範囲チェックのみを軽量に強制し、時相性質や到達可能性の探索は行わない。
- **有限抽出・再生と非有界な記号畳み込みの違い**: `@machine` は宣言した有限の直積空間（上限 20000 評価）を具体的に列挙して TLC で検査し、Python 再生で実装と照合する。一方、任意長の操作列や上限のない整数に対する帰納的性質は有限列挙では扱えないため、Z3 を用いる非有界な記号畳み込みで検証する。詳細は [Symbolic-Proofs](https://github.com/watanko/cleanarch-gate/wiki/Symbolic-Proofs) を参照する。
- **証明の外側**: 個別モデルの検証範囲は、宣言した有限状態、イベント入力、および弱公平性の仮定に限られる。DB や外部システムとの並行実行、複数モデル間の相互作用、永続化層の整合性は、[Transactions](https://github.com/watanko/cleanarch-gate/wiki/Transactions) や [Alloy-and-Conformance](https://github.com/watanko/cleanarch-gate/wiki/Alloy-and-Conformance) など別の検証層で扱う。

## 関連ページ

- [Home](https://github.com/watanko/cleanarch-gate/wiki/Home) — 仕様ガイドの入口
- [Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language) — ドメインの Python 部分言語
- [Symbolic-Proofs](https://github.com/watanko/cleanarch-gate/wiki/Symbolic-Proofs) — Z3 の関数・決定表・畳み込み検証
- [CLI-and-Configuration](https://github.com/watanko/cleanarch-gate/wiki/CLI-and-Configuration) — CLI と設定のリファレンス
- [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics) — 診断コードの完全な索引
