<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau <sebastienrousseau@users.noreply.github.com> -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Methodology

This page states exactly what a census edition measures. A change to
anything here changes what an edition means, and is recorded in the
CHANGELOG.

## Selection

`passmcp-census list` (and the first step of `run`) reads the registry's
v0 servers API, 100 entries a page, asking for the latest version of each
server only (`version=latest`). Every entry is still checked client-side:
an entry counts as current when its official metadata says `isLatest` and
its status is `active` (or absent). This is the selection
[passmcp-registry](https://github.com/sebastienrousseau/passmcp-registry)
documents. From the current entries' remote endpoints, these are set aside,
and counted by reason in `listing.csv`:

| Reason | Why |
|---|---|
| not a remote HTTP transport | only `streamable-http` and `sse` are checked |
| templated URL | the user fills it in; there is nothing to connect to |
| not an http(s) URL | |
| URL carries credentials | never sent anywhere |
| requires headers the user supplies | an anonymous client cannot connect |

Then each URL is kept once, however many servers list it (`duplicates`),
and servers on the [exclusion list](disclosure-log.md#exclusions) are
dropped (`excluded`). The unit of the census is a distinct endpoint URL.

## What runs

Each endpoint is checked by the passmcp release pinned in the Makefile
(`PASSMCP_VERSION`, v0.0.10), with:

```sh
passmcp check <url> --phases net,discovery,handshake,protocol,catalog \
  --auth none --output json --no-color --log-level error --rps 1 --timeout 20s \
  --user-agent "passmcp-census/<version> (+https://github.com/sebastienrousseau/passmcp-census)"
```

passmcp runs with `PASSMCP_CONFIG` naming an empty configuration file and
with every `PASSMCP_` environment variable removed, so no profile or
exported secret can add a credential or allow a mutation.

- **No tool is called.** The execution, performance and resilience phases
  call tools or hold sessions open, and the auth phase presents a made-up
  credential; none of them runs.
- **Slowly.** Four endpoints are checked at once; checks against one host
  start at least ten seconds apart; passmcp makes at most one request a
  second within a check, and `run` refuses a rate above two.
- **Bounded.** Each endpoint has a three-minute deadline; one that runs
  out is recorded as a timeout.

## Reduction

passmcp's exit status 0 or 2 with a JSON report (schema version 1) is an
outcome of `report`; any other exit, or output that is not such a report,
is `error`; the deadline is `timeout`. A report is reduced to:

- one status per phase, as passmcp reports it;
- one status per check id: a check that produced several findings (one
  per tool, say) counts once, at its worst status, in the order
  fail > warn > pass > info > skip. A computed id (`auth.source.<field>`)
  counts as its family; an id not of passmcp's form counts as
  `unrecognised`, so server-chosen text never becomes a row;
- an authorization scheme, from what passmcp observed without credentials:
  `none` (the server did not ask), `oauth` (it asked and advertised OAuth
  metadata), `other` (it asked and advertised none), `unreached`;
- whether the run was blocked before the later phases.

## Tables

Every table is one-dimensional: no table crosses two attributes, so no row
can narrow to a single server.

| File | Rows | Rate |
|---|---|---|
| `outcomes.csv` | report, error, timeout | share of endpoints checked |
| `listing.csv` | each selection stage and skip reason | — |
| `by-phase.csv` | each phase, counting reports by status | `fail_rate` = fail / (pass + warn + fail) |
| `by-check.csv` | each check id, counting reports by status | as above |
| `by-transport.csv` | each transport, counting every endpoint by outcome | `failure_rate` = reports with any failing check / reports |
| `by-auth.csv` | each authorization scheme, counting reports | as above |

A rate over nothing is empty, not zero. Rates are rounded to four decimal
places. `census.json` holds every table and the run's metadata;
`datapackage.json` describes the files as a
[Frictionless Data Package](https://specs.frictionlessdata.io/data-package/).

## Metadata

Each edition records the passmcp version the binary reported, the registry
and its snapshot start and finish, the run's start, finish and duration,
every parameter above, the passmcp command line, whether the run was
complete, and the reproduction command (`make census EDITION=<edition>`).

## What a figure is not

- Not a score. passmcp's score weighs the phases a census does not run.
- Not a verdict about any server. It is how many endpoints showed a
  property to an anonymous client on the day of the run.
- Not comparable across passmcp versions without reading both methods.

## Method history

Each change to the pinned passmcp release or to anything above, with the
passmcp-census release that made it. The [CHANGELOG](https://github.com/sebastienrousseau/passmcp-census/blob/main/CHANGELOG.md)
records the same changes.

| Release | Change | Effect on the figures |
|---|---|---|
| 0.0.2 | passmcp pinned at v0.0.2, moved from v0.0.1 during development | None expected: v0.0.2 accepts the same flags and writes the same report fields (schema version 1). Its one engine change rewords the detail text of `protocol.id_echo`, which the census does not read; the check's status is unchanged. No edition was run at v0.0.1. |
| 0.0.3 | passmcp pinned at v0.0.3 | `check --help` is identical to v0.0.2's and the report fields the census reads are unchanged. One outcome can differ: a server whose list cursors loop now fails the catalogue phase with a named error instead of running to the timeout. |
| 0.0.4 | passmcp pinned at v0.0.4 | `check --help` is identical to v0.0.3's and the report fields the census reads are unchanged (schema version 1). Five checks in the phases the census runs are new, so the check table gains rows and a phase's status can change: `protocol.notification_ack`, `protocol.content_type`, `protocol.missing_session`, `catalog.tools.schema_valid` and `catalog.tools.order`. `protocol.content_type`, `protocol.missing_session` and `catalog.tools.order` each send one more read-only request (a liveness call, a `ping` without the session id, a second `tools/list`), so a check can make up to three more requests at the same rate. Outcomes can differ: a server that negotiates MCP 2024-11-05 is graded, with a warning on `handshake.protocol_version`, where it used to stop at the handshake; `discovery.first_contact` names the old HTTP+SSE transport where it used to report an opaque HTTP error; and a server on 2025-03-26 has `catalog.tools.output_schema` skipped instead of judged. |
| 0.0.5 | passmcp pinned at v0.0.5 | passmcp pinned at v0.0.5 in lockstep with the ecosystem; check flags and report fields are unchanged. One outcome can differ: v0.0.5 records a pass that made no request and cited no evidence as info, not pass ([passmcp ADR 0002](https://github.com/sebastienrousseau/passmcp/blob/main/docs/adr/0002-findings-cite-requests.md)), so a check that passed that way is counted as info. Against the README demo's three example servers this moves `catalog.tools.output_schema` from pass to info, and no other check changes. |
| 0.0.7 | passmcp pinned at v0.0.7 (was v0.0.5), by way of v0.0.6 during development | `check --help` is identical to v0.0.5's and v0.0.6's, and the report fields the census reads are unchanged. v0.0.6 changes passmcp's styled help and the timeout of `passmcp explain`, and nothing in its probes or report. v0.0.7 changes one check the census runs: on a server that speaks a stateless revision, `protocol.deprecated_features` asks for `initialize` the way a client that negotiated down would (a handshake revision, with no `_meta`, protocol-version header or session) instead of in the stateless dialect, so that check can move between warn and pass. A server that serves both generations and declares its handshake revisions now passes where it had a warning. The number of requests is unchanged, and a server on a handshake revision still has the check skipped. v0.0.7's change to `protocol.malformed_json` applies over stdio only, which the census does not use, and its redaction changes touch evidence text the census does not read. The README demo's edition writes the same tables under v0.0.6 and v0.0.7. |
| 0.0.9 | passmcp pinned at v0.0.9 (was v0.0.7) | The flags the census passes and the report fields it reads are unchanged (schema version 1). passmcp v0.0.8 adds `--html-assets` and ages `report.ocsf.json` under `--retain`, neither of which the census uses. passmcp v0.0.9 makes three changes in the phases the census runs: `protocol.unknown_resource` (SEP-2164, 139 checks in all) sends one read-only `resources/read` for `passmcp://no-such-resource` when `capabilities.resources` is declared and is skipped otherwise, adding a row to `by-check.csv` and at most one more request at the same rate; on a server that does not declare `capabilities.tools`, `protocol.invalid_params` and `protocol.unknown_tool` are skipped instead of calling `tools/call` (where `-32601 Method not found` previously counted `protocol.unknown_tool` as pass), and stateless first contact picks a list RPC the server declared rather than hardcoding `tools/list`; and on `2026-07-28`, `catalog.cache_hints` checks SEP-2549 `ttlMs` and `cacheScope` across declared `tools/list`, `resources/list` and `prompts/list` responses (warning when absent or incomplete, failing on negative `ttlMs` or an unknown `cacheScope`). |
| 0.0.10 | passmcp pinned at v0.0.10 (was v0.0.9) | The flags the census passes, the number of requests and the report fields it reads are unchanged (schema version 1, 139 checks in all). Two checks in the `catalog` phase refine when a tool triggers a finding: `catalog.toxic_combination` no longer counts a tool marked `readOnlyHint: true` and `openWorldHint: false` as an arbitrary untrusted-content reader when its schema has no path, file or URL parameter and its description explicitly names bundled or in-package fixtures (`bundled`, `built-in`, `in-package`, `preloaded`); and `catalog.tools.annotation_honesty` accepts read-only inspection and simulation `run_*` and `execute_*` tools (`run_readiness_check`, `run_sandbox_scenario`, `execute_query`) while continuing to fail mutating command, script and migration tools (`run_command`, `run_migration`, `execute_script`). `catalog.tools.idempotency` pluralizes its detail text and `telemetry.Redactor.KeepIdentifier` preserves server and listed catalogue names in evidence text, neither of which the census reads. |
