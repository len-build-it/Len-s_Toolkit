# Active implementation plan

Updated: 2026-12-07

## Integrate Impeccable

Status: Completed.

### Phase 1: Bundle and verify the upstream skill

- [x] Import the published `skill-v4.13.2` package into `templates/skills/impeccable`, with its references, launchers, and upstream notices.
- [x] Document the new catalog entry, supported skill directories, and first-use engine download.
- [x] Pass all 86 tests with `npm test` and verify the bundled files with `npm pack --dry-run --ignore-scripts`.
- [x] Install from the npm tarball and verify that the launchers in both skill directories start engine `0.1.36` on Windows and Linux.

Commit the verified integration as one change and report the commit to Len at the phase checkpoint.

The previous plan, [FEAT-004: Integrate UI/UX Pro Max Skills](docs/plans/FEAT-004-implementation.md), is complete.
