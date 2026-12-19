# CI and local checks

Japanese: [日本語](ci-jp.md)

## 1. Run one check or the full suite

Run these commands separately from the repository root. The examples use `x86_64-linux`. Use `aarch64-linux` on ARM. The last command runs the full suite for the local system.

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

| [Flake check](../../flake.nix) | Scope |
| --- | --- |
| `lint-python` | Ruff check and format on `src` and `tests`, then Pyright strict on the headless files |
| `lint-nix` | nixfmt, statix and deadnix on the Nix files |
| `lint-workflows` | actionlint with an explicit ShellCheck executable on both `.yml` and `.yaml`, then `zizmor --offline .github` |
| `unit-tests` | Headless tests using the source tree and synthetic fixtures |
| `gui-test` | `tests/test_gui.py` under Xvfb with GTK4 and PyGObject |
| `validated-pack` | Generate a synthetic pack, validate it offline and copy its `client.mrpack` to the output only on success |
| `default` | Combined CLI, validator, GUI and desktop entry |

With the current lock, `doInstallCheck` evaluates to `true` for the GUI and `false` for the CLI. The GUI build checks `minecraft-pack-manager --help`. The Ubuntu job checks all three commands.

Git flakes omit untracked files. For new check inputs, use a path reference such as `path:.#checks.x86_64-linux.lint-python` in a temporary copy containing only the intended files, or recheck once Git tracks them. Record the commit, system, commands and results. Distinguish reused Nix outputs from fresh builds and identify skipped checks.

## 2. Check the working tree

Enter `nix develop --no-update-lock-file` at the repository root. These commands use the local sources. Leave `MINECRAFT_PACK_MODDED` unset for synthetic tests. The GTK test uses the separate `gui-test` environment.

```bash
ruff check --no-cache src tests
ruff format --check --no-cache src tests
pyright --project pyrightconfig.json --pythonpath "$(command -v python3)"
PYTHONPATH=src:tests:tests/fixtures python3 -m unittest -v test_cli test_i18n test_fabric test_transaction
```

When files change, compare `git ls-files --cached --others --exclude-standard -- 'src/*.py' 'tests/*.py'` with `ruff check --no-cache --show-files src tests` and the explicit `include` list in [pyrightconfig.json](../../pyrightconfig.json). Check for omissions and stale entries. Only `src/minecraft_pack/gui.py` and `tests/test_gui.py` sit outside Pyright strict (Python 3.12). Include new headless modules, fixtures and tests in the relevant Nix inputs. Register each headless `test_*.py` in both `unit-tests` and [CI](../../.github/workflows/ci.yml).

## 3. Ruff rollout

[pyproject.toml](../../pyproject.toml) targets `py312` with `E/F/I/ANN/UP/B` and selected `S` rules. It ignores `E501`. The GTK module keeps its `ANN` and `E402` exceptions and its test keeps `ANN`. Both receive the same `S` checks as the headless code.

With Ruff 0.17.4, `extend-select` enables 55 of 58 non-preview `S` rules. The trial at `ca9a448` found 16 diagnostics before adoption. Counts below describe that baseline.

| Rule | Source | Tests | Decision |
| --- | ---: | ---: | --- |
| `S324` | 0 | 2 | Enabled. The [fixture](../../tests/fixtures/minecraft_pack_fixture.py) uses `usedforsecurity=False` to reproduce the SHA-1 field in the snapshot and archive. |
| `S310` | 3 | 0 | Deferred. `fabric_deps.py` receives selected artifact URLs or constructs Fabric URLs. `versions.py` uses a fixed Modrinth endpoint. Changing the allowed schemes or redirects needs a compatibility review. |
| `S603` | 2 | 8 | Deferred. `transaction.py` passes argument lists to the exchange command and packwiz. `test_cli.py` invokes `sys.executable` with fixture arguments. The rule flags these shell-free calls even when arguments have been checked. |
| `S607` | 1 | 0 | Deferred. Resolving `packwiz` in `transaction.py` must preserve both the Nix wrapper's PATH and standalone CLI behavior. |

To measure the deferred rules, run `ruff check --no-cache --extend-select S --statistics src tests`. Run it separately on `src` and `tests` for counts by scope. Omit `--statistics` for locations. This trial can exit nonzero even when `lint-python` passes. Before extending the selection, check a small violation in a temporary copy with the normal configuration and confirm its rule code and nonzero exit.

## 4. GitHub Actions

[CI](../../.github/workflows/ci.yml) runs `Nix (x86_64-linux)` and `Nix (aarch64-linux)` separately. `Python (Ubuntu)` installs the package into a virtual environment, runs `--help` for `minecraft-pack`, `minecraft-pack-validate` and `minecraft-pack-manager`, then runs the headless suite and the GTK test under Xvfb. Its `PYTHONPATH` contains only `tests` and `tests/fixtures` so imports exercise the installed package. [CodeQL](../../.github/workflows/codeql.yml) analyzes Python and Actions separately. Report each hosted result for the exact tested commit.
