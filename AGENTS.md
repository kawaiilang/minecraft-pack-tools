# Repository instructions

Japanese: [AGENTS-jp.md](AGENTS-jp.md)

- Preserve unrelated work and user data. Keep changes focused on the narrowest existing owner; prefer regression tests or lint over new permanent instructions where possible.
- This is the pack-tool implementation, not a user's pack or deployment configuration. Do not mutate real packs, select mods, update locks/dependencies, or operate servers without explicit authorization. Use synthetic fixtures and temporary directories; keep offline validation offline.
- Read [Python design and review](docs/engineering/python.md) and, for Nix changes, [Nix design and review](docs/engineering/nix.md). Preserve command, archive, snapshot, policy and consumer contracts; explain significant exceptions. Do not bypass the guarded transaction or introduce a second decision path in the GUI.
- Retain Python 3.12+, Ruff ANN and existing Pyright strict coverage (headless source and tests). Preserve the narrowly scoped GTK exceptions. Add regression coverage for affected paths, run applicable formatter/lint/type/repository checks, and report exact results and unverified items. Do not weaken or omit existing gates.
- If available, use pack-contract-review for code-diff contract review and pack-upstream-review for upstream adoption research. Neither authorizes edits or operations on live packs. Keep the skills independent, repository-local and optional for ordinary implementation. Do not copy external orchestration or personal configuration into this repository.
