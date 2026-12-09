# strict の Python 宣言と制約

CleanArch Gate の strict 検査は、プロダクションコードの Python 構文を静的な宣言中心のスタイルに揃える。実装は [strict_python.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/strict_python.py) にある。

このページでは、ファイル構成、モジュール直下の文、クラス形式、Protocol、DTO、依存注入、公開シグネチャの型、組み込み名、代入とレシーバーの制約を整理する。ドメイン層の演算や再帰の規則は [Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language)、層間の依存グラフと import 許可リストは [Architecture](https://github.com/watanko/cleanarch-gate/wiki/Architecture) を参照する。

## ファイルとモジュール直下の文

プロダクションコードは `.py` ファイルに実装と型注釈をまとめて置く。スタブファイル（`.pyi`）は拒否される。パッケージの `__init__.py` は不活性に保ち、モジュール直下の実行コードは関数の中へ移す。

| 対象 | 許可される記述 | 拒否される記述と診断 |
| --- | --- | --- |
| `__init__.py` | `docstring` と `pass` のみ | それ以外の文（`CA107`） |
| `.pyi` ファイル | なし | 配置自体を拒否（`CA107`） |
| コメントと説明 | `docstring` による説明 | `#` コメント全般（`CA117`） |
| 遅延評価の型注釈 | 宣言があるモジュールの `from __future__ import annotations` | 宣言があるのに欠落（`CA109`） |
| モジュール直下の文 | `from ... import ...`、`docstring`、`class`、`def` / `async def`、不変リテラルの `UPPER_CASE` 型付き定数 | 実行文、重複宣言、可変定数（`CA109`）。`ports` と `dto` では関数と定数も不可 |
| エントリポイント | `bootstrap/__main__.py` の `if __name__ == "__main__":`（`else` なし） | 他モジュールでのメインガードやトップレベル実行（`CA109`） |
| import の配置 | モジュール直下の `from module import name` | 関数内・クラス内・`if TYPE_CHECKING:` 内の import、`*`、プロジェクト内シンボルの別名 `as`（`CA108`） |

`if TYPE_CHECKING:` の分岐に import を入れると、モジュール直下の文ではないため `CA108` になる。型注釈の循環や遅延評価は `from __future__ import annotations` で解決する。

## クラス形式・Protocol・DTO

継承は `application.ports` の `Protocol` と `domain` の `StrEnum` に限定する。その他の具象クラスはすべて `@final` を付け、合成で組み立てる。ネストしたクラス定義は `CA110` になる。

| 役割 | クラス宣言の形式 | 本体の制約 | 主な診断 |
| --- | --- | --- | --- |
| `port`（`application.ports`） | 基底クラスは直接の `Protocol` のみ、デコレータなし | 公開の型付きメソッドを1つ以上定義し、本体は `...`（先頭に `docstring` 可）。フィールドと `pass` は不可 | `CA110`, `CA111`, `CA112` |
| `dto`（`application.dto`） | `@final` と `@dataclass(frozen=True, slots=True, kw_only=True)` | 公開の型付きフィールドを1つ以上定義。メソッドと `pass` は不可 | `CA110`, `CA111`, `CA121` |
| `use_case`（`application`） | `@final` と `@dataclass(frozen=True, slots=True, kw_only=True)` | 非公開フィールドにポートや不変設定を保持し、メソッドで操作を提供 | `CA110`, `CA119` |
| `domain` のレコード | `@final` と `@dataclass(frozen=True, slots=True, kw_only=True)`（状態機械は間に `@machine` を挟める） | 公開の型付きフィールドを1つ以上定義。`__init__` は不可、`__post_init__(self) -> None` のみ可 | `CA110`, `CA114`, `CA121` |
| `domain` の列挙 | `@final` と直接の `StrEnum` | 重複しない `UPPER_CASE` 名と文字列リテラルを1つ以上定義 | `CA110`, `CA121` |
| `adapter` / `infrastructure` / `bootstrap` | `@final` のみ、または `@final` + `@dataclass(frozen=True, slots=True)`（`kw_only=True` は任意） | 公開フィールド、メソッド、`pass` が可 | `CA110`, `CA111` |

`dataclass` のオプションはすべてリテラル `True` で指定する。フィールドや引数のデフォルト値は不変リテラルに限定される（違反時はフィールドが `CA111`、引数が `CA114`）。

## 依存注入と公開シグネチャの型

ユースケースと外層の境界では、依存の受け渡し方と公開する型を厳密に制限する。

- **ユースケースのフィールド（`CA119`）**: `use_case` クラスのフィールドは単一アンダースコア始まりの非公開名（`_repo` など、`__` 始まりは不可）にし、型注釈はインポートしたポート型または不変型（DTO を含む）に限定する。
- **ユースケースの公開シグネチャ（`CA119`）**: `_` で始まらないメソッドの引数と戻り値には、不変な値と `application.dto` の DTO だけを使える。ドメイン型や可変コレクションを直接露出すると `CA119` になる。
- **ポートのシグネチャ（`CA126`）**: ポートメソッドの引数と戻り値には、不変な値、ドメイン型、DTO を使える。可変な引数や `*args` / `**kwargs` は拒否される（`CA114` / `CA126`）。
- **アダプターとインフラへの注入（`CA118`）**: `adapters` と `infrastructure` で `use_case` を import した場合、その名前は型注釈専用として扱われる。関数本体などで実行時に参照・生成すると `CA118` になる。ユースケースの実体は `bootstrap` で組み立て、引数として受け取る。
- **非公開属性の参照（`CA119` / `CA113`）**: 自身の `self` または `cls` 以外に対する `_attr` 参照は `CA119`、`__attr` 参照は `CA113` になる。

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import final

from myapp.application.dto import CreateOrderInput, OrderView
from myapp.application.ports import OrderRepository


@final
@dataclass(frozen=True, slots=True, kw_only=True)
class CreateOrder:
    _orders: OrderRepository

    def execute(self, request: CreateOrderInput) -> OrderView:
        ...
```

## 関数・メソッドと組み込み名

すべての関数とメソッドは引数・戻り値に型注釈を付け、モジュール直下またはクラス直下に定義する。ネストした関数定義や `lambda` は `CA115` になる。

- **デコレータと特殊メソッド（`CA114`）**: 許可されるメソッドデコレータは `classmethod`、`property`、`staticmethod` のみ。特殊メソッドは `__init__`、`__post_init__`、`__call__`、`__enter__`、`__exit__`、`__aenter__`、`__aexit__` に限定される（内層では `__init__` も不可）。
- **組み込み名の許可リスト（`CA113` / `CA110`）**: 組み込み関数や組み込み例外は役割ごとの許可リスト（[ROLE_BUILTINS](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/strict_python.py#L64-L75)）に制限される。`type` は型注釈内でのみ許可され、実行時に使うと `CA110` になる。

| 役割 | 許可される組み込み名の範囲 |
| --- | --- |
| `domain` | ドメイン純粋関数群 + `ValueError`, `TypeError`, `staticmethod` |
| `dto`, `port` | スカラー型（`bool`, `bytes`, `int`, `str` など）+ `tuple` |
| `use_case`, `infrastructure` | 境界用組み込み群（基本型、コレクション、主要例外など）+ `classmethod`, `property`, `staticmethod` |
| `adapter` | 境界用組み込み群 + `classmethod`, `property`, `staticmethod`, `input`, `print` |
| `bootstrap` | 境界用組み込み群 + `classmethod`, `property`, `staticmethod`, `SystemExit`, `__name__` |

## 代入・状態変更とレシーバー

オブジェクトの状態変更や名前の再束縛は、層と対象に応じて診断される。

| 記述 | 診断 | 対処 |
| --- | --- | --- |
| 内層（`domain` / `application`）での属性代入・添字代入・`del`（例: `obj.x = 1`, `items[0] = v`） | `CA128` | 新しい不変値を組み立てて返すか、宣言されたポートを呼び出す |
| 外層での import 済みシンボル・モジュール宣言シンボル・`cls` に対する属性/添字変更 | `CA113` | インポート元やクラス定義を書き換えず、構成時の注入で渡す |
| `global` / `nonlocal` の使用 | `CA113` | 状態を引数と戻り値で明示的に受け渡す |
| メソッドの第1位置引数以外での `self` / `cls` への束縛（代入、引数、`except ... as self`、`match` パターンなど） | `CA127` | `self` と `cls` はメソッドの本来のレシーバー引数にのみ使う |
| import 済みの名前や予約名（`type`, `__name__`, `classmethod` 等）の再束縛 | `CA108` | 別のローカル変数名を使う |

## 失敗の読み方と修正例

アダプター層でユースケースを直接インスタンス化した場合、`CA118` が報告される。

```text
src/myapp/adapters/cli.py:12:12: CA118 Receive application operations through an argument wired in bootstrap.
```

この診断は、`adapters` 内の `cli.py` が `use_case` を型注釈以外の場所（値としての参照や呼び出し）で使っていることを示す。次のように関数やクラスの引数で受け取り、組み立ては `bootstrap` に寄せる。

```python
from __future__ import annotations

from myapp.application.create_order import CreateOrder
from myapp.application.dto import CreateOrderInput


def handle_create(use_case: CreateOrder, item_id: str) -> str:
    result = use_case.execute(CreateOrderInput(item_id=item_id))
    return result.order_id
```

同様に、ユースケース内で `self._cache[key] = value` のように書き換えると `CA128` が出る。状態保持が必要ならポートを定義し、インフラ層に実装を移す。

## 対象範囲と関連ページ

このページで扱う strict 検査は、Python の AST とトークンに対する静的宣言の制約に限定される。

- ドメイン層の純粋関数、許可演算子、再帰禁止、`@machine` の規則: [Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language)
- 5層構造、依存方向、標準ライブラリ・サードパーティの import ポリシー: [Architecture](https://github.com/watanko/cleanarch-gate/wiki/Architecture)
- 副作用やトランザクション境界の検査: [Transactions](https://github.com/watanko/cleanarch-gate/wiki/Transactions)
- SQLite の DDL やマイグレーション互換性の検査: [Migrations](https://github.com/watanko/cleanarch-gate/wiki/Migrations)
- すべての診断コード一覧: [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics)
