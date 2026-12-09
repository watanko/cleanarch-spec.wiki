# ドメインの Python 部分言語

CleanArch Spec の `domain` レイヤでは、副作用や暗黙の動的挙動を排除し、静的検査や形式検証の対象にできる Python 部分言語を強制する。対象範囲は `domain` ロールに属するモジュールのレコード、列挙型、操作関数、メソッド本体である。

部分言語の本体検査は [domain_dsl.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/domain_dsl.py#L1-L257) で、宣言やデコレータの制約は [strict_python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/strict_python.py#L420-L559) で実装している。宣言全体の規則は [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) も参照する。

## 不変レコードと列挙型を定義する

ドメインのデータ構造は、不変レコードと文字列列挙型で構成する。

### 不変レコード

レコードには `@final` と `@dataclass(frozen=True, slots=True, kw_only=True)` を付ける。フィールドは先頭に `_` を付けない公開名で型注釈を書き、初期値を置く場合は不変リテラルに限る（違反は `CA111`）。

型注釈に使えるのは次の範囲である。

| 分類 | 許可される記法 |
| --- | --- |
| スカラー型 | `bool`, `bytes`, `int`, `str`, `None` |
| 複合型 | 不変の `tuple[T, ...]` / `tuple[T1, T2]`, `\|` による union |
| リテラル型 | 不変リテラルのみを並べた `Literal[...]` |
| ドメイン型 | 宣言済みのドメインレコード・列挙型、メソッド内での `Self` |

コンストラクタに `__init__` を自作することは禁止されており、dataclass が生成するコンストラクタを使う（`CA114`）。

なお、`StrEnum` 型のフィールドを持つドメインレコードは有限状態機械のモデルとして扱われるため、`@machine` デコレータを付けずに定義すると `CA150` で拒否される。状態を表現しない値レコードで候補を制限したい場合は `Literal[...]` を使い、状態遷移を持つレコードは `@machine` を付けて定義する。詳細は [State-Machines](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) を参照する。

### 列挙型

状態の列挙には `@final` を付けた `StrEnum` を使う。メンバーは `_` で始まらない大文字名（`UPPER_CASE`）かつ重複しない文字列リテラルとし、最低 1 つ宣言する（違反は `CA121`）。

```python
from __future__ import annotations

from dataclasses import dataclass
from enum import StrEnum
from typing import Literal, final


@final
class Currency(StrEnum):
    JPY = "jpy"
    USD = "usd"


@final
@dataclass(frozen=True, slots=True, kw_only=True)
class Money:
    amount: int
    currency: Literal["jpy", "usd"] = "jpy"
    kind: Literal["cash", "credit"] = "cash"

    def __post_init__(self) -> None:
        if self.amount < 0:
            raise ValueError("amount must be non-negative.")

    def add(self, delta: int) -> Money:
        if delta <= 0:
            raise ValueError("delta must be positive.")
        return Money(amount=self.amount + delta, currency=self.currency, kind=self.kind)
```

## 操作本体で使える構文・演算子・定数

ドメイン関数とメソッドの本体は、`domain_body` が AST 単位で検証する。docstring のみを書いて本体が空の場合も含め、許可外の構文はすべて `CA124` になる。

### 構文と代入

| 項目 | 許可されるもの | 拒否されるもの（`CA124`） |
| --- | --- | --- |
| 制御構文 | `if` / `elif` / `else`, 条件式（`a if cond else b`）, `return`, `raise` | `for`, `while`, `try`, `with`, `match`, `assert`, 内包表記 |
| 代入 | 単一のローカル変数への代入（`x = ...`） | 分割代入（`a, b = ...`）, 属性代入（`self.x = ...`）, 累算代入（`+=`）, メソッド内での `self` への再代入 |
| リテラル | `None`, `bool`, `bytes`, `int`, `str`, 不変リテラルの `tuple`, 整数への単項 `+` / `-` | `float`, `list`, `dict`, `set` リテラル |
| 属性アクセス | `_` で始まらない公開フィールドや列挙メンバーの参照 | `_` で始まる属性の参照 |
| キーワード引数 | 名前を明示した呼び出し（`Money(amount=10, ...)`） | `**kwargs` 展開 |

### 演算子

`PURE_NODES` に含まれる演算子のみ使える。整数演算・ビット演算・比較・論理演算に限定される。

- 算術・ビット演算: `+`, `-`, `*`, `//`, `%`, `&`, `|`, `^`, `<<`, `>>`, `~`, 単項 `+`, 単項 `-`
- 比較: `==`, `!=`, `<`, `<=`, `>`, `>=`, `is`, `is not`, `in`, `not in`
- 論理: `and`, `or`, `not`

浮動小数点除算 `/` やべき乗 `**` は許可されない。

## 呼び出しと許可メソッド

操作本体から呼び出せる対象は静的に解決できる純粋なものに限られる。ローカル変数に束縛された関数オブジェクトの呼び出しや、未宣言の名前の参照は `CA124` になる。

### 許可される呼び出し

- 宣言済みのドメイン関数および値コンストラクタ
- 組み込み関数（`PURE_CALLS`）: `abs`, `all`, `any`, `bool`, `int`, `len`, `max`, `min`, `str`, `sum`, `tuple`
- 例外コンストラクタ: `ValueError`, `TypeError`

### 許可されるメソッド（`PURE_METHODS`）

レシーバのメソッド呼び出しは、文字列などの不変値メソッド 15 種に限られる。

`casefold`, `count`, `endswith`, `find`, `index`, `isalnum`, `isdigit`, `join`, `lower`, `removeprefix`, `removesuffix`, `replace`, `startswith`, `strip`, `upper`

```python
def normalize_code(raw: str) -> str:
    cleaned = raw.strip().upper()
    if not cleaned.startswith("INV-"):
        raise ValueError("code must start with INV-.")
    return cleaned
```

## 不変条件の検証と `__post_init__`

ドメインの不変条件に違反した場合は、`ValueError` または `TypeError` を直接生成して送出する。`raise ... from ...` のように原因例外を付ける記法や、他の例外クラスの送出、ローカル変数で `ValueError` / `TypeError` を隠蔽した状態での送出は `CA124` になる。

インスタンス生成時に常に成り立つべき不変条件は、`__post_init__(self) -> None` に書く。引数・デフォルト値・デコレータを付けず、戻り値注釈を `None` とする形式のみ認める（違反は `CA114`）。

## 再帰と循環の禁止（`CA130`）

同一モジュール内のドメイン操作では、直接再帰も相互再帰も禁止される。`domain_recursion` は静的に名前解決できる操作（トップレベル関数およびクラスメソッド）とコンストラクタの `__post_init__` フックを辿って呼び出しグラフを構築し、循環を検出すると `CA130` を報告する。

レコードのコンストラクタ呼び出しは、そのクラスに `__post_init__` が定義されている場合、`ClassName.__post_init__` への辺として追跡される。そのため、ヘルパー関数からレコードを生成し、その `__post_init__` から同じヘルパー関数を呼び出すような間接循環も `CA130` の対象になる。

また、`strip` のように `PURE_METHODS` に含まれる不変値メソッドと同じ名前をドメインメソッドに付けた場合も `CA130` で拒否される。

## 状態機械・記号証明との関係

ドメイン部分言語は、上位の検証機能と組み合わせて使う前提で設計されている。

- **有限状態機械（`@machine`）**: `StrEnum` 型のフィールドを持つドメインレコードには `@machine` が必須であり、未指定の場合は `CA150` になる。`@machine` を付けたレコードでは、元の値を変更せず新しいモデルを返す遷移メソッドを定義する。詳細は [State-Machines](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) を参照する。
- **記号証明（`fold_contract` など）**: ドメインのトップレベル関数には、`fold_contract` を含む証明用デコレータを 1 つ付けられる。部分言語で許された `ValueError` / `TypeError` による前提チェックや不変条件、および再帰禁止の制約が、Z3 による決定表や畳み込みの検証の前提になる。詳細は [Symbolic-Proofs](https://github.com/watanko/cleanarch-spec/wiki/Symbolic-Proofs) を参照する。

## 失敗の読み方と修正パターン

`CA124` と `CA130` はいずれもファイルパス・行番号・列番号と具体的な理由メッセージを返す。代表的な失敗と修正パターンを以下に示す。診断コード全体の索引は [Diagnostics](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) にある。

### 1. 許可外の演算子やリテラル（`CA124`）

```text
CA124: Div is outside the domain language.
CA124: Use scalar literals in domain operations.
```

浮動小数点の `/` や `0.1` を使った場合に発生する。整数演算 `//` に置き換える。

修正前:

```python
def tax(amount: int) -> int:
    return int(amount * 0.1)
```

修正後:

```python
def tax(amount: int) -> int:
    return (amount * 10) // 100
```

### 2. 許可外のメソッド呼び出しや属性代入（`CA124`）

```text
CA124: Call only approved immutable-value methods.
CA124: Assign only to a single local name.
```

`PURE_METHODS` にないメソッド（例: `split`）や、`self.x = ...` のような属性代入で発生する。許可メソッド（`strip` や `startswith` など）と新しいレコードの返却に書き換える。

修正前:

```python
def rename(self, name: str) -> None:
    self.name = name.strip()
```

修正後:

```python
def rename(self, name: str) -> Account:
    cleaned = name.strip()
    if not cleaned:
        raise ValueError("name must not be empty.")
    return Account(name=cleaned)
```

### 3. コンストラクタ経由の循環呼び出し（`CA130`）

```text
CA130: Recursive domain operations: Item.__post_init__, make_item.
```

`__post_init__` の中から同じレコードを生成するヘルパー関数を呼ぶと、コンストラクタ経由の循環として `CA130` になる。検証ロジックをレコード生成を含まない純粋な判定関数に分離して解消する。

修正前:

```python
@final
@dataclass(frozen=True, slots=True, kw_only=True)
class Item:
    code: str

    def __post_init__(self) -> None:
        if make_item(self.code).code != self.code:
            raise ValueError("unnormalized code.")


def make_item(raw: str) -> Item:
    return Item(code=raw.strip())
```

修正後:

```python
def normalize_item_code(raw: str) -> str:
    return raw.strip()


@final
@dataclass(frozen=True, slots=True, kw_only=True)
class Item:
    code: str

    def __post_init__(self) -> None:
        if normalize_item_code(self.code) != self.code:
            raise ValueError("unnormalized code.")


def make_item(raw: str) -> Item:
    return Item(code=normalize_item_code(raw))
```

## 関連ページ

- [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python): `domain` を含む各ロールの宣言・クラス・メソッド制約
- [State-Machines](https://github.com/watanko/cleanarch-spec/wiki/State-Machines): `@machine` による有限状態機械と TLC 検証
- [Symbolic-Proofs](https://github.com/watanko/cleanarch-spec/wiki/Symbolic-Proofs): `fold_contract` などの Z3 による関数・決定表・畳み込み検証
- [Diagnostics](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics): `CA124` や `CA130` を含む診断コード一覧
