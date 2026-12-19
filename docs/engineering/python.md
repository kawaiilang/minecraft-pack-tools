# Python design and review

Japanese: [日本語](python-jp.md)

## 1. Validate external data before deciding

Treat CLI/GUI inputs, environment, packwiz TOML, saved Modrinth JSON, policy, API responses, JAR/ZIP metadata and process results as external data. Reuse [json_guard.py](../../src/minecraft_pack/json_guard.py), [data.py](../../src/minecraft_pack/data.py) and parsers in the owning module. Keep unvalidated values as object; validate shape, keys, element types, domains, range and relationships before constructing typed records. Preserve intentional defaults and distinguish absent, invalid and unknown fields. Reject bool for integer fields. A cast, annotation or NewType is not a runtime check; constrain casts to checked boundaries and do not hide diagnostics with Any or broad ignores.

Keep project IDs, version IDs, metadata names, file paths and version predicates distinct even when all are strings. Use Literal/Enum for finite choices, TypedDict for known mappings, frozen dataclass or NamedTuple for validated values and union variants for different operation payloads. Use assert_never where exhaustive branches should be checked. Do not replace existing simple functions with classes solely to eliminate a few lines. Frozen dataclasses carrying dict/list (e.g. Metadata, Snapshot, FabricMod) are not deeply immutable; avoid mutation of shared inputs to decisions and do not change serialization just to make types narrower.

## 2. One contract for commands and validation

[settings.py](../../src/minecraft_pack/settings.py) owns shared option and policy handling; cli.py and validate_cli.py adapt it, manager.py owns the live CLI boundary, and gui.py delegates to the guarded CLI. Preserve explicit CLI options over environment defaults, locale and path behavior, documented command names, argument arity/identifier meanings, machine-readable list/validate results and exit semantics. Preserve the Java target requirement for validation, export and every mutation, but not list/help. Do not confuse the Java target for a pack with a Python or tool runtime version. Preserve optional conditional pins (version IDs trigger a required pinned project ID); keep the policy external to the indexed pack and forward the same target/policy in GUI, CLI and offline validation.

Use [versions.py](../../src/minecraft_pack/versions.py) for artifact identity/provenance and schema 3 snapshots; [fabric_version.py](../../src/minecraft_pack/fabric_version.py) for predicate semantics, [fabric_deps.py](../../src/minecraft_pack/fabric_deps.py) for dependency/side resolution and [validate.py](../../src/minecraft_pack/validate.py) for source/archive consistency. Keep exact Minecraft and Fabric support; do not broaden acceptable-game-versions to make validation pass. Preserve Modrinth-only metadata and matching project/version/artifact/hash, dependency resolution per client/server side, nested JAR selection, hard dependencies/conflicts and existing soft-dependency handling. Preserve bounded archive/download parsing. Validate index/metadata/archive paths, file types, hashes, side assignments, duplicate rejection, and the archive's manifests and overrides. Changes to accepted formats, schema, constraints or ordering require explicit compatibility decisions and tests; do not silently regenerate incompatible snapshots during offline validation.

## 3. Separate decisions from effects; publish only validated data

Make operations and validation results explicit. Preserve pure helpers such as packwiz_arguments, version comparisons, dependency decisions and ConditionalPin checks; pass validated inputs rather than reading environment or calling external systems in decision logic. Some validators necessarily read files; separate the read and pure comparison when this improves testability without duplicating authority. Existing Runner, Fetcher and FabricFetcher collaborators in [transaction.py](../../src/minecraft_pack/transaction.py) enable synthetic tests; extend those seams instead of creating another effect framework.

Preserve the transaction contract and order:
- manager.py enforces the existing shared reader/exclusive writer lock and working-directory guard. Keep list/validate read-only with respect to pack content; all mutations including export go through transact.
- Stage in a temporary sibling work area; preserve original source, existing side and pin behavior on the relevant update/reinstall paths. The isolated packwiz config and explicit argument vector are part of the effect boundary.
- Refresh metadata, construct verified provenance/snapshot, validate source, export and verify the archive plus unchanged validated sources. Keep publication after these checks; verify the original snapshot has not changed before exchange.
- Commit with the existing atomic directory publication; no partial copy, in-place fallback or publication of unchecked data. Preserve failure cleanup, lock lifetime and original/external edits on pre-publication failure. Do not claim crash durability or complete protection from unrelated external writers merely from an atomic exchange.

Keep network fetching on the online staging path; the offline validator reads the supplied source, policy, snapshot and archive without fetching or mutating them. Never duplicate the compatibility policy in GUI; it should forward options, start the guarded CLI and present results. Preserve busy/selection/failure behavior and en/ja catalog key and placeholder parity.

## 4. Review and regression evidence

| Changed responsibility | Existing tests to inspect / extend |
| --- | --- |
| CLI options, IDs, path routing, lock, Java/policy | tests/test_cli.py |
| Fabric version predicates, dependency constraints, nested choices, side and JAR limits | tests/test_fabric.py |
| Transaction, provenance, snapshots, pins, source/archive, invalid/failing/concurrent changes | tests/test_transaction.py |
| Shared locale behavior, message placeholders | tests/test_i18n.py |
| GTK routing, async callback failure, forwarded target/policy and locale | tests/test_gui.py (Xvfb) |

Use tests/fixtures/minecraft_pack_fixture.py and temporary synthetic packs with injected runner/fetchers. Exercise successful and rejected inputs (missing/wrong types, duplicate and invalid relationships), client/server distinctions, pre-publication failures, external edits and unsuccessful exchange with original content retained. Test both the online publication and offline acceptance contracts where shared logic changes. Test no unexpected writes/network and unchanged outputs on refactors where applicable. Identify existing tests versus proposed coverage; no live pack updates.

Keep Ruff `py312`, `E/F/I/ANN/UP/B` and the [selected S rules](ci.md). Preserve the `E501` exclusion and the GTK exceptions (`ANN/E402` in gui.py and `ANN` in test_gui.py). Ruff checks both GTK files. Keep Pyright strict for Python 3.12 with explicit headless source, test and fixture includes. Add new files to the relevant type, packaging, lint and test inputs. Do not widen exclusions, suppress errors or claim Ruff ANN proves type correctness. Keep dynamic GTK integration isolated and check new non-GTK logic under strict. See the [Nix guide](nix.md) for packaging.
