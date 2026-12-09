# 診断コードの完全な索引

CleanArch Spec の独自検査が出力するすべての診断コード（`CA001`〜`CA181`）を、1コード1行で列挙する。未割り当て番号は省略する。

コマンドの実行方法と設定の詳細は [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration)、導入手順は [導入、利用と CI](https://github.com/watanko/cleanarch-spec/wiki/Quickstart) を参照する。

## 終了コードと出力の読み方

CleanArch Spec は検査結果に応じて次の終了コードを返す。

| 終了コード | 意味 |
| --- | --- |
| `0` | 検査成功 |
| `1` | 構成・構文・アーキテクチャ・形式検証・テスト・検証マニフェストの違反 |
| `2` | CLI 引数または設定ファイル（`pyproject.toml` や `verification.toml` 読み込み時の TOML 構文・スキーマ・未知キーによる `ConfigError` を含む）のエラー |

診断は原則として `<パス>:<行>:<列>: <コード> <メッセージ>` の形式で出力される。たとえば依存方向の違反は次のように表示される。

```text
src/myapp/domain/order.py:3:1: CA101 myapp.domain.order (domain) imports myapp.adapters.db (adapters). Move the contract inward and wire the implementation in bootstrap.
```

この例では、`src/myapp/domain/order.py` の 3 行目 1 列目で `CA101` が発生している。`domain` 層のモジュールが外側の `adapters` 層を import しているため、契約を内側のポートに移し、実装の接続を `bootstrap` へ移動して解消する。TLC や Z3、Alloy の実行時診断では、反例のトレースやモデルが続けて出力される。

## 構成と構文（CA001–CA002）

ソースツリーの棚卸し、ファイル読み込み、パッケージ初期化子、Python 構文に関する診断である。実装は [python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/python.py)、[project.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/project.py)、[cli.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/bootstrap/cli.py) にある。

| コード | 違反内容 | 直し方 | 関連ページ |
| --- | --- | --- | --- |
| `CA001` | ソース配置・ファイル形式の違反、読み取り失敗、またはパッケージ初期化子（`__init__.py`）への import や定義の記述 | ソースルート配下の配置と読み取り権限を整え、パッケージ初期化子を空または docstring のみにして定義を各レイヤへ移す | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |
| `CA002` | Python ソースの構文エラー（`SyntaxError` など） | 該当行・列の構文誤りを修正し、Python として解析可能なコードにする | [Quickstart](https://github.com/watanko/cleanarch-spec/wiki/Quickstart) |

## 依存グラフと import（CA101–CA106）

レイヤ間の依存方向、外部パッケージの許可、import 解決と循環に関する診断である。実装は [check.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/application/check.py) と [python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/python.py) にある。

| コード | 違反内容 | 直し方 | 関連ページ |
| --- | --- | --- | --- |
| `CA101` | 内側のレイヤから外側のレイヤへの依存方向違反 | 契約（Protocol）を内側へ移し、具象実装の配線は `bootstrap` で行う | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |
| `CA102` | strict 無効時における未承認の外部パッケージ import | 依存をアダプタの裏に隠すか、`pyproject.toml` で対象パッケージを承認する | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |
| `CA103` | プロジェクトパッケージ外へ出る相対 import、または解決できない import | プロジェクト内の正しいモジュールパスへ書き換える | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |
| `CA104` | `importlib` などの動的ローダーによる import グラフの迂回 | 動的読み込みをやめ、静的な import 文に置き換える | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |
| `CA105` | strict モードでのプロジェクト内ローカル import の直接定義規則違反 | 再エクスポート経由ではなく、シンボルが定義されているモジュールから直接 import する | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |
| `CA106` | モジュール間の import 循環 | 共有する型や契約を独立した内側モジュールへ切り出し、依存を有向非巡回グラフにする | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |

## strict Python の宣言と制約（CA107–CA119）

strict モードで本番コードの構造、型、可視性、境界を制限する診断である。実装は [strict_python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/strict_python.py) にある。

| コード | 違反内容 | 直し方 | 関連ページ |
| --- | --- | --- | --- |
| `CA107` | 複数のパッケージ初期化子、非活性でない `__init__.py`、または `.pyi` スタブ分離 | 単一の非活性 `__init__.py` だけを残し、型と実装を `.py` ファイルにまとめる | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA108` | `import module` 形式、ワイルドカード、プロジェクト内別名、予約名や重複束縛、関数内 import | モジュール直下で `from module import name` を明示し、別名や予約名の上書きを避ける | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA109` | `from __future__ import annotations` の欠落、モジュール直下の重複束縛・実行文・非定数代入 | 先頭に `from __future__ import annotations` を置き、モジュール直下は宣言と型付き不変 `UPPER_CASE` 定数のみにする | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA110` | ポートの `typing.Protocol` 違反、具象クラスの `@final` 欠落、コアレコードの frozen/slotted dataclass 違反、継承やネストクラス | ポートは無装飾の `typing.Protocol`、具象クラスは `@final`、コアレコードは `@final` の frozen かつ slotted な dataclass としてモジュール直下に宣言する | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA111` | クラス内の重複宣言、ロール外のメンバー、ロール別のフィールド可視性違反、可変な既定値 | ドメインや DTO のフィールドは公開、ユースケースの依存ポート・設定フィールドは非公開（関連: `CA119`）にするなどロールごとの可視性規則に従い、型付きメンバーを重複なく宣言し、既定値には不変リテラルのみを使う | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA112` | メソッドを持たないポート、または非公開・`...` 本体でないポートメソッド | 各ポートに 1 つ以上の公開メソッドを型付きで宣言し、本体を `...` にする | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA113` | `global`/`nonlocal`、インタプリタ内部属性へのアクセス、import・宣言済みシンボルの書き換え、許可外の組み込み関数 | 状態を引数で明示的に渡し、公開インタフェースと役割ごとの許可組み込み関数のみを使う | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA114` | 未承認デコレータ、許可外のダンダーメソッド、コアレコードの `__init__`、`__post_init__` 形式違反、レシーバーや可変長引数、可変既定値 | 明示的な関数と承認済みデコレータを使い、不変条件は `__post_init__(self) -> None`、既定値は不変リテラルにする | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA115` | 引数・戻り値の型注釈欠落、非宣言的な型式、ネスト関数や `lambda` | すべての引数と戻り値に宣言的な型注釈を付け、呼び出し可能オブジェクトはモジュールまたはクラス直下の名前付き関数にする | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA116` | ドメイン以外のレイヤにおけるポリシー外の標準ライブラリ・外部シンボル import | 当該ロールのポリシーで許可されたシンボルを使うか、外側のアダプタへ処理を移す | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA117` | 本番ソース内のコメントやツールディレクティブ（`# noqa`、`# type: ignore` など） | 説明は docstring に書き、ディレクティブを削除してコード側で規則を満たす | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA118` | ユースケースの直接構築または直接参照 | アプリケーション操作は `bootstrap` で配線した引数経由で受け取る | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA119` | ユースケースの公開フィールド、境界への DTO 以外の露出、オブジェクト境界を越えた非公開属性アクセス | ユースケースの注入ポートと不変オプションは非公開フィールドに置き、境界は不変値とアプリケーション DTO のみを公開する | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |

## ドメイン部分言語・役割・境界（CA120–CA122、CA124–CA128、CA130）

ドメイン層の純粋性、部分言語、役割間の依存と状態変更を検査する診断である。実装は [strict_python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/strict_python.py)、[domain_dsl.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/domain_dsl.py)、[check.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/application/check.py) にある。

| コード | 違反内容 | 直し方 | 関連ページ |
| --- | --- | --- | --- |
| `CA120` | ドメイン層での `import module` 形式、またはポリシー外の標準ライブラリ・外部シンボル import | ドメインで許可されたシンボルのみを `from module import name` で import する | [Domain-Language](https://github.com/watanko/cleanarch-spec/wiki/Domain-Language) |
| `CA121` | フィールドを持たないドメイン・DTO レコード、または `StrEnum` のメンバー規則違反 | レコードに 1 つ以上の公開不変フィールドを宣言し、`StrEnum` には 1 つ以上の一意な `UPPER_CASE` 文字列リテラルを定義する | [Domain-Language](https://github.com/watanko/cleanarch-spec/wiki/Domain-Language) |
| `CA122` | ドメインや DTO の型注釈における可変コンテナなど許可外の型 | 不変スカラー、タプル、Union、`Literal`、または名前付きレコードを使う | [Domain-Language](https://github.com/watanko/cleanarch-spec/wiki/Domain-Language) |
| `CA124` | ドメイン操作における部分言語外の構文、非同期関数（`async`）、または空の操作本体 | 同期的な関数として、ドメイン部分言語で許可された明示的な文・式だけで記述する | [Domain-Language](https://github.com/watanko/cleanarch-spec/wiki/Domain-Language) |
| `CA125` | 役割（role）間で許可されていないモジュール依存 | 依存先の役割を見直し、許可された役割の契約やモジュールのみを参照する | [Architecture](https://github.com/watanko/cleanarch-spec/wiki/Architecture) |
| `CA126` | ポートのシグネチャにおける許可外の型 | ポートの引数と戻り値には不変値、ドメイン型、または DTO のみを使う | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA127` | `self` や `cls` の再束縛、またはメソッドのレシーバー以外での使用 | `self` と `cls` は元のメソッドレシーバーとしてのみ参照する | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA128` | 内層オブジェクトの属性や添字に対する書き換え | 既存オブジェクトを変更せず、新しい値を構築するか宣言済みポートを呼び出す | [Strict-Python](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) |
| `CA130` | ドメイン操作の直接・相互再帰、または汎用的な純粋メソッド名の使用 | 再帰を排除して非巡回な操作に分解し、ドメイン固有のメソッド名を付ける | [Domain-Language](https://github.com/watanko/cleanarch-spec/wiki/Domain-Language) |

## 有限状態機械と TLC（CA150–CA153）

`@machine` による有限状態機械の宣言と TLC モデル検査に関する診断である。実装は [formal_python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/formal_python.py)、[tla.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/application/tla.py)、[tlc.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/tlc.py)、[cli.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/bootstrap/cli.py) にある。

| コード | 違反内容 | 直し方 | 関連ページ |
| --- | --- | --- | --- |
| `CA150` | `@machine` の宣言エラー、クラス外への形式規則の配置、ドメイン内の `@machine` 未宣言、または TLA+ モデル生成エラー | 形式規則を `@machine` クラス内に正しく宣言し、必須条件を満たす有限モデルを定義する | [State-Machines](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) |
| `CA151` | TLC が不変条件や時相性質に対する反例を発見 | 出力された状態トレースを確認し、遷移条件・状態更新・性質のいずれかを修正する | [State-Machines](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) |
| `CA152` | 到達可能状態で一度も有効にならない遷移、一度も真にならない述語、または直積全体で自明に成立する述語 | 到達可能な遷移になるようガードを見直し、非自明で到達可能な述語を記述する | [State-Machines](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) |
| `CA153` | `@machine` クラスのコンストラクタによる直接構築 | 直接生成をやめ、宣言された初期化子または検証済みの遷移メソッド経由で生成する | [State-Machines](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) |

## 記号証明と Alloy（CA160–CA162）

Z3 による記号証明と Alloy による関係モデル検査に関する診断である。実装は [smt_python.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/smt_python.py)、[smt.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/smt.py)、[alloy.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/alloy.py)、[cli.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/bootstrap/cli.py) にある。

| コード | 違反内容 | 直し方 | 関連ページ |
| --- | --- | --- | --- |
| `CA160` | Z3 証明の宣言・コンパイルエラー、または設定で要求された証明ファミリの不足 | 証明対象の関数・決定表・畳み込みを仕様どおりに宣言し、不足している証明ファミリを追加する | [Symbolic-Proofs](https://github.com/watanko/cleanarch-spec/wiki/Symbolic-Proofs) |
| `CA161` | Z3 が反例を発見、または存在条件が不成立 | 出力された反例と説明を確認し、実装または証明条件の誤りを修正する | [Symbolic-Proofs](https://github.com/watanko/cleanarch-spec/wiki/Symbolic-Proofs) |
| `CA162` | Alloy の `check` 反例、スコープ内にインスタンスがない `run`、または同一スコープの充足可能な `run` を欠く `check` | `formal/` 配下のモデルで反例を解消し、各 `check` と同一スコープで充足可能な `run` を用意する | [Alloy-and-Conformance](https://github.com/watanko/cleanarch-spec/wiki/Alloy-and-Conformance) |

## テストと検証マニフェスト（CA170–CA171、CA180–CA181）

レイヤ別テストの構成・ポリシーと、`verification.toml` による検証マニフェストの診断である。実装は [test_project.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/test_project.py)、[test_policy.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/test_policy.py)、[verification.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/adapters/verification.py)、[verification_runtime.py](https://github.com/watanko/cleanarch-spec/blob/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f/src/cleanarch_spec/infrastructure/verification_runtime.py) にある。

| コード | 違反内容 | 直し方 | 関連ページ |
| --- | --- | --- | --- |
| `CA170` | テストディレクトリ構成・ファイル配置の違反 | レイヤ別テストのディレクトリ規則に合わせてテストファイルを配置する | [Layered-Tests](https://github.com/watanko/cleanarch-spec/wiki/Layered-Tests) |
| `CA171` | テストコードの構文エラー、`assert_*` 形式でないポート契約、コメント・ディレクティブ、またはテストポリシー違反 | ポート契約は `assert_*` 関数で宣言し、説明は docstring に書いてレイヤ別のテスト規則に従う | [Layered-Tests](https://github.com/watanko/cleanarch-spec/wiki/Layered-Tests) |
| `CA180` | 解析済み `verification.toml` 宣言の意味検査（ソース参照の整合性、副作用・トランザクション宣言など）の違反。なお読み込み時の TOML 構文エラー・スキーマ違反・未知キーは `ConfigError`（終了コード `2`）となり、`CA180` は出力されない | [verification.toml 全仕様](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest) に従い、マニフェストの宣言・ソース参照・副作用定義を修正する | [Verification-Manifest](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest) |
| `CA181` | `verification.toml` で定義された実行時検証フェーズ（トランザクション、マイグレーション、適合検査、変異テストなど）の失敗 | 失敗したフェーズのメッセージと出力を確認し、対象の実装・テスト・スキーマを修正する | [Verification-Manifest](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest) |

## 外部ツールとツール起動出力の分類

CleanArch Spec は独自の `CA*` 診断に加えて、外部の静的解析ツールやランタイムを呼び出す。これらの出力には `CA*` コードは付かず、ツール固有の形式または起動エラーとして表示される。

| 分類 | 対象 | 出力の特徴と対処 |
| --- | --- | --- |
| Ruff | コードスタイル・lint | Ruff 固有のルールコード（`F401`、`E501` など）で出力される。該当ルールの指摘に従ってコードを修正する |
| ty | 静的型検査 | ty 固有の型診断メッセージで出力される。型注釈や実装の型不整合を修正する |
| Semgrep | セキュリティ・パターン検査 | Semgrep のルール ID と一致箇所が出力される。危険なパターンや禁止された記述を除去する |
| ツール起動出力 | 実行ファイル未検出、Java/TLC/Alloy/Z3/unittest・Hypothesis 等の起動失敗、CLI・設定エラー（`ConfigError`） | `CA*` コードは付与されず、終了コード `2`（設定・CLI エラー）または各ツールの標準エラー出力として返る。依存ツールの導入状況と `pyproject.toml`・`verification.toml` を確認する |

実行時検証フェーズの個別仕様は [副作用とトランザクションの検証](https://github.com/watanko/cleanarch-spec/wiki/Transactions)、[SQLite マイグレーションと旧版互換](https://github.com/watanko/cleanarch-spec/wiki/Migrations)、[変異テストと結果の解釈](https://github.com/watanko/cleanarch-spec/wiki/Mutation-Testing)、全体の入口は [Home](https://github.com/watanko/cleanarch-spec/wiki/Home) を参照する。
