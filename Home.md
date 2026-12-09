# CleanArch Spec v0.9.0 仕様ガイド

CleanArch Spec v0.9.0（コミット [`3b754619`](https://github.com/watanko/cleanarch-spec/tree/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f)）の日本語仕様ガイドである。Python プロジェクトのアーキテクチャ境界、ドメイン記述、形式検証、テスト契約、マイグレーション互換性までを用途別に案内する。

初めて使う場合は [Quickstart](https://github.com/watanko/cleanarch-spec/wiki/Quickstart) から進める。個別のコマンド、制約、検証手順、診断コードの詳細は該当する仕様ページを参照する。

## 導入と基本操作

| やりたいこと | 参照ページ | 内容 |
| --- | --- | --- |
| 導入から最初の検証、CI 組み込みまで進める | [導入、利用と CI](https://github.com/watanko/cleanarch-spec/wiki/Quickstart) | 最短の利用手順と運用への組み込み方 |
| サブコマンド、フラグ、設定ファイルを確認する | [CLI と設定のリファレンス](https://github.com/watanko/cleanarch-spec/wiki/CLI-and-Configuration) | CLI オプションと設定項目の仕様 |
| 検証設定を `verification.toml` で記述する | [verification.toml 全仕様](https://github.com/watanko/cleanarch-spec/wiki/Verification-Manifest) | 検証マニフェストの構造と各セクションの定義 |

## 構造と Python 記述の制約

レイヤ間の依存ルールや、静的検査で受理・拒否される Python 構文の範囲を確認するときに使う。

| やりたいこと | 参照ページ | 内容 |
| --- | --- | --- |
| レイヤの役割、依存グラフ、import 規約を確認する | [役割、依存グラフと import](https://github.com/watanko/cleanarch-spec/wiki/Architecture) | 許可・禁止される依存方向とモジュール配置 |
| strict モードの型・宣言ルールを確認する | [strict の Python 宣言と制約](https://github.com/watanko/cleanarch-spec/wiki/Strict-Python) | strict 対象コードで要求される宣言と制約 |
| ドメイン層で使える Python 部分言語を確認する | [ドメインの Python 部分言語](https://github.com/watanko/cleanarch-spec/wiki/Domain-Language) | ドメインロジックで認識・拒否される構文と表現 |
| 許可される組み込み・import の一覧を確認する | [組み込み・import の許可リスト](https://github.com/watanko/cleanarch-spec/wiki/Allow-Lists) | 静的検査で許可される組み込み・import の一覧 |

## 形式検証とモデル検査

状態遷移、論理式、構造制約をツールで検査し、実装との整合性を確かめるときに使う。

| やりたいこと | 参照ページ | 内容 |
| --- | --- | --- |
| 有限状態機械の定義と TLC によるモデル検査を行う | [有限状態機械と TLC](https://github.com/watanko/cleanarch-spec/wiki/State-Machines) | 状態遷移モデルの記述と TLC 検証の扱い |
| Z3 で関数・決定表・畳み込みの性質を検証する | [Z3 の関数・決定表・畳み込み検証](https://github.com/watanko/cleanarch-spec/wiki/Symbolic-Proofs) | 記号実行・SMT 検証の対象と反例の読み方 |
| Alloy モデルと実装の適合性を検査する | [Alloy と実装の適合検査](https://github.com/watanko/cleanarch-spec/wiki/Alloy-and-Conformance) | Alloy 仕様と実装の対応付けと検査手順 |

## テスト・永続化・副作用の検証

テスト層の分離、変異テスト、トランザクション境界、SQLite マイグレーションの互換性を扱う。

| やりたいこと | 参照ページ | 内容 |
| --- | --- | --- |
| レイヤ別のテスト構成と再利用可能な契約テストを書く | [レイヤ別のテストと再利用する契約](https://github.com/watanko/cleanarch-spec/wiki/Layered-Tests) | 各レイヤのテスト責務と契約テストの再利用 |
| 変異テストを実行し結果を解釈する | [変異テストと結果の解釈](https://github.com/watanko/cleanarch-spec/wiki/Mutation-Testing) | ミュータントの分類と生き残りへの対処 |
| 副作用の隔離とトランザクション境界を検証する | [副作用とトランザクションの検証](https://github.com/watanko/cleanarch-spec/wiki/Transactions) | 副作用の扱いとトランザクション整合性の確認 |
| SQLite マイグレーションと旧版互換性を検証する | [SQLite マイグレーションと旧版互換](https://github.com/watanko/cleanarch-spec/wiki/Migrations) | スキーマ変更の検証と旧バージョン互換ルール |

## 失敗と診断コードの解釈

実行時にエラーや警告が出た場合は、出力に含まれる診断コードを [診断コードの完全な索引](https://github.com/watanko/cleanarch-spec/wiki/Diagnostics) で引く。各コードの発生条件、拒否されるコードの特徴、修正の方向性を確認できる。

また、検証実行時に出力されるレポートや生成ファイルの構造・仕様を確認する場合は [レポートと生成ファイルの仕様](https://github.com/watanko/cleanarch-spec/wiki/Reports-and-Artifacts) を参照する。

## 対象バージョンと一次ソース

- 対象バージョン: CleanArch Spec `v0.9.0`
- 基準コミット: [`watanko/cleanarch-spec@3b754619`](https://github.com/watanko/cleanarch-spec/tree/3b75461e0e9ba72c43b639b4205f95c5ae0ecb6f)

仕様の細部や実装上の挙動を確認する際は、上記コミットのソースコードを一次情報として参照する。
