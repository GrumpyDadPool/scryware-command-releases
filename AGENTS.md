# Scryware Command releases: agent instructions

Read this file and `CONTEXT.md` first. This public repo carries signed
release artifacts only; the source lives in a private repository and
the Command lane owns what ships. Verify live branch, open PRs, and
releases before touching anything.

## Shared rules

Maintainers: the canonical shared rules home is `SHARED-RULES.md` in
the private scryware-games-hub repo (decided 2026-12-11). This file stands
on its own for anyone without that access. The private source repo's
instructions and release process govern the product; this file only
governs the artifacts shelf.

## Rules

- Artifacts only. No source code, no internal docs, no logs, no
  customer or fleet data, no credentials, no private links. This repo
  is public.
- No release, asset replacement, or release-notes change without the
  Command lane's release task naming the exact version and artifacts.
  Agents do not build, sign, or invent packages here, and never handle
  signing keys. The minisign public key in the README is the public
  half only.
- Every release ships `SHA256SUMS` and `SHA256SUMS.minisig` beside the
  packages, and the sums must match the uploaded files exactly.
  Verify hashes after upload by reading the release back. A replaced
  asset with stale sums is a broken release.
- Published releases are records. Do not delete or quietly rewrite
  them; a bad release is superseded and the notes say so, on the lane's
  instruction.
- README download and verify instructions must stay true to the actual
  asset names and platforms. Public copy beyond factual release notes
  needs the owner's exact approval.

## Git

- Small single-theme PRs by default for the few files here; merge
  ready, reviewed work. There is no CI in this repo. Merging docs is
  not a release, and a release is never a side effect of a merge.
- Money, credentials/accounts, deletions, third-party commitments,
  archive/retirement, and anything that would greatly change the
  outcome go to the owner.
