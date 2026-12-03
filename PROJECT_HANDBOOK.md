# Plugcade · Project handbook

> Engineering checkpoint · 2026-12-03. Not a live status monitor. Existing release files and README remain authoritative.

## Product and current state

Portable offline Windows launcher for user-supplied classic games.

**Documented version:** Core 0.3 Alpha (README)

**Evidence:** Main README documents alpha; latest main commit concerns DNIO. Published ZIP not independently verified.

[Workflow history](https://github.com/rbt4/retrolauncherusb/actions) · [Repository](https://github.com/rbt4/retrolauncherusb)

## Source and operations

- [`README.md`](README.md)
- [`launcher/`](launcher/)
- [`web/`](web/)
- [`docs/REVIVAL-ARCHITECTURE.md`](docs/REVIVAL-ARCHITECTURE.md)
- [`legacy/`](legacy/)

## Next milestone

Verify ZIP and checksum, import/launch/return/save on representative Windows hosts. Separate unrelated experimental branches only after ownership audit; no bundled ROMs.

## Release acceptance criteria

- [ ] Confirm source version, build and distribution identity agree.
- [ ] Confirm relevant CI completed for the exact release commit.
- [ ] Test the real supported user flow, including errors and recovery.
- [ ] Check privacy, data continuity, update integrity and rollback.
- [ ] Update user-facing release notes and documentation; record verification evidence.

## Maintenance policy

Keep product documentation in this repository. Do not replace working code to simplify presentation. Separate verified results from proposed features; avoid silent version changes and preserve historical commits. Use the existing release process for product changes.
