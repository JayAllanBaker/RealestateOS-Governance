
# Governance record

This directory is the development record for Real Estate OS. It holds the roadmap, the dependencies, the progress, and the results of review. It does not change product behavior.

Reviewed tree: `main` at `708fead0f7392c3bc2b1e4717b4dc2cb5f275c88` (pull request 68).

Gap closure starts at `2bdc9a249ddc123ab68e4a4448f606d809cc1e64` (pull request 69). The plan is [plan-close-recorded-gaps.md](./plan-close-recorded-gaps.md).

## Standard

Requirements, rules, and design are written first. Tests cover a requirement before implementation.

A requirement is one short sentence. The sentence holds one idea. The sentence names the actor, the action, the object, and the limit.

A vague sentence is not a requirement. This review splits those sentences into the limits the repository already states in `REQUIREMENTS.md`, `DOMAIN.md`, or `AGENTS.md`.

This review does not add a product rule the repository does not already state, except where the code implies a limit and no document states it. Those rows are marked **inferred** and name the file.

## Record

| Record | File |
| --- | --- |
| Requirements | [requirements.md](./requirements.md) |
| Gaps | [gaps.md](./gaps.md) |
| Roadmap | [roadmap.md](./roadmap.md) |
| Dependencies | [dependencies.md](./dependencies.md) |
| Progress | [progress.md](./progress.md) |
| Results | [results.md](./results.md) |
| Plan | [plan-close-recorded-gaps.md](./plan-close-recorded-gaps.md) |

`REQUIREMENTS.md` remains the Phase 10 identifier map. The sentences in [requirements.md](./requirements.md) are the restatement of that map under this standard.

This review does not merge, deploy, or change an HA flag, a Fly hold, or a spend hold.


