---
title: Release notes — image-compile
status: active
updated: 2026-11-27
owner: agent-eco.component.agent-image
about: one short entry per release, newest first — what changed and what anyone must do about it
---

# Release notes — image-compile

Newest first. One entry per release tag, written in the same commit that cuts the
tag. Plain English: a reader skimming this page should know what changed and
whether they have to act. Detail lives in commits, contracts and troubleshooting
reports — link them, don't repeat them.

## v0.7.1 — 2026-11-13

**TL;DR:** hardens probe guard 9 and adds the compiler-import guard; the release the r10.2 build runs on.

- Guard 9 no longer passes vacuously when the supplementary-group request is
  empty — "the set equals the request" now has no empty-equals-empty escape
  (`f228959`, held through the build-nothing hold).
- New test: `image_compile` imports no other compiler (constitution
  principle 2, estate need `agenteco-needs-compiler-import-guard-v0_1`).
  Source-read with `ast`; proven able to fail.
- First release carrying this release-notes file (method 1.34.0 rule).

**Action:** none for consumers — no contract moves. The estate builds r10.2
with this tag.

## v0.7.0 — 2026-09-18

**TL;DR:** makes staged builds consumable from a tag — the flags and guards the estate runs builds with.

- `--wrapper-rev` is required and cross-checked against the wrapper CHANGELOG;
  worktree must be clean.
- `--wrapper-commit` added: pins the exact checkout against a value recorded
  outside the tree (the r3 incident class).
- Probe guards 9 and 9b: supplementary GIDs asserted on the agent process by a
  real read through a group grant.
- Cut as 0.7.0 (not 0.4.0): contract versions follow release MAJOR.MINOR
  one-to-one, and the contracts were at 0.7.
- Why the jump — everything since v0.3.0 was unreleasable: a staged command had
  been relayed against a working tree; the estate's rule is a release counts
  only when consumed from the tag.

**Action:** run staged builds from this tag or later; both build flags are
mandatory for production builds.

## v0.3.0 — 2026-09-13

**TL;DR:** first tagged release of the builder (operator instruction).

- `build`, `probe`, `list`, `verify` as shipped at that date; `diff` a stub.
- Both provided contracts re-stamped to 0.3 — the start of the
  release-MAJOR.MINOR one-to-one rule.

**Action:** none (historical; superseded by v0.7.x).
