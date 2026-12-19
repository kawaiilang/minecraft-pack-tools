# CI とローカル検査

English: [English](ci.md)

## 1. 個別検査と全体検査

リポジトリルートで各コマンドを個別に実行する。以下は `x86_64-linux` の例。ARM では `aarch64-linux` に置き換える。最後のコマンドでローカルのシステムを対象に全体検査を行う。

```bash
nix build --no-update-lock-file --no-link -L .#checks.x86_64-linux.lint-python
nix build --no-update-lock-file --no-link -L .#checks.x86_64-linux.lint-nix
nix build --no-update-lock-file --no-link -L .#checks.x86_64-linux.lint-workflows
nix build --no-update-lock-file --no-link -L .#checks.x86_64-linux.unit-tests
nix build --no-update-lock-file --no-link -L .#checks.x86_64-linux.gui-test
nix build --no-update-lock-file --no-link -L .#checks.x86_64-linux.validated-pack
nix build --no-update-lock-file --no-link -L .#checks.x86_64-linux.default
nix flake check --no-update-lock-file --print-build-logs
```

| [flake の検査](../../flake.nix) | 対象 |
| --- | --- |
| `lint-python` | `src` と `tests` の Ruff check・format、ヘッドレス部分の Pyright strict |
| `lint-nix` | Nix ファイルの nixfmt・statix・deadnix |
| `lint-workflows` | ShellCheck の実行ファイルを明示した actionlint で `.yml` と `.yaml` を検査後、`zizmor --offline .github` を実行 |
| `unit-tests` | 作業対象のソースと合成 fixture を使うヘッドレス試験 |
| `gui-test` | GTK4 と PyGObject を備えた環境で Xvfb 上の `tests/test_gui.py` を実行 |
| `validated-pack` | 合成パックを生成してオフライン検証し、成功した場合だけ `client.mrpack` を出力にコピー |
| `default` | CLI・validator・GUI・デスクトップエントリーの統合パッケージ |

現在のロックでは `doInstallCheck` の評価値は GUI が `true`、CLI が `false`。GUI のビルドで `minecraft-pack-manager --help` を検査する。Ubuntu ジョブでは3つのコマンドをすべて検査する。

Git の flake では未追跡ファイルが入力に入らない。検査入力の追加時は、必要なファイルだけを含む一時コピーで `path:.#checks.x86_64-linux.lint-python` などを使うか、Git の追跡対象になってから再確認する。コミット・システム・コマンド・結果を記録し、Nix の既存出力の再利用と新規ビルドを区別して、未実行の検査も明記する。

## 2. 作業ツリーの検査

リポジトリルートで `nix develop --no-update-lock-file` に入る。以下は作業中のソースを使う。合成データだけで試験するため、`MINECRAFT_PACK_MODDED` は未設定にする。GTK 試験には別の `gui-test` 環境を使う。

```bash
ruff check --no-cache src tests
ruff format --check --no-cache src tests
pyright --project pyrightconfig.json --pythonpath "$(command -v python3)"
PYTHONPATH=src:tests:tests/fixtures python3 -m unittest -v test_cli test_i18n test_fabric test_transaction
```

ファイルの変更時は `git ls-files --cached --others --exclude-standard -- 'src/*.py' 'tests/*.py'` の結果を、`ruff check --no-cache --show-files src tests` と [pyrightconfig.json](../../pyrightconfig.json) の明示的な `include` に照らし、漏れと古い登録を双方向に確認する。Pyright strict（Python 3.12）の対象外は `src/minecraft_pack/gui.py` と `tests/test_gui.py` のみ。ヘッドレスのモジュール・fixture・試験を追加したら、該当する Nix 入力にも含める。ヘッドレスの `test_*.py` は `unit-tests` と [CI](../../.github/workflows/ci.yml) の両方に登録する。

## 3. Ruff の段階導入

[pyproject.toml](../../pyproject.toml) では `py312` を対象に `E/F/I/ANN/UP/B` と選択した `S` 規則を使い、`E501` を除外する。GTK モジュールの `ANN`・`E402` と GUI 試験の `ANN` の例外を維持する。両ファイルにもヘッドレス部分と同じ `S` 規則を適用する。

Ruff 0.17.4 のプレビュー対象を除く `S` 規則58件のうち、`extend-select` で55件を有効にした。以下は導入前の `ca9a448` で `S` 全体を試行した際の指摘16件の内訳。

| 規則 | 本体 | テスト | 採否と理由 |
| --- | ---: | ---: | --- |
| `S324` | 0 | 2 | 採用。[fixture](../../tests/fixtures/minecraft_pack_fixture.py) はスナップショットとアーカイブの SHA-1 欄を再現するために `usedforsecurity=False` を使う。 |
| `S310` | 3 | 0 | 保留。`fabric_deps.py` は選択済みの配布物の URL を受け取るか Fabric の URL を組み立てる。`versions.py` は Modrinth の固定 API を使う。許可するスキームやリダイレクトの扱いを変えるには互換性の確認が必要。 |
| `S603` | 2 | 8 | 保留。`transaction.py` はディレクトリ交換と packwiz に引数列を渡す。`test_cli.py` は合成データ用の引数で `sys.executable` を起動する。シェルを介さないこれらの呼び出しは、引数を確認済みでも指摘対象になる。 |
| `S607` | 1 | 0 | 保留。`transaction.py` の `packwiz` の探索では、Nix ラッパーの PATH と単体 CLI の動作をともに維持する必要がある。 |

保留分の計測には `ruff check --no-cache --extend-select S --statistics src tests` を使う。`src` と `tests` を別々に指定すると対象別の件数が分かる。`--statistics` を外すと該当箇所を表示する。この試行は `lint-python` が合格していても非ゼロで終了し得る。採用範囲を広げる際は、一時コピーに小さな違反例を置き、通常設定で期待した規則番号と非ゼロ終了を確認する。

## 4. GitHub Actions

[CI](../../.github/workflows/ci.yml) は `Nix (x86_64-linux)` と `Nix (aarch64-linux)` を別々に実行する。`Python (Ubuntu)` は仮想環境にパッケージをインストールし、`minecraft-pack`・`minecraft-pack-validate`・`minecraft-pack-manager` の `--help`、ヘッドレス試験、Xvfb 上の GTK 試験を順に実行する。インストール済みの配布物を読み込むため、`PYTHONPATH` は `tests` と `tests/fixtures` だけにする。[CodeQL](../../.github/workflows/codeql.yml) は Python と Actions を別々に解析する。GitHub 上の結果は実際に検査したコミットごとに区別して報告する。
