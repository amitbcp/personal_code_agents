# Instruction layers and deployment alignment

## What belongs in this repository

- `agents/` and `skills/` are the selected reusable runtime library: six custom agent profiles and twenty skills. Original imports, provenance and adaptation reviews remain separate.
- [Actual instruction snapshots](../instructions/README.md) separately record owner-authorized global, workspace and project AGENTS files with stable paths and capture metadata. These preserve deployed content, rather than serving as portable defaults.
- [Project AGENTS example](../templates/project-AGENTS.example.md) is an original, portable starting point. It is not a copy of personal global instructions or an active project file. Merge only relevant parts into an existing root guide and replace example paths with current project sources.
- [Wiki setup](../skills/research-knowledge-map/references/project-setup.md) defines the default wiki/handoff layout and scoped upkeep rule. It remains authoritative for this skill's initialization procedure.
- [Team research workflows](team-research-workflows.md) describes the two explicit-only skills. Keep project and global routing narrow enough that ordinary research retains its usual workflow.

## Source boundaries and excluded material

- The active global `AGENTS.md` stays in its execution profile; explicitly authorized historical copies now live under `instructions/`. The three selected personal guidance documents are separately captured under `guidance/`; other private companions remain outside this capture. Alignment means compatible behavior and routing, not identical files at every instruction layer.
- The exact snapshots retain any original service, environment, port or storage references. New reusable instructions should still point to approved project sources rather than duplicate operational inventories. Review repository visibility before publishing source-specific details or future captures.
- Authentication, conversations, live SQLite databases, CBM indexes, scratch results and installation backups are not library source.
- Official/system/plugin runtimes are not vendored by this package. Optional installed CBM procedure/agent snapshots are preserved separately under `integrations/codebase-memory/`, with installation/path-adaptation notes; the native server is not included. A host may legitimately expose more than the primary twenty skills and six agents.
- Project-owned SKS workflow skills are maintained in their project's canonical source, not silently pulled into this generic collection.

## How the layers cooperate

- Check the effective execution profile and instruction hierarchy. A project guide names product contracts, canonical docs, current task entry points and narrow project routes. Global guidance supplies personal defaults; specialist skills load on demand.
- The project template covers task completion, ownership/delegation, skill routing, source/CBM verification, OKF upkeep and shared-versus-local storage. Remove irrelevant routes instead of growing every project guide indefinitely.
- Configured custom agents select their models and write permissions. The example permits the owner's Luna/max or Astra/low policy without overwriting active host settings. The existing five profiles ship with Astra/low and the methods reviewer with Luna Max.
- A root project wiki rule makes upkeep part of authorized substantive work. Skill installation alone neither starts a writer nor guarantees that an agent used it on every turn.
- Check Git-ignore and CBM indexing policy independently. In the verified CBM 0.12.1 setup, repository-local Git-only excludes allow selected private docs to remain Git-ignored while indexed. Treat that as version-specific behavior to verify on upgrades/new clones, not a portable promise of every indexer. Preserve sensitive-data exclusions.
- Git-based watcher state can miss Git-ignored-only documentation changes. Follow explicit project refresh commands and inspect coverage; do not put automatic indexing or cache migration into the instruction template.

## Maintenance and verification

- Before changing the library, inspect branch/dirt and compare selected installed files with source on each effective Mac/remote profile. Do not confuse extra system/plugin/project skills with missing library components.
- Where a deployed file differs, inspect the content and its provenance before choosing a source. Preserve host-specific runtime configuration separately; do not blindly copy an installed profile back into Git.
- Validate native agent TOML, skill frontmatter, retained helper tests and relative links for changed documents. Deploy runtime changes only where authorized, preserving existing profile configuration and backups.
- Verify file installation and fresh Codex discovery separately. A byte-identical file comparison establishes deployment parity; it does not prove automatic invocation or better task outcomes.
- Record the source revision, selected scope, per-profile comparison result, material limitations and validation date. Historical reviews remain dated evidence; they are not current deployment certificates.
- Commit/push authorized source changes to the intended branch. Updating a branch does not merge it into `main` or install anything on a server.
