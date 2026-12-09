# 役割、依存グラフと import

CleanArch Spec は、Python パッケージの AST から `import` 文を抽出し、レイヤと役割の依存方向、シンボルの直接定義、循環依存、外部パッケージの利用を静的に検査する。検査には `imports` と `strict` の 2 つのプロファイルがあり、プロジェクトの段階に応じて使い分ける。プロファイルの指定方法は [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration) を参照する。

## プロファイル比較: strict と imports

`imports` はレイヤ間の依存方向とコア層の外部依存を検査するプロファイルである。`strict` はこれに加え、役割単位の依存制約、直接定義シンボルの強制、循環依存の禁止、役割ごとの外部シンボル許可リストを適用する。

| 検査項目 | `imports` | `strict` |
| --- | --- | --- |
| レイヤ依存 (`CA101`) | 内側方向すべてを許可 (`allows_layer`) | `STRICT_DEPENDENCIES` で厳密に制限 |
| 役割依存 (`CA125`) | 検査しない | `ROLE_DEPENDENCIES` で制限 |
| `import` 形式 | `import` / `from ... import` とも許可 | `from module import name` のみ許可 (`CA108` / `CA120`) |
| 再エクスポート・パッケージ import (`CA105`) | 許可 | 禁止（定義モジュールから公開シンボルを直接 import） |
| 循環依存 (`CA106`) | 検査しない | 解決済みモジュール辺の有向グラフで禁止 |
| 動的ロード | `builtins.__import__` 等を `CA104` で拒否 | `import` 形式と外部許可リストで遮断 |
| 外部依存の許可 | コア層のみ `CORE_STDLIB` と `allow-external` で制限 (`CA102`) | 役割ごとの許可リストと `infrastructure` 限定 (`CA116` / `CA120`) |
| `if TYPE_CHECKING:` 内の import | 通常の import と同様に検査 | 通常の import と同様に検査（`TYPE_CHECKING` 自体も未許可） |

判定ロジックの定義は [domain/policy.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py) と [application/check.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/application/check.py) にある。

## レイヤと役割のパッケージ配置

対象パッケージ `<package>` の直下に 5 つのレイヤを配置する。`application` 配下では `dto` と `ports` のサブパッケージを独立した役割として識別する。ルートパッケージの `__init__.py` は空、`pass`、docstring、`from __future__ import ...` のみに保ち、それ以外の文を置くと `CA001` になる（[adapters/python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/python.py#L34-L44)）。

| モジュール配置 | レイヤ (`Layer`) | 役割 (`Role`) | 主な責務 |
| --- | --- | --- | --- |
| `<pkg>.domain.*` | `domain` | `domain` | ドメインモデル、状態機械、純粋な業務規則 |
| `<pkg>.application.dto.*` | `application` | `application.dto` | 境界をまたぐ入出力データ型 |
| `<pkg>.application.ports.*` | `application` | `application.ports` | `Protocol` による外部境界の契約 |
| `<pkg>.application.*`（上記以外） | `application` | `application` | ユースケースの調整と実行 |
| `<pkg>.adapters.*` | `adapters` | `adapters` | CLI や入力変換などの駆動側アダプタ |
| `<pkg>.infrastructure.*` | `infrastructure` | `infrastructure` | DB、HTTP、ファイルなどの外部 I/O 実装 |
| `<pkg>.bootstrap.*` | `bootstrap` | `bootstrap` | 具象実装の組み立てと依存性注入 |

役割の解決は [Policy.role_of](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L220-L228) が担う。

## 内部依存制約（レイヤと役割）

`check_dependencies` は各 `import` に対して、まずレイヤ間の許可を判定し（違反時は `CA101`）、`strict` では続いて役割間の許可を判定する（違反時は `CA125`）。

| 依存元の役割 | `imports` で許可される依存先レイヤ | `strict` で許可される依存先役割 (`ROLE_DEPENDENCIES`) |
| --- | --- | --- |
| `domain` | `domain` | `domain` |
| `application.dto` | `domain`, `application` | `application.dto` |
| `application.ports` | `domain`, `application` | `domain`, `application.dto`, `application.ports` |
| `application`（ユースケース） | `domain`, `application` | `domain`, `application.dto`, `application.ports`, `application` |
| `adapters` | `domain`, `application`, `adapters` | `application.dto`, `application`, `adapters` |
| `infrastructure` | `domain`, `application`, `adapters`, `infrastructure` | `domain`, `application.dto`, `application.ports`, `infrastructure` |
| `bootstrap` | 全 5 レイヤ | `application.dto`, `application.ports`, `application`, `adapters`, `infrastructure`, `bootstrap` |

`strict` では次の 3 点が特に重要である。

- `adapters` から `domain` への依存はレイヤ制約の違反となり `CA101` が出る。`adapters` は `application.dto` と `application` を経由してやり取りする。
- `infrastructure` から `application`（ユースケース）への依存は役割制約の違反となり `CA125` が出る。`infrastructure` は `application.ports` の契約を実装し、必要に応じて `domain` と `application.dto` の型を使う。
- `bootstrap` から `domain` への直接依存は、レイヤ制約 (`STRICT_DEPENDENCIES`) は通るが `ROLE_DEPENDENCIES` で除外されているため `CA125` が出る。組み立ては `application` 以下の公開契約と具象実装に対して行う。

定数の定義は [STRICT_DEPENDENCIES](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L26-L34) と [ROLE_DEPENDENCIES](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L35-L53) を参照する。

## 型注釈限定の束縛と TYPE_CHECKING

`strict` では、`adapters` や `infrastructure` が `application`（ユースケース）からシンボルを import した場合、[strict_python.py の `_application_import`](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/strict_python.py#L267-L282) がその束縛名を `annotation_only` に登録する。これにより、`adapters` 内でユースケースのシンボルを型注釈に使うことは許される一方、実行時の値として直接参照・呼び出しする用途は制限される（`strict` の構文規則の詳細は [strict の Python 宣言と制約](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) を参照）。

また、パーサは `ast.walk(tree)` でモジュール内のすべての `ast.Import` と `ast.ImportFrom` を収集する（[adapters/python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/python.py#L46-L56)）。そのため、`if TYPE_CHECKING:` ブロック内に書いた import であっても、レイヤ制約・役割制約・外部依存ルールの例外にはならない。さらに `strict` では `TYPE_CHECKING` 自体が `STRICT_STDLIB_IMPORTS` に含まれていないため、型注釈専用の依存であっても正規のレイヤ・役割ルールに従って配置する必要がある。

## 直接定義・再エクスポート・循環・動的ロード

### 公開シンボルの定義元と解決済みモジュール辺

CleanArch Spec は 1 つの `import` 文を次の 2 つの観点で評価する（[application/check.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/application/check.py#L77-L129)）。

1. **解決済みモジュール辺 (`_resolve`)**: 相対 import を絶対パスへ展開した `base` とメンバー名 `ref.member` から、`base.member` がソース一覧に存在するモジュールであれば `base.member` を、そうでなければ `base` を依存先モジュール `target` として解決する。この `module.name -> target` の有向辺がレイヤ検査 (`CA101`)、役割検査 (`CA125`)、循環検査 (`CA106`) の入力になる。存在しないローカルモジュールやパッケージ外への相対 import、ルートからの `*` import は `CA103` になる。
2. **許可される公開シンボルの定義元 (`_strict_local_import`)**: `strict` では `base` がパッケージ (`__init__.py`) であることや `ref.member is None` のモジュール import を禁止し、`ref.member` が `base` モジュール自身の `exports`（直接定義された公開シンボル）に含まれることを要求する。別モジュールから再エクスポートされた名前や非公開名を import すると `CA105` が出る。

### 循環依存 (`CA106`)

`strict` では、プロジェクト内の解決済みモジュール辺から構成した有向グラフに対して [application/graph.py の `cyclic_components`](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/application/graph.py#L6-L55) で強連結成分を抽出する。2 つ以上のモジュールから成る閉路、または自己ループを検出すると `CA106` を報告する。

### 動的ロード (`CA104`)

`imports` プロファイルでは、AST 上のエイリアスを追跡し、`builtins.__import__`、`importlib.__import__`、`importlib.import_module` の参照、および `from builtins import *` / `from importlib import *` を `CA104` で拒否する（[DYNAMIC_IMPORTS](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/python.py#L8-L15)）。同じ検査で `<pkg>.<layer>` への属性アクセスも静的 import 辺として補完する。`strict` プロファイルではそもそも `importlib` や `builtins` が外部許可リストに含まれず、`from module import name` 形式以外も拒否されるため、動的ロードは遮断される。

## 標準ライブラリと第三者パッケージの許可条件

### `imports` プロファイルの外部依存

`imports` では、`adapters`・`infrastructure`・`bootstrap` は任意の外部パッケージを import できる。一方、コア層（`domain` と `application`）で許可されるのは次のいずれかに限られ、それ以外は `CA102` になる（[Policy.allows_external](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L254-L261)）。

- [CORE_STDLIB](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L166-L194) に含まれる純粋な標準ライブラリ（`dataclasses`, `datetime`, `decimal`, `enum`, `typing`, `uuid` など）
- CLI の `--allow-external` や `pyproject.toml` で明示的に許可したパッケージ（`domain_external` は `domain` と `application`、`application_external` は `application` で有効）

### `strict` プロファイルの外部依存

`strict` では `allow-external` による個別追加は使わず、[Policy.permits_external_symbol](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L230-L247) がコード上の固定許可リストでシンボル単位に判定する。違反時は `domain` で `CA120`、それ以外の役割で `CA116` が出る。

| 役割 | 許可される標準ライブラリ | 第三者パッケージ・専用 API |
| --- | --- | --- |
| `domain` | [STRICT_DOMAIN_IMPORTS](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L54-L59)（`__future__.annotations`, `dataclass`, `StrEnum`, `Literal`, `Self`, `final`） | [FORMAL_API](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L60-L73) と [PROOF_API](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L74-L77) のマーカーのみ |
| `application.dto` | `STRICT_DOMAIN_IMPORTS` | 不可 |
| `application.ports` / `application` | [STRICT_APPLICATION_IMPORTS](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L78-L109)（`collections.abc`, `Decimal`, `reduce`, `Protocol`, `TypeAlias`, `overload` 等を追加） | 不可 |
| `adapters` | [STRICT_STDLIB_IMPORTS](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L116-L128)（`STRICT_BOUNDARY_IMPORTS` に加え、`argparse` の `ArgumentParser` / `Namespace`、`json`、`pathlib` の `Pure*Path`、`re` の一部） | 不可 |
| `infrastructure` | [STRICT_BOUNDARY_IMPORTS](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L110-L115) と [INFRASTRUCTURE_STDLIB_ROOTS](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/domain/policy.py#L129-L165) 配下の公開シンボル（`sqlite3`, `contextlib`, `os`, `pathlib`, `http` 等） | 公開モジュール経路の公開シンボルすべて（先頭 `_` を含まないもの） |
| `bootstrap` | `STRICT_BOUNDARY_IMPORTS` | 不可 |

たとえば、`adapters` での `from argparse import ArgumentParser` は通るが、同じ場所に `from sqlite3 import connect` を書くと `CA116` になる。`sqlite3` や第三者 SDK の利用は `infrastructure` に閉じ込め、`application.ports` で定義した `Protocol` を実装する形で内側へ接続する。

## 失敗の読み方と修正例

代表的な診断コードの解釈と修正方針を以下に示す。全コードの詳細は [診断コードの完全な索引](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) を参照する。

### `CA101`: レイヤ依存の違反

```text
app/adapters/cli.py:3:1: CA101 app.adapters.cli (adapters) imports app.domain.task (domain). Move the contract inward and wire the implementation in bootstrap.
```

`strict` では `adapters` から `domain` を直接 import できない。必要なデータ構造を `application.dto` に定義し、`adapters` は `application.dto` と `application` のみを参照する。

### `CA125`: 役割依存の違反

```text
app/infrastructure/sqlite_repo.py:4:1: CA125 infrastructure cannot depend on application. Keep types and effects in their declared roles.
```

`infrastructure` が `application`（ユースケース）を直接 import している。依存先を `application.ports` の `Protocol` や `application.dto` に置き換え、ユースケースとの接続は `bootstrap` で行う。

### `CA105`: 再エクスポートまたはパッケージからの import

```text
app/application/create_task.py:2:1: CA105 app.domain.models must define public symbol 'Task' directly.
```

`app.domain.models` が別モジュールから import して再エクスポートした `Task` を参照している。`Task` を実際に定義しているモジュール（例: `from app.domain.task import Task`）から直接 import する。

### `CA106`: 循環依存

```text
app/application/a.py:1:1: CA106 Import cycle involving app.application.a, app.application.b.
```

`app.application.a` と `app.application.b` が相互に import している。共通の型を `application.dto` や `domain` に切り出すか、依存方向を一方向に整理して閉路を解消する。

## 検査の適用範囲と関連ページ

この検査が保証するのは、対象ソースツリーの静的宣言と解決可能な import グラフの整合性である。許可した外部シンボルの実行時挙動、ライブラリ内部の副作用、業務ルールの正しさは対象外であり、テストや形式検証と組み合わせて確認する。

- [strict の Python 宣言と制約](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) — `strict` で許可される構文、型注釈、束縛ルール
- [ドメインの Python 部分言語](https://github.com/watanko/cleanarch-spec/wiki/Domain-Language) — `domain` 層で使える言語機能とマーカー
- [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration) — `--profile` や `allow-external` の設定方法
- [診断コードの完全な索引](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) — `CA001`〜`CA125` を含む全診断コードの一覧
