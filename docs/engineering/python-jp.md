# Python の設計とレビュー

English: [English](python.md)

## 1. 判定の前に外部データを検証する

CLI・GUI 入力、環境、packwiz TOML、保存済み Modrinth JSON、ポリシー、API 応答、JAR・ZIP メタデータ、プロセス結果を外部データとして扱う。[json_guard.py](../../src/minecraft_pack/json_guard.py)、[data.py](../../src/minecraft_pack/data.py)、各責務モジュールのパーサーを再利用する。未検証値は object とし、構造、キー、要素の型、値域、関連制約を検証してから型付きレコードを構築する。意図的な既定値を保ち、欠落、不正、未知を区別する。整数フィールドでは bool を拒否する。cast、型注釈、NewType は実行時検証ではない。cast は検証済みの境界に限定し、Any や広域 ignore で診断を隠さない。

同じ文字列でも project ID、version ID、メタデータ名、ファイルパス、バージョン述語を区別する。閉じた選択肢には Literal/Enum、キーが既知のマッピングには TypedDict、検証済みの値には frozen dataclass または NamedTuple、操作ごとに必要なデータが異なる場合は Union を使う。網羅的な分岐には必要に応じ assert_never を使う。数行を省くためだけに既存の簡潔な関数をクラス化しない。dict/list を持つ frozen dataclass（Metadata、Snapshot、FabricMod など）は深い不変性を保証しない。判定への共有入力を変更せず、型を狭めるだけのためにシリアライズ形式を変えない。

## 2. コマンドと検証で一つの契約を使う

[settings.py](../../src/minecraft_pack/settings.py) が共有オプションとポリシー、cli.py と validate_cli.py が入口、manager.py が実 CLI 境界を担当する。gui.py は保護された CLI に委譲する。環境既定値より明示的な CLI 指定を優先すること、ロケール・パスの動作、文書化されたコマンド名、引数個数・識別子の意味、list/validate の機械可読結果、終了コードの意味を守る。検証、export、すべての変更操作には対象 Java が必須であり、list/help には不要である。パックの対象 Java を Python やツール実行時のバージョンと混同しない。任意の条件付き pin（version ID を条件に指定 project ID の pin を要求）を維持し、ポリシーは索引化されたパックの外に置き、GUI・CLI・オフライン検証で同じ対象・ポリシーを渡す。

[versions.py](../../src/minecraft_pack/versions.py) が配布物の同一性・由来と schema 3 のスナップショット、[fabric_version.py](../../src/minecraft_pack/fabric_version.py) が述語の意味、[fabric_deps.py](../../src/minecraft_pack/fabric_deps.py) が依存・side 解決、[validate.py](../../src/minecraft_pack/validate.py) がソース・アーカイブの整合性を担当する。厳密な Minecraft・Fabric 対応を守り、合格させるため acceptable-game-versions を広げない。Modrinth のみのメタデータと project/version/artifact/hash の一致、client/server 別の依存解決、nested JAR の選択、必須依存・競合、既存の任意依存の扱いを維持する。アーカイブ・ダウンロードの読み取り上限を保つ。索引・メタデータ・アーカイブのパス、ファイル種別、ハッシュ、side、重複拒否、manifest と overrides を検証する。受理形式、スキーマ、制約、順序の変更には明示的な互換性判断と試験が必要。オフライン検証中に不整合なスナップショットを黙って再生成しない。

## 3. 判定と副作用を分離し、検証済みデータだけを公開する

操作と検証結果を明示する。packwiz_arguments、バージョン比較、依存判定、ConditionalPin の検査といった純粋な処理を維持し、判定ロジックでは環境や外部サービスを直接参照せず、検証済み入力を渡す。ファイル読み取りが不可欠な validator もある。判定箇所を重複させず試験性が改善する場合に読み込みと純粋な比較を分ける。[transaction.py](../../src/minecraft_pack/transaction.py) の既存 Runner、Fetcher、FabricFetcher は合成試験に使える。別の副作用フレームワークを作らず既存の境界を活用する。

トランザクションの契約と順序を維持する。
- manager.py の既存の共有 reader・排他 writer ロックと作業ディレクトリ制約を守る。list/validate はパック内容に対して読み取り専用、export を含むすべての変更は transact 経由とする。
- 隣接する一時作業領域で staging し、原本と該当する更新・再インストール時の side・pin 維持を守る。隔離 packwiz 設定と明示的な引数列は副作用境界の一部とする。
- メタデータを refresh し、検証済みの由来・スナップショットを構築し、ソース検証、export、アーカイブと検証済みソースが変わっていないことの確認を行う。これらを公開より先に置き、交換前に原本のスナップショットが変わっていないことを確認する。
- 既存の原子的ディレクトリ公開で確定する。部分コピー、原本の直接変更へのフォールバック、未検証データ公開は禁止。失敗時の後始末、ロック範囲、公開前の失敗時に原本・外部編集を保つ性質を維持する。原子的交換だけでクラッシュ耐久性や協調しない外部 writer からの完全保護を主張しない。

ネットワーク取得はオンライン staging に限定する。オフライン validator は与えられたソース、ポリシー、スナップショット、アーカイブを読み取り、取得・変更しない。GUI に互換性方針を複製せず、引数を転送し保護された CLI を起動して結果を表示する。ビジー・選択・失敗時動作、en/ja カタログのキー・プレースホルダーの一致を保つ。

## 4. レビューと回帰試験の証拠

| 変更する責務 | 確認・拡張する既存試験 |
| --- | --- |
| CLI オプション、ID、パス選択、ロック、Java・ポリシー | tests/test_cli.py |
| Fabric のバージョン述語、依存制約、nested 選択、side、JAR 上限 | tests/test_fabric.py |
| トランザクション、由来、スナップショット、pin、ソース・アーカイブ、不正・失敗・並行変更 | tests/test_transaction.py |
| 共通ロケール動作、メッセージのプレースホルダー | tests/test_i18n.py |
| GTK の経路、非同期コールバック失敗、対象・ポリシー転送、ロケール | tests/test_gui.py（Xvfb） |

tests/fixtures/minecraft_pack_fixture.py、一時的な合成パック、注入 runner/fetcher を用いる。正常・拒否入力（欠落・型違い、重複・不正な関係）、client/server の区別、公開前失敗、外部編集、交換失敗時に原本が保持されることを試験する。共有ロジックの変更ではオンライン公開・オフライン受理の両契約を確認する。該当する場合は想定外の書き込み・通信がないこととリファクタリング前後の出力一致を試験する。既存試験と追加提案を分け、実パックを更新しない。

Ruff の `py312`、`E/F/I/ANN/UP/B` と [採用した S 規則](ci-jp.md) を維持する。`E501` の除外と GTK の例外（gui.py の `ANN/E402`、test_gui.py の `ANN`）を保つ。GTK の両ファイルも Ruff で検査する。Pyright は Python 3.12 の strict とし、ヘッドレスのソース・試験・fixture の明示的な include を維持する。新しいファイルを該当する型検査・パッケージ・lint・試験の入力に加える。対象外を広げたりエラーを抑制したりせず、Ruff ANN だけで型正当性が証明されると主張しない。GTK の動的連携は狭い境界に置き、GTK に依存しない新規ロジックを strict の対象とする。パッケージ構成は [Nix の指針](nix-jp.md) を参照する。
