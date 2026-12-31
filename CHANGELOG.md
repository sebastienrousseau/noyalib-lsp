<!-- SPDX-FileCopyrightText: 2026 Noyalib -->
<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Changelog

All notable changes to `noyalib-lsp` are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
and versions in lockstep with the
[`noyalib`](https://github.com/sebastienrousseau/noyalib) core crate —
see that repository's `CHANGELOG.md` for the release-wide notes.

## [Unreleased]

### Added

- The server has a manual page, `man noyalib-lsp`, in `docs/noyalib-lsp.1`. It
  is written by hand, because the server reads its own arguments, and
  a test compares it with `--help` both ways. `make install` and
  `make uninstall` are new and take `PREFIX` and `DESTDIR`; a new CI
  job fails when the page is missing or `man` warns about it.

### Changed

- serde, serde_core and serde_derive move from 1.0.229, which was
  yanked upstream, to 1.0.230 in both lockfiles, with cargo-vet delta
  audits.

## [v0.0.65] - 2026-12-07

### Security

- `serde_json` 1.0.157, now the minimum in the manifest, so no
  version affected by RUSTSEC-2026-0649 (a `RawValue` taken from a
  `Map` skips JSON validation) or RUSTSEC-2026-0650 (stack overflow
  parsing deeply nested input into a `Value`) can resolve. Every
  lockfile moves from 1.0.154 or earlier.

### Changed

- The exact core pin advances to `=0.0.65`. The core now reports a
  non-printable character in a scalar or comment at the character
  itself, not where scanning stopped (noyalib #552), and its
  `validate-schema` feature moves to jsonschema 0.63.

### Dependencies

- VS Code extension: vscode-languageclient 11.0.0 -> 11.0.1, with
  vscode-languageserver-protocol 3.18.6 and vscode-jsonrpc 10.0.1
  (#127).
- GitHub Actions group update (#131).
- `regex` 1.13.2 in the lockfiles, which jsonschema 0.63 needs.
- VS Code extension: vscode-languageclient 12.0.0 (#132).
- VS Code extension: minimatch 11.0.10 (#130), which fixes
  GHSA-3924-r96c-gp9w.

## [v0.0.64] - 2026-11-24

### Changed

- The exact core pin and the VS Code extension advance to 0.0.64. The
  core's change is a faster scanner path for printable-ASCII plain and
  block scalars; it accepts and refuses exactly what v0.0.63 did, so the
  server's diagnostics and edits are unchanged.

### Dependencies

- GitHub Actions: `taiki-e/install-action` 2.90.5 (#123).
- VS Code extension: `@vscode/vsce` 4.1.1, a development dependency
  (#124).

## [v0.0.63] - 2026-11-20

### Changed

- The exact core pin and the VS Code extension advance to 0.0.63. The
  core's only user-visible change is in `cst::Document::insert_entry_value`
  (a multi-line string holding a C1 control other than NEL, U+FFFE, U+FFFF
  or a BOM is now double-quoted rather than written as a `|` block the
  parser refuses). The server does not call that API, so its behaviour is
  unchanged.

### Dependencies

- GitHub Actions: the github-actions group's 18 pin updates (#121),
  including `taiki-e/install-action` 2.90.3; the shared core workflows
  run from the v0.0.62 release commit.
- cargo-vet records the core 0.0.62 -> 0.0.63 delta
  (`supply-chain/reviews/v0.0.63.md`).

## [v0.0.62] - 2026-11-17

v0.0.61 was never published: on 2026-11-15 the maintainer folded it into
this release, in lockstep with the core, so the registry goes from
v0.0.60 to v0.0.62. Every v0.0.61 change below ships here.

### Changed

- **Breaking:** the core refuses a byte order mark (U+FEFF) inside plain
  and block scalars and comments, as YAML 1.2.2 requires; quoted scalars
  and a document prefix keep it. The server reports such a document as a
  parse diagnostic.
- **Breaking:** error paths bracket sequence indices (`items[0].name`,
  was `items.0.name`).
- The exact core pin and the VS Code extension advance to 0.0.62.

### Dependencies

- GitHub Actions: the github-actions group's four pin updates (#118).
- `@vscode/vsce` 4.1.0 for the extension was already folded from #115,
  so #119 adds nothing further.

## [v0.0.61] - Not published

Folded into v0.0.62 (2026-11-15); there is no v0.0.61 tag or registry
release.

### Changed

- Update the VS Code packager to VSCE 4.1.0, contributed by Dependabot
  in #115; extension tests, VSIX packaging and npm audit pass.
- Preserve unsigned radix string keys during serialization. Escalate CST
  root shape changes to a full parse to preserve UTF-8 token boundaries.
- Core parsing now preserves anchor declaration order and clips only a
  final line break present in the input. These are breaking parse behavior
  corrections under the family's patch-version policy.
- Release dry runs guard signing and GitHub release creation. Version
  checks include every tracked Cargo lock.
- Prepare the next lockstep version for the ecosystem assurance work.
  Release dates and completed changes are recorded after verification.

### Fixed

- Accept lower, upper and mixed-case `Content-Length` header names over
  stdio, following LSP header semantics. Three actual-server regressions
  reproduce the previous parse errors.
- Honor UTF-16 hover positions and individual line boundaries.
- Enforce initialization, ignore stale buffer changes, and exit promptly
  with the protocol status. Reject oversized terminated headers.
- Document the supported capability set and exercise it with Neovim.
- Start the installed VS Code extension without an unsupported `--stdio` flag.

## [v0.0.60] - 2026-11-10

### Changed

- Track the exact published `noyalib = "=0.0.60"` dependency and align
  package and installation metadata. Public APIs, features and Rust 1.89.0
  support remain unchanged.

## [v0.0.59] - 2026-11-10

### Changed

- Tracks `noyalib` 0.0.59 under the exact lockstep pin, so the core's
  0.0.59 fixes reach this crate unchanged; the core's CHANGELOG lists
  them.

### Dependencies

- `serde_json` 1.0.154, from Dependabot #109, and the GitHub Actions
  pins in CI, from Dependabot #111, each with its `cargo vet` record.

## [v0.0.58] - 2026-10-16

### Changed

- Tracks `noyalib` 0.0.58 under the exact lockstep pin, so the core's
  0.0.58 fixes reach this crate unchanged; the core's CHANGELOG lists
  them.

### Changed: MSRV 1.86 to 1.89

- **The minimum supported Rust version is now 1.89.0** (was 1.86.0),
  in lockstep with noyalib v0.0.58. The raise has no toolchain reason;
  it puts the family on one floor with the maintainer's other Rust
  crates (noyalib ADR-0014). If you are pinned below 1.89, stay on
  v0.0.57.
- **`scripts/verify-release-versions.sh` checks the MSRV.** Every
  statement of the floor (README, policies, rustdoc, CI) must match
  `rust-version`; each failed against the old statements.

### Dependencies

- `dtolnay/rust-toolchain` moves to `e2a55d2` in CI, from Dependabot
  #107.

## [v0.0.57] - 2026-10-09

### Changed

- Tracks `noyalib` 0.0.57 under the exact lockstep pin. The core's parse
  fixes reach this crate unchanged, including the breaking ones: `0X1F`
  and `0x-1` load as strings, folded scalars keep whitespace-only lines
  indented past their content, a control character in a comment is an
  error, empty lines after an escaped line break are line feeds, and
  `- &a\n- x` loads as two items.

## [v0.0.56] - 2026-10-08

### Changed

- Tracks `noyalib` 0.0.56 under the exact lockstep pin.
- The VS Code extension moves to `vscode-languageclient` 10.1.2 and
  esbuild 0.28 (Dependabot #104), and so requires VS Code 1.91 or later
  (`engines.vscode` `^1.91.0`), the minimum languageclient 10 declares.

## [v0.0.55] - 2026-10-08

### Changed

- Tracks `noyalib` 0.0.55 under the exact lockstep pin.

### Fixed

- A malformed frame no longer stops the server: a `Content-Length` near
  `u64::MAX` (which overflowed and panicked), a body that is not UTF-8
  (which exited the server) or a header without a length is answered
  with a JSON-RPC parse error (-32700) and the server reads the next
  message. Messages over 256 MiB are refused and skipped unread.
- `textDocument/formatting` returns a range that ends exactly at the end
  of the document, after the final newline and counted in UTF-16 code
  units. It used to stop before the final newline, so applying the edit
  left a duplicate blank line, and counted bytes on the last line.
- The VS Code extension no longer lets an opened folder choose what it
  runs: `noyalib.path` is a `machine-overridable` setting that VS Code
  ignores in untrusted workspaces (the extension declares limited
  support for them), relative paths are refused, and the server starts
  in the home directory instead of the workspace. `npm test` in
  `editors/vscode` covers the path rules and the manifest.
- `textDocument/hover` with a column near `usize::MAX` reports nothing
  instead of overflowing the offset sum, which panicked debug builds and
  wrapped in release builds.

### Security

- The VS Code extension's packaging tool moves to `@vscode/vsce` 4.0.0,
  which drops the `secretlint`/`globby` chain that pulled in `braces`
  (GHSA-vfj7-8cjw-p6xm) and `fast-uri` 3.1.7 (GHSA-hrr3-gc8f-f4qj);
  `npm audit` reports 0 vulnerabilities. Both were build-time only and
  never shipped in the VSIX.

## [v0.0.54] - 2026-10-07

### Changed

- Tracks `noyalib` 0.0.54 under the exact lockstep pin.
- The release gate refuses a tag while `deny.toml` allows any git source,
  next to its refusal of the pre-release `[patch]`, so cargo-deny can
  allow the core's branch during the iteration without that allowance
  reaching a release.

## [v0.0.53] - 2026-10-06

### Changed

- Lockstep release with noyalib core 0.0.53: the exact core pin moves to
  `=0.0.53`. No functional change in this crate beyond the version.

## [v0.0.52] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.52 under the exact lockstep pin.
- Publishes stable diagnostic codes and source-aware UTF-16 ranges derived
  from the core structured diagnostic payload.

## [v0.0.51] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.51 under the exact lockstep pin and aligns the VS Code
  extension metadata with the release.

## [v0.0.50] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.50 under the exact lockstep pin and aligns the VS Code
  extension metadata with the release.

## [v0.0.49] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.49 under the exact lockstep pin and aligns the VS Code
  extension metadata with the release.

## [v0.0.48] - 2026-09-22

### Changed

- Tracks `noyalib` 0.0.48 under the exact lockstep pin and aligns the VS Code
  extension metadata with the release.

## [v0.0.47] - 2026-09-21

### Changed

- Tracks `noyalib` 0.0.47 under the exact lockstep pin and aligns the VS Code
  extension metadata with the release.

## [v0.0.46] - 2026-09-20

### Changed

- Tracks `noyalib` 0.0.46 under the exact lockstep pin and aligns the VS Code
  extension metadata with the release.
- Reworked the README to the ecosystem template while retaining the complete
  editor configuration guide in `docs/README-REFERENCE.md`.

### Added

- Local comparison, benchmark-method, engineering-policy, and compliance-grade
  pages for the rendered manual.

## [v0.0.45] - 2026-09-18

### Changed

- Tracks `noyalib` 0.0.45. The core release fixes a leading comment
  anchoring on the value line rather than the key line, and a
  `cst::Document::set` guard that let a fragment shadow a sibling with a
  duplicate key. Both are edit-path defects the language server drives
  directly. The fixes arrive via the version pin; no source change.

  See the core crate's `CHANGELOG.md` for the full release notes.

## [v0.0.44] - 2026-09-17

### Changed

- Tracks `noyalib` 0.0.44. The core release fixes a serializer defect
  that moved a struct's fields up a level when it was wrapped in
  `SpaceAfter` or `Commented`, producing valid YAML that meant something
  else — the formatter writes through noyalib, so this matters here. The
  fix arrives via the version pin; no source change.

  See the core crate's `CHANGELOG.md` for the full release notes.


## [v0.0.43] - 2026-09-08

### Changed

- Lockstep release with noyalib 0.0.43: a hardening pass on the
  VS Code extension publish step. No local code change unless listed
  below.

## [v0.0.42] - 2026-09-08

### Changed

- Lockstep release with noyalib 0.0.42: the VS Code extension
  gains a publish path. No local code change unless listed below.

## [v0.0.41] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.41: the September GitHub
  Actions bumps, cherry-picked from Dependabot with authorship intact.
  No local code change unless listed below.

## [v0.0.40] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.40: this crate is now
  registered on bestpractices.dev and passing at 100%, and the README
  carries its badge. No local code change unless listed below.

## [v0.0.39] - 2026-09-07

### Changed

- Lockstep release with noyalib 0.0.39: fifteen spec-torture
  documents and the three parser defects they found. No local code
  change unless listed below.

## [v0.0.38] - 2026-09-06

### Added

- **The ultra-complex fixture opens with no diagnostics**
  (`tests/fixtures/ultra-complex/`). The README names and links the
  official yaml-test-suite.

### Changed

- Lockstep release with noyalib 0.0.38: the Scorecard pinned-dependency
  fixes across the family. No local code change unless listed below.

### Fixed

- **The VS Code extension builds with `npm ci` from a committed
  lockfile** (`editors/vscode/package-lock.json`, integrity hashes for
  every package), so the packaged `.vsix` is reproducible and Scorecard
  no longer reports the install as unpinned (alert #10). The lockfile is
  skipped by codespell.

## [v0.0.37] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.37: the line opened for the
  noyalib-wasm npm package gate repair (its 0.0.36 npm publish failed
  inside the gate under npm 12). No local code change unless listed
  below.

## [v0.0.36] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.36: stream parse errors located in
  the stream (core #408) and jsonschema 0.53 (core #405). No local code
  change unless listed below.

## [v0.0.35] - 2026-09-06

### Changed

- Lockstep release with noyalib 0.0.35: the 10/10 programme (formal
  budget proofs, a wasip2 build, scorecard hardening, the cookbook) and
  the family gaps closed in this cycle. No local code change unless
  listed below.

### Added

- A VS Code extension (`editors/vscode`): starts `noyalib-lsp` for YAML
  documents, a `noyalib.path` setting, a restart command, and a CI job
  that packages the `.vsix` on every push. The README previously named a
  marketplace listing that did not exist; it now describes the extension
  that does.

## [v0.0.34] - 2026-09-05

### Changed

- Lockstep release with noyalib 0.0.34: property tests for the emitter
  and path grammar, structure-aware and alloc-only fuzzing, the
  `arbitrary` feature, and an unterminated-verbatim-tag parser fix
  (core #396). No local code change unless listed below.
- yaml-test-suite conformance gate: `tests/yaml_test_suite.rs` drives all
  406 official cases through this crate's own entry point and CI runs it
  via the family's shared `yaml-test-suite` workflow, so the surface
  cannot drift from the core (which passes 406/406).

### Fixed

- Diagnostics and hover parse the buffer as a stream (`load_all_as`),
  so a valid multi-document file (`---`-separated) no longer receives
  a false "more than one document is not supported" error. Found by
  running the yaml-test-suite through the server: 19 valid stream
  cases were flagged. Hover on a stream reports the document count
  and the first document's type.

## [v0.0.33] - 2026-09-05

### Changed

- Repository hygiene for the family standard: the community files
  (code of conduct, governance, support, agent invariants, citation),
  `docs/ARCHITECTURE.md`, a rendered manual deployed to Pages, and a
  seed corpus replayed by CI on every push for the fuzz targets.
- Lockstep release with noyalib 0.0.33: bracket-quoted path segments
  (core #389), located duplicate-key errors (core #393), and serializer
  fixes for tag-like keys, non-printable characters, and block scalars
  (core #381, #391, #392). No local code change.

## [v0.0.32] - 2026-09-03

### Changed

- Lockstep release with noyalib 0.0.32: block sequence spans report
  their full extent (core #375). No local behaviour change.

## [v0.0.31] - 2026-09-03

### Changed

- **Repository layout, Phase 1 of the family structure plan**:
  `doc/` renamed to `docs/`, `DEVELOPMENT.md` added as the developer
  entry point, `.editorconfig` / `.markdownlint.yaml` /
  `.codespellrc` land with a per-push `docs-lint` CI gate consuming
  the core repo's shared-docs-lint.yml.

## [v0.0.30] - 2026-09-02

### Changed

- Lockstep release with noyalib 0.0.30 (exact serde_yaml location
  parity: tagged/anchored node spans anchor at their properties;
  the `custom-explicit-tag` contract case now pins `1:8:7`). No
  satellite-local changes.

## [v0.0.29] - 2026-09-01

### Added

- **CycloneDX SBOM in the release pipeline** (mirrors the core
  repo). Releases now emit a machine-readable CycloneDX 1.5
  `SBOM.cdx.json` — attested (SLSA), sigstore-signed, optionally
  GPG-signed, and attached to the GitHub Release — alongside the
  human-readable `SBOM.txt`, which was never a machine-readable
  SBOM format.

### Fixed

- **A GPG-less release could not publish.** The release asset list
  relied on `nullglob` to drop the `.asc` entries when GPG signing
  is skipped, but `artifacts/SBOM.txt.asc` was a literal path —
  `nullglob` only removes unmatched *patterns* — so
  `gh release create` failed on the missing file for any fork
  without the signing key. The entries are spelled as real globs
  now (mirrors the core repo's fix).

## [v0.0.28] - 2026-08-23

Lockstep release with the `noyalib` core. No changes in this crate; the
version moves so the `=0.0.28` pin resolves.

The core ships two correctness fixes around implicit nulls — inserting
over one appended a duplicate key, and a `:` at end of input was not
read as a value indicator. See the core's `CHANGELOG.md` for detail.

## [v0.0.27] - 2026-08-21

Lockstep release with `noyalib` 0.0.27. No behaviour change in this
crate, but the core carries one worth reading: only a **plain** `<<`
scalar is a merge key now — a quoted `"<<"`, and an alias resolving to
the string `<<`, are ordinary keys. A document relying on either
spelling to merge will stop merging, silently. See the core's
`CHANGELOG.md` for that and for @mathstuf's alias-resolution fix.

### Changed

- `noyalib` dependency pin `=0.0.26` -> `=0.0.27`, with both the
  `noyalib` and the self `cargo-vet` exemptions moved alongside it.
- Crate version -> 0.0.27.
- Lockfile refreshed against the published core; only `noyalib` moved.

## [v0.0.26] - 2026-08-20

Lockstep release with `noyalib` 0.0.26. No behaviour change in this
crate — see the core's `CHANGELOG.md` for @zoosky's wrapped-flow fix
(#294 / #296): a flow member alone on its line now takes the line with
it, so removing from a collection wrapped one member per line no longer
leaves a whitespace-only line behind.

### Changed

- `noyalib` dependency pin `=0.0.25` -> `=0.0.26`, with the matching
  `cargo-vet` exemption moved alongside it.
- Crate version -> 0.0.26.
- Lockfile refreshed against the published core; only `noyalib` moved.

## [v0.0.25] - 2026-08-20

Lockstep release with `noyalib` 0.0.25. No behaviour change in this
crate — see the core's `CHANGELOG.md` for the four CST editor fixes
contributed by @zoosky (#283, #285, #288, #290), `remove` refusing an
alias-valued entry instead of silently doing nothing, and the
differential-fuzz invariant correction.

### Changed

- `noyalib` dependency pin `=0.0.24` -> `=0.0.25`, with the matching
  `cargo-vet` exemption moved alongside it.
- Crate version -> 0.0.25.
- Lockfile refreshed against the published core; only `noyalib` moved.

## [v0.0.24] - 2026-08-19

Lockstep release with `noyalib` 0.0.24. No behaviour change in this
crate — see the core's `CHANGELOG.md`: `remove` now takes a sole entry's
head comment with it (#280), plus a dependency consolidation.

### Changed

- `noyalib` dependency pin `=0.0.23` -> `=0.0.24`, with the matching
  `cargo-vet` exemption moved alongside it.
- Crate version -> 0.0.24.
- Lockfile refreshed against the published core; only `noyalib` moved.

### Fixed

- Release assets now include the detached `.asc` signatures. The signing
  step produced them and `upload-artifact` carried them, but the
  `gh release create` call named every asset explicitly and omitted
  them, so they never reached the release. noyalib v0.0.24 shipped
  without signatures for this reason; the list is now a `nullglob`
  array, so the entries disappear when signing is skipped rather than
  failing the release.

## [v0.0.23] - 2026-08-16

Lockstep release with `noyalib` 0.0.23. No behaviour change in this
crate — see the core's `CHANGELOG.md` for what 0.0.23 carries: `remove`
extended to flow members and sole entries (closing #221), and
`swap_items` / `move_item` exchanging whole entries so comments travel
with the item they document (#269).

### Changed

- `noyalib` dependency pin `=0.0.22` -> `=0.0.23`, with the matching
  `cargo-vet` exemption moved alongside it.
- Crate version -> 0.0.23.
- Lockfile refreshed against the published core. Only `noyalib` moved —
  no new transitive dependencies, and no broad `cargo update`.

## [v0.0.22] - 2026-08-13

Lockstep release with `noyalib` 0.0.22. No behaviour change in this
crate — see the core's `CHANGELOG.md` for what 0.0.22 carries (CRLF-aware
CST splices, #261).

**On the version jump.** The published sequence for this crate goes
`0.0.18 → 0.0.22`. `0.0.19` was prepared on a release branch but never
tagged or published; `0.0.20` and `0.0.21` were core-only releases that
the satellites did not follow. Lockstep resumes here.

### Changed

- `noyalib` dependency pin `=0.0.18` → `=0.0.22`, with the matching
  `cargo-vet` exemption moved alongside it.
- Crate version → 0.0.22.

### Security

- Dropped the stale `RUSTSEC-2026-0173` ignore from `deny.toml`.
  `cargo-deny` reported it as `advisory-not-detected`: `proc-macro-error2`
  is not in this crate's graph on any platform, because it reaches
  `noyalib` only through the optional `validator` feature, which this
  crate does not enable. A stale ignore is not inert — it would have
  silently swallowed the advisory if a `validator`-enabled path were added
  later.

> **Undocumented gap.** `v0.0.17` and `v0.0.18` were released without
> entries here. Their contents are covered by the core's release notes for
> those versions.

## [v0.0.16] - 2026-07-22

Lockstep release with `noyalib` 0.0.16. Contains one **user-facing bug
fix**: document formatting never actually worked.

### Fixed

- **`textDocument/formatting` was a silent no-op.** `full_document_edits`
  derived the formatted text from `cst::parse_document(text).to_string()`.
  That round-trip is byte-faithful by design — it reproduces the source
  exactly — so `formatted == text` held for every parseable document, the
  server always returned an empty `TextEdit[]`, and *no editor ever saw a
  formatting change*. The implementation now calls `noyalib::cst::format`,
  which normalises whitespace while preserving comments.

  Anyone who concluded that "Format Document" was broken against a YAML
  file was correct; it was. No configuration or client-side workaround was
  ever needed, and none should be kept.

  The defect was pinned by the test suite rather than caught by it:
  `tests/format_coverage.rs` described the edit-building code as
  unreachable and asserted the empty result as a "round-trip-empty
  contract". That test now asserts the opposite — non-canonical input must
  produce exactly one whole-document edit — so the no-op cannot return
  unnoticed.

### Changed

- **MSRV 1.85.0 → 1.86.0**, matching the `noyalib` core floor. This is the
  lowest toolchain the crate can be **built and tested** on: `criterion
  0.8` (the benchmark dev-dependency) declares `rust-version = 1.86`, so
  `cargo check --all-targets` and the bench suite fail on 1.85
  (`criterion@0.8.2 requires rustc 1.86`), though `cargo check --lib`
  still builds. We publish the number we verify. If you consume only the
  library on 1.85, v0.0.15 remains available.
- `noyalib` dependency pin `=0.0.15` → `=0.0.16`.

### Internal

- Test coverage for `src/format.rs` rose from 46.48% to 100% of regions
  (47.22% → 100% of lines) as a direct consequence of the fix: the
  edit-construction path was previously unreachable, not merely untested.
  Crate totals are now 95.58% regions / 97.40% functions / 95.54% lines.
