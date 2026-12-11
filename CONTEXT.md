# Scryware Command releases: context

Last verified against GitHub: 2026-12-11. Recheck before citing. Rules
live in `AGENTS.md`.

## Identity

- Public shelf for signed Scryware Command installer packages. Source
  is private. The hub runs the fleet dashboard and API; the reporter
  is the lightweight agent on each managed endpoint. README carries
  the download, minisign verification, and install instructions.
- Maintainers: shared rules live in `SHARED-RULES.md` in the private
  scryware-games-hub (canonical home decided 2026-12-11).

## State on 2026-12-11

- Repo contents: README plus these instruction files. No CI, no open
  PRs, main the only branch when checked.
- Releases: v0.6.0 (2026-11-06) and v0.6.1 (2026-11-21), each with hub
  and reporter `.deb` and `.msi` packages for amd64, `SHA256SUMS`, and
  `SHA256SUMS.minisig`. The sums also list a source tarball that is not
  mirrored here, which the README explains.
- Nothing in this repo says what the current source version is or when
  the next release lands. Do not infer either from the shelf.

## Not verified

- Hash and signature verification of the published assets in this
  pass (names and dates were read; files were not downloaded).
- Install behavior of v0.6.1 on a clean machine, and the next release
  gate, which belongs to the private Command lane.
