# 組み込み・import の許可リスト

CleanArch Gate の `strict` プロファイルと `layered` テストプロファイルは、本番コードとテストコードで使用できる標準ライブラリ、外部パッケージ、組み込み名、純粋呼び出しを役割別に制限する。本ページでは、許可リストの完全な集合、公開シンボルと識別子の判定規則、設定オプションの仕様、違反時の読み解き方をまとめる。

関連する仕様は [Strict-Python](https://github.com/watanko/cleanarch-gate/wiki/Strict-Python)、[Domain-Language](https://github.com/watanko/cleanarch-gate/wiki/Domain-Language)、[Layered-Tests](https://github.com/watanko/cleanarch-gate/wiki/Layered-Tests)、[CLI-and-Configuration](https://github.com/watanko/cleanarch-gate/wiki/CLI-and-Configuration)、[Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics) を参照する。

## 本番コードの import 許可リスト

`strict` プロファイルでは、[semgrep.yml](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/semgrep.yml) により `import module` と `from module import *` が禁止され、`from module import name` の明示形式のみが受理される。役割ごとの許可集合は [policy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/policy.py#L51-L133) に定義されている。

### 役割別の標準ライブラリ集合

`STRICT_DOMAIN_IMPORTS` は `domain` と `application.dto` に適用される。`STRICT_APPLICATION_IMPORTS` は `application.ports` と `application`（ユースケース）に適用される。`adapters`、`infrastructure`、`bootstrap` は共通の境界集合（`STRICT_BOUNDARY_IMPORTS`）を基礎とし、`adapters` にのみ追加の標準ライブラリが許可される。

| 役割 | 対象モジュール | 許可シンボル |
| --- | --- | --- |
| `domain`, `application.dto` (`STRICT_DOMAIN_IMPORTS`) | `__future__` | `annotations` |
| | `dataclasses` | `dataclass` |
| | `enum` | `StrEnum` |
| | `typing` | `Literal`, `Self`, `final` |
| `application.ports`, `application` (`STRICT_APPLICATION_IMPORTS`) | `__future__` | `annotations` |
| | `collections.abc` | `Awaitable`, `Callable`, `Collection`, `Iterable`, `Iterator`, `Mapping`, `Sequence` |
| | `dataclasses` | `dataclass`, `replace` |
| | `decimal` | `Decimal`, `ROUND_HALF_EVEN`, `ROUND_HALF_UP` |
| | `enum` | `StrEnum` |
| | `functools` | `reduce` |
| | `typing` | `Final`, `Literal`, `Never`, `Protocol`, `Self`, `TypeAlias`, `TypeGuard`, `final`, `overload` |
| `adapters` | `__future__` | `annotations` |
| | `collections.abc` | `Awaitable`, `Callable`, `Collection`, `Iterable`, `Iterator`, `Mapping`, `Sequence` |
| | `dataclasses` | `dataclass`, `replace` |
| | `typing` | `Final`, `Literal`, `Never`, `Protocol`, `Self`, `TypeAlias`, `TypeGuard`, `final`, `overload` |
| | `argparse` | `ArgumentParser`, `Namespace` |
| | `json` | `JSONDecodeError`, `dumps`, `loads` |
| | `pathlib` | `PurePath`, `PurePosixPath`, `PureWindowsPath` |
| | `re` | `Match`, `Pattern`, `fullmatch` |
| `infrastructure`, `bootstrap`（境界共通） | `__future__` | `annotations` |
| | `collections.abc` | `Awaitable`, `Callable`, `Collection`, `Iterable`, `Iterator`, `Mapping`, `Sequence` |
| | `dataclasses` | `dataclass`, `replace` |
| | `typing` | `Final`, `Literal`, `Never`, `Protocol`, `Self`, `TypeAlias`, `TypeGuard`, `final`, `overload` |

`TYPE_CHECKING` は `STRICT_DOMAIN_IMPORTS`、`STRICT_APPLICATION_IMPORTS`、境界共通集合のいずれにも含まれない。そのため `strict` プロファイルの本番コードで `from typing import TYPE_CHECKING` を記述すると拒否される。`adapters` で許可される `pathlib` のシンボルは純粋パス型（`PurePath`, `PurePosixPath`, `PureWindowsPath`）に限られ、ファイルシステム操作を伴う `Path` は `infrastructure` の責務となる。

### ドメインのフレームワークマーカー

`domain` 役割に限り、状態機械モデルと記号証明のマーカーを CleanArch Gate 自身から import できる。定義は [policy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/policy.py#L57-L74) にある。

| モジュール | 許可シンボル |
| --- | --- |
| `cleanarch_gate.domain.formal` | `cover`, `initial`, `invariant`, `leads_to`, `machine`, `predicate`, `progress`, `terminal`, `transition` |
| `cleanarch_gate.domain.proof` | `contract`, `decision_table`, `equivalent`, `fold_contract`, `law` |

これら以外のシンボルや、`domain` 以外の役割からの import は許可されない。各マーカーの使い方は [State-Machines](https://github.com/watanko/cleanarch-gate/wiki/State-Machines) と [Symbolic-Proofs](https://github.com/watanko/cleanarch-gate/wiki/Symbolic-Proofs) を参照する。

### infrastructure の公開シンボル規則と INFRASTRUCTURE_STDLIB_ROOTS

`infrastructure` 役割では、境界共通の標準ライブラリに加えて、`Policy.permits_external_symbol`（[policy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/policy.py#L228-L249)）の公開シンボル規則を満たす外部モジュールと標準ライブラリを import できる。

1. モジュールパスの各ドット区切り要素とシンボル名のすべてが `_` で始まらないこと（非公開名の禁止）。
2. 対象が標準ライブラリである場合、ルートモジュール名が `INFRASTRUCTURE_STDLIB_ROOTS` に含まれること。サードパーティライブラリの場合は公開名であれば許可される。

`INFRASTRUCTURE_STDLIB_ROOTS` の全 42 モジュールは次の通りである（[policy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/policy.py#L134-L179)）。

```text
asyncio, bz2, concurrent, contextlib, csv, datetime, email, fcntl,
gzip, hashlib, hmac, http, io, ipaddress, json, logging, lzma,
multiprocessing, os, pathlib, platform, queue, random, secrets,
selectors, shlex, shutil, signal, socket, sqlite3, ssl, stat,
subprocess, tarfile, tempfile, threading, time, tomllib, urllib,
uuid, xml, zipfile
```

たとえば `from sqlite3 import connect` や `from pathlib import Path` は `infrastructure` で受理される。一方、`from sqlite3 import _connect` や `from pkg._internal import Client` は要素に `_` 始まりを含むため拒否される。

### 非 strict モードの標準ライブラリと allow-external

`strict` を使わない標準プロファイルでは、`domain` と `application` に対して `CORE_STDLIB`（全 25 モジュール）と設定項目 `allow-external` が適用される（[policy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/policy.py#L180-L208)、[policy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/domain/policy.py#L256-L263)）。

```text
__future__, abc, bisect, calendar, collections, copy, dataclasses,
datetime, decimal, enum, fractions, functools, graphlib, heapq,
itertools, math, numbers, operator, re, statistics, string, types,
typing, unicodedata, uuid
```

`pyproject.toml` の `[tool.cleanarch-gate.allow-external]` で `domain` または `application` にルートパッケージ名を追加すると、標準プロファイルでその外部パッケージが許可される。`application` には `domain` 向けの許可も引き継がれる。`strict` プロファイルではシンボル単位の `permits_external_symbol` が優先されるため、`allow-external` でコア層に外部依存を追加することはできない。

## 組み込み名とドメインの純粋呼び出し

`strict` プロファイルでは、本番コードで参照できる組み込み名が役割別に固定されている（[strict_python.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/strict_python.py#L27-L85)）。

### ドメインの PURE_CALLS と PURE_METHODS

`domain` の式と関数本体で呼び出せる組み込み関数とメソッドは [domain_dsl.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/domain_dsl.py#L6-L28) に定義されている。

| 集合名 | 全要素 |
| --- | --- |
| `SCALAR_TYPES` | `bool`, `bytes`, `int`, `str` |
| `PURE_CALLS` | `abs`, `all`, `any`, `bool`, `int`, `len`, `max`, `min`, `str`, `sum`, `tuple` |
| `PURE_METHODS` | `casefold`, `count`, `endswith`, `find`, `index`, `isalnum`, `isdigit`, `join`, `lower`, `removeprefix`, `removesuffix`, `replace`, `startswith`, `strip`, `upper` |

### 役割別の組み込み名（ROLE_BUILTINS）

境界層・ユースケース層の共通集合 `BOUNDARY_BUILTINS` は次の 40 個である。

```text
ArithmeticError, Exception, IndexError, KeyError, LookupError, OSError,
RuntimeError, StopIteration, TimeoutError, TypeError, ValueError,
abs, all, any, bool, bytes, dict, enumerate, filter, float, frozenset,
int, isinstance, iter, len, list, map, max, min, next, object, range,
reversed, round, set, sorted, str, sum, tuple, zip
```

役割ごとの完全な許可集合は次の表の通りである。

| 役割 | 許可される組み込み名 |
| --- | --- |
| `domain` | `PURE_CALLS` + `TypeError`, `ValueError`, `staticmethod` |
| `application.dto` | `SCALAR_TYPES` + `tuple` |
| `application.ports` | `SCALAR_TYPES` + `tuple` |
| `application` | `BOUNDARY_BUILTINS` + `classmethod`, `property`, `staticmethod` |
| `adapters` | `BOUNDARY_BUILTINS` + `classmethod`, `input`, `print`, `property`, `staticmethod` |
| `infrastructure` | `BOUNDARY_BUILTINS` + `classmethod`, `property`, `staticmethod` |
| `bootstrap` | `BOUNDARY_BUILTINS` + `SystemExit`, `__name__`, `classmethod`, `property`, `staticmethod` |

`eval`、`exec`、`open`、`getattr`、`setattr` などの動的・副作用系組み込み名は全役割で許可されない。`print` と `input` は `adapters` にのみ許可され、`SystemExit` と `__name__` は `bootstrap` にのみ許可される。

## テストコードの許可リストと test-allow-external

`test-profile = "layered"` では、テストスイートごとに許可される import と組み込み名が [test_policy.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/adapters/test_policy.py#L22-L114) で定義されている。

### 全スイート共通と外側スイートの import

| 適用スイート | モジュール | 許可シンボル |
| --- | --- | --- |
| 全スイート共通（`domain`, `application`, `adapters`, `infrastructure`, `bootstrap`, `contracts`, `verification`） | `__future__` | `annotations` |
| | `collections.abc` | `Callable`, `Iterable`, `Iterator`, `Mapping`, `Sequence` |
| | `dataclasses` | `dataclass`, `replace` |
| | `enum` | `StrEnum` |
| | `hypothesis` | `example`, `given`, `strategies` |
| | `hypothesis.stateful` | `Bundle`, `RuleBasedStateMachine`, `initialize`, `invariant`, `precondition`, `rule`, `run_state_machine_as_test` |
| | `typing` | `ClassVar`, `Literal`, `Protocol`, `final` |
| | `unittest` | `TestCase` |
| `verification` | `contextlib` | `closing` |
| | `sqlite3` | `connect` |
| | `typing` | `Any` |
| `adapters` | `contextlib` | `redirect_stderr`, `redirect_stdout` |
| | `io` | `StringIO` |
| `infrastructure` | `contextlib` | `closing` |
| | `pathlib` | `Path` |
| | `sqlite3` | `IntegrityError`, `OperationalError`, `connect` |
| | `tempfile` | `TemporaryDirectory` |
| `bootstrap` | `contextlib` | `closing` |
| | `pathlib` | `Path` |
| | `sqlite3` | `connect` |
| | `subprocess` | `run` |
| | `sys` | `executable` |
| | `tempfile` | `TemporaryDirectory` |

### テストの組み込み名（TEST_BUILTINS）

全 42 個の組み込み名がテストスイートで許可される。

```text
AssertionError, Exception, KeyError, NotImplementedError, OSError,
RuntimeError, StopIteration, TypeError, ValueError, ZeroDivisionError,
abs, all, any, bool, bytes, chr, dict, enumerate, filter, float,
frozenset, int, isinstance, issubclass, iter, len, list, map, max,
min, next, object, range, reversed, round, set, sorted, str, sum,
super, tuple, zip
```

### test-allow-external の設定規則

外側テスト層（`adapters`、`infrastructure`、`bootstrap`）でサードパーティライブラリのシンボルを使う場合、`pyproject.toml` に `test-allow-external` を指定する。検証ロジックは [project.py](https://github.com/watanko/cleanarch-gate/blob/784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8/src/cleanarch_gate/infrastructure/project.py#L112-L154) にある。

- 前提条件: `profile = "strict"` かつ `test-profile = "layered"` であること。
- 指定できるキー: `adapters`、`infrastructure`、`bootstrap` のみ（`domain`、`application`、`contracts`、`verification` は指定不可）。
- 値: `"module:Symbol"` 形式の完全修飾文字列の配列。
- 識別子と公開名の条件:
  - `module` の各ドット区切り要素と `Symbol` がすべて有効な Python 識別子であること。
  - どの要素も `_` で始まらないこと（非公開名は不可）。
  - `module` のルート名が対象パッケージ名、`tests`、`cleanarch_gate`、Python 標準ライブラリ（`sys.stdlib_module_names`）のいずれとも一致しないこと。

```toml
[tool.cleanarch-gate]
profile = "strict"
test-profile = "layered"

[tool.cleanarch-gate.test-allow-external]
adapters = ["httpx:Client"]
infrastructure = ["sqlalchemy:create_engine"]
bootstrap = ["httpx:Client"]
```

| 指定例 | 判定 | 理由 |
| --- | --- | --- |
| `"httpx:Client"` | 受理 | 完全修飾の公開サードパーティシンボル |
| `"sqlalchemy.orm:Session"` | 受理 | 全要素が公開 Python 識別子で標準ライブラリ外 |
| `"httpx"` | 拒否 | `:Symbol` が欠落し完全修飾でない |
| `"httpx:_Transport"` | 拒否 | シンボルが `_` 始まりの非公開名 |
| `"httpx._client:Client"` | 拒否 | モジュール経路に `_` 始まりの非公開名を含む |
| `"sqlite3:connect"` | 拒否 | ルートが標準ライブラリ |
| `"myapp.domain:Order"` | 拒否 | ルートが対象パッケージ自身 |
| `"123pkg:Client"` | 拒否 | Python 識別子でない |

## 診断エラーの読み解き方

許可リストに違反すると、対象コードの位置とともに診断コードが出力される。代表的な 2 つのケースを示す。

- `CA116`: `strict` プロファイルで許可されていない外部シンボルや標準ライブラリを import した場合に発生する。たとえば `domain` で `from typing import TYPE_CHECKING` や `from pathlib import Path` を書いた場合、対象ファイルがどの役割に属するかを確認し、その役割の許可リスト（`STRICT_DOMAIN_IMPORTS`、`STRICT_APPLICATION_IMPORTS`、または `infrastructure` の公開シンボル規則）に収まる形へ責務を移動する。
- `CA120`: `strict` プロファイルで役割に許可されていない組み込み名（`ROLE_BUILTINS` 外）や、ドメインの純粋呼び出し（`PURE_CALLS` / `PURE_METHODS`）に反する呼び出しを行った場合に発生する。たとえば `domain` で `print(...)` や `list(...)` を呼ぶと違反になる。副作用は `adapters` や `infrastructure` に分離し、ドメイン内は `tuple` や `PURE_CALLS` の範囲で記述する。

診断コードの完全な一覧は [Diagnostics](https://github.com/watanko/cleanarch-gate/wiki/Diagnostics) を参照する。

## 適用範囲

本ページの許可リストは CleanArch Gate v0.8.0（コミット `784e3e39c0acb9f0b0d8d6ecc032087555ac5ae8`）の静的検査に適用される。本番コードの役割判定とレイヤ依存グラフの全体像は [Architecture](https://github.com/watanko/cleanarch-gate/wiki/Architecture) を参照し、テスト構成と契約テストの規約は [Layered-Tests](https://github.com/watanko/cleanarch-gate/wiki/Layered-Tests) を参照する。

[Home](https://github.com/watanko/cleanarch-gate/wiki/Home) に戻る。
