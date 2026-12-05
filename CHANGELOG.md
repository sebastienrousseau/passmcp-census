<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau <sebastienrousseau@users.noreply.github.com> -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Changelog

All notable changes are documented here, in the format of
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions move by
0.0.1 a release, in lockstep with the rest of the passmcp family.

## [0.0.11] - 2026-12-03

In lockstep with passmcp 0.0.11. The census still runs passmcp v0.0.10,
the release the Makefile pins, so the method is unchanged; no census
edition is published in this release.

### Added

- **ClusterFuzzLite fuzzes every pull request.** `FuzzListing` (the
  registry page selection) and `FuzzSummarise` and `FuzzTail` (the
  report reader) are built with libFuzzer and AddressSanitizer
  (`.clusterfuzzlite/`) and fuzzed for five minutes per pull request
  (`cflite_pr.yml`); before, `go test` only replayed their seeds. The
  actions are pinned by commit and the OSS-Fuzz builder image by digest,
  and `DEVELOPMENT.md` records them.

### Changed

- **The manual's build lock moves**: `pymdown-extensions` 13.1.2 (from
  12.3), `certifi` 2026.11.20 (from 2026.10.23) and `mkdocs-material`
  9.8.2 (from 9.8.0), raised in `docs/requirements.in`
  ([#23](https://github.com/sebastienrousseau/passmcp-census/pull/23),
  [#24](https://github.com/sebastienrousseau/passmcp-census/pull/24),
  [#25](https://github.com/sebastienrousseau/passmcp-census/pull/25)).
- **GitHub Actions updated**: `actions/setup-go` 7.1.0,
  `github/codeql-action` 4.39.5, `DavidAnson/markdownlint-cli2-action`
  25.1.0 and `ossf/scorecard-action` 2.6.0, pinned by commit
  ([#27](https://github.com/sebastienrousseau/passmcp-census/pull/27)).

### Security

- **Go 1.26.11 is the minimum toolchain**, from 1.26.9. The `go`
  directive moves so no build resolves a standard library affected by
  GO-2026-6809 (`crypto/x509`, fixed in 1.26.10) or GO-2026-6859
  (`net/http`, fixed in 1.26.11). govulncheck reported both as reachable
  from this module under 1.26.9.

## [0.0.10] - 2026-11-13

The census now runs passmcp v0.0.10; no census edition is published in
this release.

### Changed

- **In lockstep with passmcp 0.0.10.** passmcp-census is released at the
  family's version, and `README.md` lists the 15-repository family
  manifest including the six Apache-2.0 MCP language SDK satellites.
- **Method**: passmcp is pinned at v0.0.10 (was v0.0.9). The flags the
  census passes, the number of requests and the report fields it reads
  are unchanged (schema version 1, 139 checks in all). In the `catalog`
  phase, `catalog.toxic_combination` excludes closed-world bundled-fixture
  readers (`readOnlyHint: true`, `openWorldHint: false`, no path, file or
  URL schema parameter, explicit bundled-fixture description), and
  `catalog.tools.annotation_honesty` accepts read-only inspection and
  simulation `run_*` and `execute_*` tools while still failing mutating
  command, script and migration tools. Recorded in the methodology's
  [method history](docs/methodology.md#method-history).

## [0.0.9] - 2026-11-12

The census now runs passmcp v0.0.9; no census edition is published in
this release. passmcp-census was not tagged at 0.0.8; it moves from
0.0.7 to the family's version.

### Changed

- **In lockstep with passmcp 0.0.9.** passmcp-census is released at the
  family's version.
- **Method**: passmcp is pinned at v0.0.9 (was v0.0.7). The flags the
  census passes and the report fields it reads are unchanged. In the
  phases the census runs, `protocol.unknown_resource` (SEP-2164, 139
  checks in all) adds one read-only `resources/read` check when
  `capabilities.resources` is declared, capability gating skips
  `protocol.invalid_params` and `protocol.unknown_tool` when
  `capabilities.tools` is undeclared and selects a declared list RPC on
  stateless first contact, and `catalog.cache_hints` checks SEP-2549
  `ttlMs` and `cacheScope` across declared list endpoints on
  `2026-07-28`. Recorded in the methodology's
  [method history](docs/methodology.md#method-history).
- **Manual**: built with `mkdocs-material` 9.8.0 (was 9.7.7),
  `pymdown-extensions` 12.3 (was 12.2), and `certifi` floored at
  2026.10.23 (fixing GHSA-6q48-6c7w-9gw2 / PYSEC-2026-4320) in the
  hash-locked `docs/requirements.txt`
  ([#9](https://github.com/sebastienrousseau/passmcp-census/pull/9),
  [#16](https://github.com/sebastienrousseau/passmcp-census/pull/16),
  [#17](https://github.com/sebastienrousseau/passmcp-census/pull/17)).
- **CI**: `actions/checkout` 7.0.1, `actions/upload-pages-artifact`
  5.0.0, `actions/deploy-pages` 5.0.1,
  `DavidAnson/markdownlint-cli2-action` 25.0.0, and
  `github/codeql-action` 4.39.3
  ([#16](https://github.com/sebastienrousseau/passmcp-census/pull/16),
  [#18](https://github.com/sebastienrousseau/passmcp-census/pull/18)).

## [0.0.7] - 2026-10-17

The census now runs passmcp v0.0.7; no census edition is published in
this release. passmcp-census was not released at 0.0.6; it moves from
0.0.5 to the family's version.

### Changed

- **In lockstep with passmcp 0.0.7.** passmcp-census is released at the
  family's version.
- **Method**: passmcp is pinned at v0.0.7 (was v0.0.5). Its `check`
  flags and the report fields the census reads are unchanged. On a
  server that speaks a stateless revision,
  `protocol.deprecated_features` now asks for `initialize` as a
  handshake, which can move that check between warn and pass. Recorded
  in the methodology's
  [method history](docs/methodology.md#method-history).
- **Go 1.26.9 or later** (was 1.26.8). govulncheck finds nine
  vulnerabilities in the Go 1.26.8 standard library that the census
  reaches, in `net/http`, `net/textproto` and `crypto/tls`
  (GO-2026-6603, 6605, 6607, 6608, 6610 to 6613 and 6617); Go 1.26.9
  fixes all of them. The README badge and requirements follow `go.mod`.
- **`make docs-lock` regenerates the manual's hash-locked
  requirements,** with the pip-compile invocation passmcp uses.
  `docs/requirements.in` named no command and claimed a lock identical
  to passmcp's that had already drifted.
- **Manual**: built with pymdown-extensions 12.2 (was 12.1), in the
  hash-locked `docs/requirements.txt`
  ([#6](https://github.com/sebastienrousseau/passmcp-census/pull/6)).
- **CI**: `github/codeql-action` 4.38.3 (was 4.38.2) and
  `ossf/scorecard-action` 2.5.0 (was 2.4.4)
  ([#7](https://github.com/sebastienrousseau/passmcp-census/pull/7)).

### Fixed

- **The method history records what passmcp v0.0.5 changed.** Its row
  said only that flags and report fields were unchanged; v0.0.5 also
  records an unevidenced pass as info, which moves
  `catalog.tools.output_schema` from pass to info on the demo's
  servers. Found by running the demo edition with v0.0.4 and v0.0.5.

## [0.0.5] - 2026-10-12

The census now runs passmcp v0.0.5; no census edition is published in
this release.

### Changed

- **In lockstep with passmcp 0.0.5.** passmcp-census is released at the
  family's version.
- **Method**: passmcp is pinned at v0.0.5 (was v0.0.4). Its `check`
  flags and the report fields the census reads are unchanged.

## [0.0.4] - 2026-09-30

The census now runs passmcp v0.0.4; no census edition is published in
this release.

### Added

- **A README demo**, rendered from `.github/demo.tape` by `make demo`: a
  census run against a local registry of three example servers, then the
  aggregated tables, with the protocol failures counted.

### Changed

- **In lockstep with passmcp 0.0.4.** passmcp-census is released at the
  family's version.
- **Method**: passmcp is pinned at v0.0.4 (was v0.0.3). Its `check`
  flags and the report fields the census reads are unchanged. Five new
  checks in the phases the census runs add rows to the check table, three
  of them with one more read-only request each, and a server on MCP
  2024-11-05 is now graded instead of stopping at the handshake. Recorded
  in the methodology's
  [method history](docs/methodology.md#method-history).

## [0.0.3] - 2026-09-30

The census now runs passmcp v0.0.3; no census edition is published in
this release.

### Added

- **Fuzz targets** for the two parsers that read untrusted input:
  `FuzzSummarise` checks that a passmcp report, whatever it holds, yields
  only check ids and phase names in passmcp's form and known statuses,
  so no server-chosen text reaches a table; `FuzzTail` checks the bound
  on kept error text; `FuzzListing` checks that every endpoint a registry
  page selects is a remote HTTP endpoint with a bare http(s) URL, and
  that each URL is checked once.

### Changed

- **Manual**: built with pymdown-extensions 12.1 (was 12.0.1), in the
  hash-locked `docs/requirements.txt`.
- **Method**: passmcp is pinned at v0.0.3 (was v0.0.2). Its `check`
  flags and the report fields the census reads are unchanged; a server
  whose list cursors loop now fails the catalogue phase with a named
  error instead of running to the timeout. Recorded in the methodology's
  [method history](docs/methodology.md#method-history).

## [0.0.2] - 2026-09-29

The first release. passmcp-census was never tagged at 0.0.1; it joins the
family at the family's current version.

### Added

- **`passmcp-census list`**: reads the MCP Registry's v0 servers API
  (`version=latest`) and selects the remote endpoints the way
  passmcp-registry does, less templated URLs, URLs carrying credentials,
  endpoints that need user-supplied headers, duplicate URLs and excluded
  servers. It contacts no MCP server.
- **`passmcp-census run`**: checks each selected endpoint with a released
  passmcp, phases net, discovery, handshake, protocol and catalog only,
  `--auth none`, an empty passmcp configuration and no `PASSMCP_`
  variables; bounded concurrency, ten seconds between checks on one host,
  one request a second within a check, and a deadline per endpoint.
- **`passmcp-census aggregate`**: turns a run into the published dataset -
  outcome, listing, phase, check, transport and authorization-scheme tables
  as CSV, `census.json` and a Frictionless `datapackage.json` - with no
  server identified.
- The methodology, the disclosure log, a rendered manual, decision records
  and the family's repository files.

### Changed

- **Method**: a census runs passmcp v0.0.2 (`PASSMCP_VERSION`), moved
  from v0.0.1 during development so the census requires the newest
  released passmcp. The flags the runner passes and the report fields it
  reads are unchanged in v0.0.2; its one engine change rewords the detail
  of `protocol.id_echo`, which the census does not read. No edition was
  run at v0.0.1 ([methodology](docs/methodology.md#method-history)).

No census edition is published in this release.
