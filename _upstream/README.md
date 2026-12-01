# Upstream tracking

`state.json` records which upstream kaitai_struct_formats pull requests and
issues this fork has already handled, so the weekly upstream sync task does not
port or implement the same item twice.

Upstream items are referred to by number only. Do not add links or `#N`
references to upstream; they notify upstream maintainers.

## Format

- `prs.<N>`: `status` is `ported`, `skipped`, `in-review` (fork PR open) or
  `rejected` (fork PR closed unmerged). `head` is the upstream PR head commit
  that was ported; a newer head means the upstream PR changed and the delta
  should be reviewed. `fork_pr` is the fork pull request that carried it.
- `issues.<N>`: `status` is `implemented` (new spec), `fixed` (bug in an
  existing spec), `covered` (handled by a ported PR or an existing spec),
  `skipped`, `not-actionable` (question or meta), `in-review` or `rejected`.
  `note` gives the spec path or reason.

Anything upstream that is open and not listed here is still to do.

The seed came from the 2026-11-24 triage and fork PRs 2, 3, 8, 9, 10 and 12.
Head commits were recorded on 2026-12-01, so an upstream PR updated between
those dates is not detected as changed.
