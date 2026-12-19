# Nix design and review

Japanese: [日本語](nix-jp.md)

## 1. Keep outputs and dependencies explicit

[flake.nix](../../flake.nix) enumerates x86_64-linux and aarch64-linux and exposes lib.mkCli, mkGui, mkDefault and mkValidatedPack. Preserve the signatures and `packages.<system>.cli/gui/default`, formatter, devShells and checks. Keep CLI/validator headless, GUI responsible for GTK4/PyGObject, locale resources and desktop entry, and the combined package as composition. GUI must call the matching packaged CLI via its existing wrapper. Keep package/build/runtime/test dependencies and source filesets visible; ensure new source, locale, resource or test files are included where used, including explicit Pyright scope. Compare package version metadata with pyproject.toml; changing version derivation is a separate change unless required.

Do not add host policy, NixOS/Home Manager configuration, dynamic imports or a new preset merely to share a few repeated lines. Consumer-selected pkgs, pack, kind, javaVersion and policy are explicit and independent where appropriate.

## 2. Maintain the offline validation contract

Preserve lib.mkValidatedPack { pkgs, pack, kind ? "mod", javaVersion, policy ? null, name ? ... }: Java target required, policy optional, explicit validator arguments and escaped argument vector. Keep the same CLI implementation and validation rules, passing the exact target/policy chosen by the consumer. The derivation validates the input and copies the validated client.mrpack to its output; never resolve live Modrinth data or repair/update a pack during evaluation or build. Keep the build independent of a user's home, GUI or packwiz settings. Nix store inputs remain immutable.

Use simple function parameters for this API. Derive values from one source when truly coupled; keep independent choices separate even if currently equal. If an approved future Nix module needs structured options, use lib.mkOption types, enum, attrsOf/submodule for repeated records and descriptive assertions for cross-option constraints. Do not impose a module system on the existing flake. Compare evaluated outputs, paths, optional argument presence, ordering and dependency closure for refactors, including the headless and GUI outputs.

## 3. Verification

See [CI and local checks](ci.md) for each `checks.<system>` target, the full `nix flake check` command and the separate Ubuntu install test. Building `default` alone covers only the combined package. For direct Nix and workflow linting, run the following from the repository root inside `nix develop --no-update-lock-file`.

```bash
(
  set -e
  find . -name '*.nix' -type f -exec nixfmt --check {} +
  statix check .
  deadnix --fail .
  find .github/workflows -type f \( -name '*.yml' -o -name '*.yaml' \) \
    -exec actionlint -shellcheck "$(command -v shellcheck)" {} +
  zizmor --offline .github
)
```

Use `nix fmt` for intentional formatting. Keep synthetic pack validation offline and use temporary fixtures for transactions. Leave external packs untested unless separately authorized and isolated. Documentation-only changes may use link, translation and diff checks. Report any skipped builds and the reason.
