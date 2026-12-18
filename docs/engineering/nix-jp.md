# Nix の設計とレビュー

English: [English](nix.md)

## 1. 出力と依存関係を明示する

[flake.nix](../../flake.nix) は x86_64-linux と aarch64-linux を列挙し、lib.mkCli、mkGui、mkDefault、mkValidatedPack を公開する。シグネチャ、`packages.<system>.cli/gui/default`、formatter、devShells、checks を維持する。CLI・validator はヘッドレス、GUI は GTK4/PyGObject、ロケールリソース、デスクトップエントリーを担当し、統合パッケージはそれらを合成する。GUI は既存ラッパー経由で対応する配布済み CLI を呼ぶ。パッケージ・ビルド・実行時・試験の依存とソース fileset を明示する。新規ソース、ロケール、リソース、試験を利用箇所と Pyright の明示的な対象に含める。配布バージョンの情報を pyproject.toml と比較し、必要性がなければバージョン導出の変更は別差分とする。

数行の重複を共有するためだけにホスト方針、NixOS・Home Manager 設定、動的 imports、新規プリセットを追加しない。利用側が選ぶ pkgs、pack、kind、javaVersion、policy は明示し、独立に選べるものは独立させる。

## 2. オフライン検証の契約を維持する

lib.mkValidatedPack { pkgs, pack, kind ? "mod", javaVersion, policy ? null, name ? ... } を維持する。対象 Java は必須、policy は任意、validator の引数列は明示しエスケープする。同じ CLI 実装と検証規則を使い、利用側が選んだ正確な対象・ポリシーを渡す。この derivation は入力を検証して検証済み client.mrpack を出力にコピーする。評価・ビルド中に Modrinth の最新データを解決したり、パックを修復・更新したりしない。ビルドを利用者の HOME、GUI、packwiz 設定から独立させる。Nix ストア入力は不変のままとする。

既存 API には簡潔な関数引数を使う。本当に連動する値は一つの定義から導出し、現時点で一致していても独立した選択肢は分ける。将来、承認済みの Nix モジュールに構造化オプションが必要なら、lib.mkOption の型、enum、同構造の項目には attrsOf/submodule、オプション間制約には説明的な assertions を使う。現行 flake にモジュールシステムを強制しない。リファクタリング前後でヘッドレス・GUI 出力を含む評価結果、パス、省略可能引数の有無、並び順、依存 closure を比較する。

## 3. 検証

リポジトリルートの開発シェル（nix develop）で、関係する既存検査を選択できる。

```sh
ruff check --no-cache src tests
ruff format --check --no-cache src tests
pyright --project pyrightconfig.json --pythonpath "$(command -v python3)"
PYTHONPATH=src:tests:tests/fixtures python3 -m unittest -v test_cli test_i18n test_fabric test_transaction
nixfmt --check flake.nix
statix check .
deadnix --fail .
actionlint .github/workflows/*.yml
zizmor --offline .github
```

意図的な Nix 整形には nix fmt を使う。[flake.nix](../../flake.nix) は `checks.<system>.default`、validated-pack（合成オフライン fixture）、unit-tests、gui-test（GTK/Xvfb）、lint-python（Ruff と Pyright）、lint-nix、lint-workflows（shellcheck を使う actionlint、zizmor）を定義する。それぞれを維持し、default パッケージ単体を全体ゲートとみなさない。

```sh
nix flake check --no-update-lock-file --print-build-logs
```

承認された実装・検証に必要な検査のみを実行する。文書のみの変更ならリンク・日英の一致・差分を確認し、ビルド未実行を明記できる。[CI](../../.github/workflows/ci.yml) ではさらに Ubuntu にインストールして三つの入口、ヘッドレス試験群、Xvfb GUI を試験し、Nix の両アーキテクチャを検査する。実パックは使わず、別途承認され適切に隔離されない限り外部パックのシナリオは未確認とする。Nix・オフライン・トランザクション試験は合成パックを使う。正確な SHA、プラットフォーム、コマンド、結果、未実行検査と理由を記録し、ローカル検査・CI・実環境検証を区別する。未検査は合格としない。
