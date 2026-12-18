# Nix design and review

Japanese: [日本語](nix-jp.md)

## 1. Keep outputs and dependencies explicit

[flake.nix](../../flake.nix) enumerates x86_64-linux and aarch64-linux and exposes lib.mkCli, mkGui, mkDefault and mkValidatedPack. Preserve the signatures and `packages.<system>.cli/gui/default`, formatter, devShells and checks. Keep CLI/validator headless, GUI responsible for GTK4/PyGObject, locale resources and desktop entry, and the combined package as composition. GUI must call the matching packaged CLI via its existing wrapper. Keep package/build/runtime/test dependencies and source filesets visible; ensure new source, locale, resource or test files are included where used, including explicit Pyright scope. Compare package version metadata with pyproject.toml; changing version derivation is a separate change unless required.

Do not add host policy, NixOS/Home Manager configuration, dynamic imports or a new preset merely to share a few repeated lines. Consumer-selected pkgs, pack, kind, javaVersion and policy are explicit and independent where appropriate.

## 2. Maintain the offline validation contract

Preserve lib.mkValidatedPack { pkgs, pack, kind ? "mod", javaVersion, policy ? null, name ? ... }: Java target required, policy optional, explicit validator arguments and escaped argument vector. Keep the same CLI implementation and validation rules, passing the exact target/policy chosen by the consumer. The derivation validates the input and copies the validated client.mrpack to its output; never resolve live Modrinth data or repair/update a pack during evaluation or build. Keep the build independent of a user's home, GUI or packwiz settings. Nix store inputs remain immutable.

Use simple function parameters for this API. Derive values from one source when truly coupled; keep independent choices separate even if currently equal. If an approved future Nix module needs structured options, use lib.mkOption types, enum, attrsOf/submodule for repeated records and descriptive assertions for cross-option constraints. Do not impose a module system on the existing flake. Compare evaluated outputs, paths, optional argument presence, ordering and dependency closure for refactors, including the headless and GUI outputs.

## 3. Verification

From the repository root, in the development shell (nix develop), relevant existing checks can be selected:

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

Use nix fmt for intentional Nix formatting. [flake.nix](../../flake.nix) defines `checks.<system>.default`, validated-pack (synthetic offline fixture), unit-tests, gui-test (GTK/Xvfb), lint-python (Ruff and Pyright), lint-nix and lint-workflows (actionlint with shellcheck, zizmor). Preserve each; the default package alone is not the full gate.

```sh
nix flake check --no-update-lock-file --print-build-logs
```

Run only applicable checks for authorized implementation/verification; documentation-only work may use link, translation-parity and diff checks with builds explicitly not run. [CI](../../.github/workflows/ci.yml) additionally installs the package on Ubuntu and tests all three entry points, headless suite and Xvfb GUI, and checks Nix on both architectures. Do not use a live pack; leave any external-pack scenario unverified unless separately authorized and appropriately isolated. Use synthetic packs for Nix/offline and transaction tests. Record exact SHA, platform, commands, results, skipped checks and reasons; separate local checks, CI and real-world verification, and never treat a skipped check as a pass.
