# Developing & integrating

This document covers `hochwasserzentralen-cli` as a **TypeScript library**, plus
its architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`hochwasser`) and a typed API client
(`HochwasserzentralenClient`) for the official **LHP-PublicAPI v1**
(`https://api.hochwasserzentralen.de/public/v1`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed alert areas, stations, CAP blocks and envelopes.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only, no auth** — the LHP-PublicAPI needs no key; this client only reads.

## The API choice (read this before touching endpoints)

This repo wraps the **official LHP-PublicAPI v1** announced by the LHP:

- Base URL: `https://api.hochwasserzentralen.de/public/v1`
- Two GET endpoints: `/data/alerts` (regional flood alerts, optional `cap=true`
  CAP detail) and `/data/stations` (flood classification at ~1600 gauges;
  1573 on 2026-09-15).
- Content negotiation: `Accept: application/geo+json` (server default),
  `application/json`, `text/xml`; `Accept-Language: de` (default) or `en`.
- A **test system** with fixed canned data lives at
  `https://api.hochwasserzentralen.de/public/v1/test` (exported as
  `TEST_BASE_URL`; reach it via `--base-url`). It always has active alerts —
  useful because the production `/data/alerts` is often (happily) empty.

**The legacy bundesAPI endpoints are defunct.** The
`www.hochwasserzentralen.de/webservices/*.php` endpoints documented by
bundesAPI/hochwasserzentralen-api return empty responses (verified 2026-07-13).
Do **not** wrap them; this repo intentionally targets only the official
PublicAPI.

**Representation quirk (important):** this client always requests
`Accept: application/json` — the *plain* JSON representation — and the two
endpoints flatten differently (verified live 2026-07-13):

- `/data/alerts` items keep their GeoJSON-Feature form even in plain JSON
  (`type: "Feature"` + `geometry` + flattened alert fields, list under `data`).
- `/data/stations` items are **flat**: `coordinates` and the properties sit
  directly on the item — no `geometry`/`properties`/`style` wrapper, list under
  `data`. The wrapped Feature form (under `features`) only appears in the
  `application/geo+json` representation.

**Cache mix-up (upstream, transient).** Responses carry
`Cache-Control: max-age=60` but `Vary: Accept-Encoding` only, and a cache in
front of the API serves one representation for all `Accept` and
`Accept-Language` values of a URL. So a request for `application/json` can get
the `application/geo+json` body (seen live 2026-09-15: `Content-Type:
application/geo+json`, `Age: 21`), and `Accept-Language: en` can get `lang: "de"`.
`assertDataArray` in [`packages/client/src/client.ts`](packages/client/src/client.ts) turns the
first case into a `HochwasserzentralenParseError` that says so and suggests a
retry; the client does not convert the GeoJSON body.

The types in [`packages/client/src/types.ts`](packages/client/src/types.ts) model the plain-JSON
shapes. The CLI's `--geojson` flag does **not** switch the Accept header — it
rebuilds a `FeatureCollection` locally via
[`packages/client/src/geojson.ts`](packages/client/src/geojson.ts), which lets `--water` /
`--min-class` filter first and lets the export carry the CC-BY attribution
foreign members.

**ETag / caching (future work).** The API supports `ETag` /
`If-None-Match` / `304 Not Modified` server-side. This client does not implement
conditional requests or caching yet — a polling consumer could cut traffic
substantially by sending `If-None-Match`. Noted as future work; the door is open
via `EngineOptions.defaultHeaders`.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
hochwasser --help
```

## Library usage

```ts
import {
  HochwasserzentralenClient,
  HochwasserzentralenApiError,
  TEST_BASE_URL,
  stationsToGeoJson,
} from "@maschinenlesbar.org/hochwasserzentralen-cli";

const client = new HochwasserzentralenClient(); // defaults to the production API

const alerts = await client.alerts({ states: ["BY", "SN"], cap: true });
console.log(alerts.updated, alerts.data.length); // show the data timestamp (CC BY)

const stations = await client.stations({ states: ["BE"], lang: "en" });
const overview = await client.situation({ states: ["BY", "HH"] }); // what `hochwasser situation` prints
// what `hochwasser stations --min-class 1 --water elbe` prints: the same folding,
// null classes dropped, an off-scale class a HochwasserzentralenParseError
const flooding = await client.stations({ minClass: 1, water: "elbe" });

const fc = stationsToGeoJson(stations); // valid FeatureCollection, [lon, lat]

const demo = new HochwasserzentralenClient({ baseUrl: TEST_BASE_URL }); // canned data

try {
  await client.stations({ states: ["XX"] });
} catch (err) {
  if (err instanceof HochwasserzentralenApiError) console.error(err.status, err.detail);
}
```

### Client options

All fields are optional, and a field given as `undefined` means its default, as an omitted
one does (every optional field of the exported option and parameter types is `?: T |
undefined`, so `{ baseUrl: process.env.X }` compiles under `exactOptionalPropertyTypes`;
`packages/client/test/types.test.ts` checks it). The values below are illustrative overrides, **not**
defaults (defaults are `maxRetries: 2`, `maxResponseBytes: 100 MiB`,
`timeoutMs: 30_000`).

```ts
new HochwasserzentralenClient({
  baseUrl: "https://api.hochwasserzentralen.de/public/v1",
  timeoutMs: 15_000,
  maxRetries: 3,              // 429 / 503 retried; Retry-After honoured (capped at 30 s)
  maxResponseBytes: 50 << 20, // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",
  transport: customTransport, // inject your own HTTP transport
});
```

The numeric options must be integers in range — `timeoutMs` 0..2³¹−1,
`maxRetries` 0..10 (`MAX_RETRIES`), `retryDelayMs` 0..30 000
(`MAX_RETRY_AFTER_MS`), `maxResponseBytes` 0..`Number.MAX_SAFE_INTEGER` — a base
URL must be a non-blank http(s) URL, `http://` or `https://` and the host (WHATWG repairs `http:host`
and `http:///host` silently), without a query or fragment, a backslash (where WHATWG ends the
host), surrounding whitespace,
control characters or a `%` in its userinfo that isn't an escape (write `%25`) (`validateBaseUrl`,
`baseUrlProblem`; the CLI's `--base-url` uses the same rule; requests go to the base URL as
WHATWG parses it, host lower-cased and a default port dropped); `userAgent` and every
`defaultHeaders` value must be non-blank Latin-1 without control characters (tab
allowed; only an omitted `userAgent` selects the default `hochwasserzentralen-cli`),
and header names RFC 9110 tokens (`assertHeaderValue`, `headerValueProblem`,
`headerNameProblem`); otherwise the constructor throws.
The options object, each method's parameter object and `filterStations`' filter take only
their documented keys (`ENGINE_OPTION_KEYS`; `states`/`cap`/`lang` for `alerts()`,
`states`/`lang`/`water`/`minClass` for `stations()`, `states`/`lang` for `situation()`,
`water`/`minClass` for the filter): a misspelled or unknown key (`timeout`, `States`,
`minclass`, a `__proto__` from `JSON.parse`) throws a `HochwasserzentralenValidationError`
naming it (`knownKeysProblem`) instead of being ignored. `cap` must be a boolean.
`alerts()`/`stations()`/`situation()` reject a `states` that is not an array of strings and a
`lang` other than `de`/`en` before any request, and `stations()` a non-string `water` or one
`textProblem` refuses (blank, only invisible characters or combining marks, a control or format
character such as a soft hyphen, a lone surrogate) and a `minClass` that is not an integer from
-1 to 4. Each state code is a token (`tokenProblem`: not blank, no control or format character,
no half character; sent as `normalizeToken`, trimmed and NFC, upper-cased), and a list with an
empty item (`["BY", ""]`, `--states BY,,SN`) is refused, never shortened (`listProblem`, naming
`item i of n`). The rules (`textProblem`, `tokenProblem`, `listProblem`, `splitList`,
`normalizeText`, `normalizeToken`) are exported. Both are
`HochwasserzentralenValidationError` — a configuration mistake, never a
`HochwasserzentralenNetworkError`, which is kept for transport failures (including the
default transport's per-hop scheme check).

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/hochwasserzentralen-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/hochwasserzentralen-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/hochwasserzentralen-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { HochwasserzentralenClient } from
  "@maschinenlesbar.org/hochwasserzentralen-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/hochwasserzentralen-client/internal/engine`) for
  what the CLI needs beyond that; `"./test/*"` reaches the client's test helpers and
  fixtures from the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # envelopes, AlertArea / Station / CAP shapes, state codes, lhpClass names
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff (Retry-After aware), JSON decoding, error mapping
    errors.ts    # Hochwasserzentralen{Error,ApiError,NetworkError,ValidationError,ParseError}
    validate.ts  # the Problem type + assertValid: input rules shared by library and CLI
    geojson.ts   # pure plain-JSON -> FeatureCollection converters (alerts + stations)
    stations.ts  # pure /data/stations transforms: stationClass, filterStations, aggregateSituation
    client.ts    # HochwasserzentralenClient — alerts() / stations() / situation() over the engine
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr), the -o file seam (OutputFiles, nodeFiles), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers (states! min-class!), global-option resolver, JSON/GeoJSON renderers
    commands/    # data.ts — alerts / stations / situation (rendering the library's results)
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Printing JSON.** `renderJson`/`renderGeoJson` (`shared.ts`) pretty-print by default. An answer
that can't be printed is an `OutputError` (exit 1, an ERROR of `hochwasser.output`, as in the kit)
that names the cause: `The answer is nested too deeply to pretty-print.` (the recursion overflows
the stack) or `The answer is too large (more than 536870888 characters of JSON) to pretty-print.`
(past V8's longest string); `; try --compact` is added only when the compact form of this very
answer prints (probed, not assumed: on Node 22 and 24 the compact printer overflows at the same
depth). `--compact` takes V8's fast path (`JSON.stringify(value)`)
unless the answer holds a string or key of 64 Mi characters or more (`holdsHugeString`, an
iterative, allocation-free walk): on Node 26
the fast path aborts the process on a ~250 MB string from JSON.parse, while the gap path
(`JSON.stringify(value, null, "")`, the same text) prints it; the fast path stays the default
because on Node 26 only it prints very deep nesting. `escapeControlChars` (DEL, C1 and the bidi
controls as `\uXXXX`) measures its output first, so one past V8's longest string is `The answer is
too large to print (N characters once its control characters are escaped).`, and then builds it in
chunks of 64 Ki characters joined once, so 100 MB of DEL characters stay within memory.

**Closed pipes.** The bin shim installs `handleOutputErrors()` (`io.ts`) before `run()`:
an EPIPE on stdout (`| head`, a `jq` that exits early) exits 0 quietly; an EPIPE on
stderr is ignored, so a failed run keeps its own exit code (`2>&1 | true` used to turn a
usage error into 0); any other stdout write error is an ERROR record of
`hochwasser.output` (`Could not write to stdout: …`, in the format argv asks for:
`processLogger`) and exits 1; any other stderr error exits 1.
`apps/cli/test/conformance-p7-pipes-exit-codes.test.ts` runs the built bin for both.
When stdout is a regular file (`> out.json`), `defaultIO.out` writes every byte itself
(`stdoutWriter`, `writeAll`): Node's stream took a short write (a file-size limit, a full disk)
as success, so the file was cut with exit 0 and nothing on stderr. A failure (EFBIG, ENOSPC) is
emitted as stdout's `error`, so it is `Could not write to stdout: …` and exit 1 as above. Pipes and
terminals go through the stream as before. P26 checks it under `ulimit -f`.

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole program can be
  driven in-process by tests with a mocked client and captured output — no subprocesses.
- **Redirects are NOT followed** — a 3xx surfaces as a `HochwasserzentralenApiError`
  whose message and `location` name the target (`HTTP 302 for GET <url>: redirect to <target>
  not followed`; resolved, userinfo redacted, sanitised), CLI exit 1 with a hint: from the
  LHP's own host "the service may be offline or have moved" (the 2026-10-21 outage redirected
  every request to an "offline" page), from any other `--base-url` "check --base-url"
  (`redirectHint` in `run.ts`). The canonical host answers directly; since no redirect
  is ever followed, credential headers can never leak across hosts (this client
  is keyless anyway).
  A custom transport must not follow them either: a `fetch`-based one passes
  `redirect: "manual"` (fetch follows by default, and the engine would then accept
  another host's answer without seeing the 3xx).
- **A plain-`http:` base URL warns.** To a host other than loopback (`localhost`,
  `127.0.0.0/8`, `::1`) the CLI writes one `WARN` record of `hochwasser.http` on stderr per run,
  before the first request (`action()` in `shared.ts`). The sentence comes from the exported
  `cleartextProblem(baseUrl, secrets?)`: it names the host and, for a `user:password@`, "the
  base URL's credentials" (never the value). Help, version and usage errors never warn;
  stdout and the exit code are untouched. `apps/cli/test/conformance-p20-cleartext-warning.test.ts`
  is the shared check (P20; its environment and API-key cases are skipped: no variable,
  no key).
- **README links work on npmjs.com.** The README ships in the npm tarball and is what
  npmjs.com shows, so a relative link in it points only at a file `files` ships
  (`LICENSE`, `LICENSING.md`, `CONTRIBUTING.md`, `DATA_LICENSE.md`); every other document is
  linked by its absolute GitHub URL. `apps/cli/test/conformance-p21-readme-links.test.ts` is the
  shared check (P21).
- **Credentials in `--base-url` never reach the output.** A `user:password@` in the
  base URL (a mirror behind a login) is sent as Basic auth, but never printed.
  `credentialsIn(value)` finds the exact userinfo of a URL, parseable or not, and
  `redactCredentials(text, list)` replaces each `secret@` with `***@`; `redactUrl` falls
  back to them for a value that doesn't parse. Only a value that starts with a scheme
  counts (a bare `a:b@c` is a file name, `-o flood:map@v2.geojson`, or a User-Agent as
  often as a credential), except as the `--base-url` value, which is read as if it had
  one. `run()` starts with
  `withRedactedOutput(deps, argv)`, which collects the credentials of every argument (and
  of the value part of `--opt=value`, `redactionFor`; of every URL that starts anywhere inside
  an argument, `urlsWithin`, linear: each `://` found with indexOf, at most 64 URLs per
  argument; so a padded `--states " https://u:pw@h"`, a dash-led `-o -https://…`
  or a URL inside a `--water` phrase is covered, and in its percent-encoded form too) and redacts every line printed on
  stdout and every log record on stderr. Behind the exact strings, the userinfo of any URL in the
  text is replaced by pattern (`redactUrlUserinfo` in the client's `errors.ts`), in one linear
  pass: each `://` found with indexOf, its scheme by walking back. The scheme regex it replaced
  was quadratic on an answer of `a.a.a.…` and held the run for seconds after the request. The forms a server echoes a userinfo back in
  are replaced too: the `Basic` value and the decoded `user:password` on stdout and
  stderr, the password alone (4 characters or more) on stderr only, since it may well
  occur in the data. A userinfo without a password (`https://TOKEN@host`, `TOKEN:@host`) is a
  token: the user name is the secret, sent as Basic `TOKEN:`, and its forms are replaced the same
  way. The log replaces them in each record's *message*, before the record is cut and escaped, and writes it to the raw stderr: the
  frame (time, level, topic) is never touched, and a password with DEL, C1 or bidi
  characters is matched in its raw form — commander's usage errors echo rejected values (`argument '…' is invalid`, `unknown
  command '…'`, `too many arguments … got 1: …`). `apps/cli/test/conformance-p1-cli-redaction.test.ts`
  checks ten passwords in seven URL shapes at nine argv positions (the schemeless shape
  as the `--base-url` value only).
  The library keeps them out of what a caller logs: the engine holds the base URL in a
  real `#private` field (so `console.log(client)`, `util.inspect` and `JSON.stringify`
  never show it), `HochwasserzentralenApiError.url` and its message go through
  `redactUrl`, and the userinfo (raw and percent-decoded) and the forms a server echoes it
  back in (the `Basic` value, the decoded `user:password`, the password, or a token
  user name, alone from 4 characters: `echoedCredentialForms`; the userinfo taken as typed and as WHATWG sends it, each
  form also percent-encoded and as a JSON string spells it) are scrubbed from error bodies,
  details, transport error text and the `cause` chain. Server text is scrubbed again once
  decoded, before it is cleaned or cut: a JSON-escaped echo (`\"`, `\u00e4`) passed the scrub
  of the body as sent. `HochwasserzentralenApiError.body` stays as sent unless it is JSON whose
  decoded text still holds an echoed form: then it is the decoded JSON written again
  (`JSON.stringify`) with the form replaced by `***` (`""` for one too deeply nested to write
  again). The values a parse error quotes from an answer (a Content-Type, charset or
  Content-Encoding; a station's off-scale `lhpClass` and its id, through the optional `scrub` of
  `stationClass`, `filterStations` and `aggregateSituation`, which the client passes) are
  scrubbed before they are cut. Whatever a custom transport
  throws becomes a `HochwasserzentralenNetworkError` with the original (scrubbed) as
  `cause`. `apps/cli/test/conformance-p2-library-redaction.test.ts` checks the client, nine
  failing transports and five rejected base URLs.
- **Every option value is validated** — `--states` against the 16 codes (parse
  time, exit 2), `--lang` via commander `.choices()`, `--min-class` bounded to
  -1..4. A typo never becomes a silently-dropped filter that returns the full
  nationwide set. The rules are the library's: `--states` splits the comma list
  (`splitList`) and calls the exported `statesProblem` / `normalizeStates`, the same check
  (and the same message) `alerts()`/`stations()`/`situation()` apply for library users;
  `--water` calls `textProblem` (`parseText`).
- **A value option takes one value.** Given twice (`--min-class 3 --min-class 1`,
  `--base-url a --base-url b`), it is a usage error (exit 2, `once()` in `shared.ts`)
  instead of commander's "last one wins"; `--states` is the exception and collects
  (`--states BY --states SN` = `--states BY,SN`). `--base-url` therefore has no
  commander default — the library's `DEFAULT_BASE_URL` applies.
  `apps/cli/test/conformance-p10-strict-filters.test.ts` covers keys, codes, value types and
  the repeated flags.
- **`--states` is enforced locally, too.** The API filters by `?states=`, but a server
  that ignores the parameter (a mirror or proxy via `--base-url`, an upstream
  regression) would have let a Bavarian class-3 gauge set `situation --states RP`'s
  `worstClass`, and a Saxon warning appear in `alerts --states BY`. `stations()` keeps only the
  requested states' gauges (`onlyStates`, by `stateId` read case-insensitively, else the id
  prefix), `alerts()` only their alerts (`alertsOnlyStates`, by the id prefix, `BY_577`; an
  alert without one is no requested state's), and `aggregateSituation(res,
  states)` normalises `states` and covers exactly those. Nationwide (no `states`), every
  gauge counts; one with an unknown state gets an entry of its own rather than being lost.
- **`-o/--output` never silently overwrites and never leaves half a file.** Before any
  request (`checkOutputTarget` in `shared.ts`, called by `action()`): `--force` without
  `-o` is a usage error (exit 2, `hochwasser.cli`); a directory, and an existing path (a
  symlink, even a dangling one) without `--force`, are refused (exit 2, an ERROR of
  `hochwasser.output`), and so is a file whose directory is missing, not a directory or not
  writable (`parentProblem`, through the links with `--force`), so a typo in the path costs no
  download. A stream (a character device, a FIFO, a socket, `/dev/stdout`, `/dev/fd/N`) is
  written in place (`writeInPlace`, every byte), with no claim, no temporary file and no
  `--force` needed: nothing in it can be lost. The in-place open creates nothing (no
  `O_CREAT`) and the opened descriptor is checked with `fstat`: what is no FIFO, device or socket
  by then (a link switched after the check; a descriptor path excepted, which the shell opened)
  takes the way of a file, so an existing one is refused without `--force`. The write goes through the `OutputFiles` seam (`CliDeps.files`;
  `nodeFiles` in `io.ts` for the real file system): without `--force` the name is claimed
  with an exclusive create (`wx`), so a file that appears during the request is not
  overwritten either; that is a failed write (`appearedMeanwhile`: exit 1, an ERROR of
  `hochwasser.output`, the refusal's message), not a usage error, since the check before the
  request passed and nothing the user typed was wrong (as the kit; a directory that appears
  then is the same); the data goes to a temporary file beside the target, renamed over it, so a
  write cut short (a full disk, a quota) leaves the old file as it was; an existing file's
  mode is kept, and `--force` writes through a symlink (a dangling one, or a chain of them,
  creates the file the link names; the link stays), but never through one another user made in
  a directory others can write to (sticky or writable by others, as `/tmp`; `linkTarget`, at
  every hop: the rule of Linux's `fs.protected_symlinks`, which can't apply since the CLI reads
  the links itself; refused before the request, exit 2, or as a failed write, exit 1, when it
  appears during it). The owners come through `nodeFilesFor(owners)` (`LinkOwners`), so tests
  play another user. A link that can't be inspected (`EACCES`) is refused as that, never taken
  for an existing file that `--force` may replace. The temporary name stays within NAME_MAX
  (255 bytes; a long base name is shortened). SIGINT, SIGTERM and SIGHUP during a file write
  remove the claim and the temporary file, then exit 130, 143 or 129. On failure no temporary
  file and no claimed name is left: `Could not write to
  "<path>": <reason>` (exit 1). GeoJSON writes additionally report the feature count.
  Deliberately not kept: the owner and hard links of a replaced file. (This is stricter
  than some siblings — deliberate here, since the flagship use-case is file export.)
  `-o -` means stdout, as in other Unix tools — the same as no `-o`; it used to
  create a file named `-` (`apps/cli/test/conformance-p12-output-dash.test.ts`).
- **CC BY 4.0 plumbing:** the API envelope's `source*`/`licence*`/`updated`
  fields are never stripped — they survive filtering (`--water`/`--min-class`),
  appear in the `situation` aggregate, and ride along as GeoJSON foreign members.

  A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
  a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
  mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
  first slashes and the last `@`), so commander's echo of a refused one shows no password.

### Library & technical terms

**API client (`HochwasserzentralenClient`).** [`packages/client/src/client.ts`](packages/client/src/client.ts) —
the typed wrapper over the API: `alerts(params)`, `stations(params)` (with the
`water` / `minClass` filters of `stations --water / --min-class`, applied after the
fetch by the exported pure `filterStations`) and
`situation(params)`, the per-state overview the `situation` command prints (one
`/data/stations` request, aggregated by the exported pure `aggregateSituation` in
[`packages/client/src/stations.ts`](packages/client/src/stations.ts); an off-scale `lhpClass` is a
`HochwasserzentralenParseError` via the exported `stationClass`). Usable as a library
independently of the CLI.

**Request engine (`RequestEngine`).** [`packages/client/src/engine.ts`](packages/client/src/engine.ts)
— builds URLs, serialises queries, applies retry/backoff, decodes JSON and maps
errors. `DEFAULT_BASE_URL` is `https://api.hochwasserzentralen.de/public/v1`;
`TEST_BASE_URL` appends `/test`. A body is decoded by the charset its Content-Type
names (UTF-8 when it names none; a byte order mark is dropped); an unknown charset label
is a `HochwasserzentralenParseError`. Text is never changed silently: bytes that aren't valid in
the charset, and a lone surrogate written as a JSON escape (`\ud800`, which `jq` refuses along with
the whole output), are replaced with U+FFFD, and the engine option `onWarning(message)` is told
how many (`GET <url>: 2 characters of the answer were not valid text … replaced with U+FFFD.`);
the CLI logs it as a WARN record of `hochwasser.api`. One bad character never sinks an answer.
The repair and the quoting of declared big integers (`scanNumbers`) collect their pieces in a
`TextBuilder` (errors.ts: joined in batches into flat strings), so millions of repairs fit in a
small heap; one `+=` per piece made a rope node each and exhausted 128 MB.
A body too large to become one string (512 MB and more, possible only with `maxResponseBytes: 0`
or `--max-response-bytes 0`) is a `HochwasserzentralenParseError`, `GET <url>: the answer is too
large to read as text (N bytes; the longest string is 536870888 characters).`, not a plain `Error`
("Unexpected error" in the CLI); an error status with such a body keeps its
`HochwasserzentralenApiError`, without the body.
JSON.parse rounds and overflows numbers silently, so
`getJson` scans the body after parsing: a number out of a double's range (`1e400`), past 2^53
in any written form (`12345678901234567890`, `9007199254740993e0`, `9007199254740992.5`) or
non-zero and too small (`1e-400`), or a subnormal that doesn't print as written (`3e-324`, which a
double holds as `5e-324`), is a `HochwasserzentralenParseError` (`GET <url>: the number … cannot be represented
exactly.`), never a changed value.
Below 2^53 and above the smallest normal double (2.2250738585072014e-308) a decimal fraction keeps
a double's precision (the coordinates). Past 2^53 the number
as printed (`String(value)`, the shortest decimal that reads back as the same double) is compared
with the number as written (`exactAtTheEdges`/`decimalOf`, no BigInt): `12345678901234567890`
prints as `12345678901234567000` and is refused, while `1E23` or `1.7976931348623157E308`, a
double a server printed in its own shortest form, prints as the same number and passes.
The engine option `bigIntegerKeys` (a set of member names) declares members whose numbers may
pass 2^53: such a member's value is delivered as its exact literal, as a JSON string, whatever its
size (`scanNumbers`, the same linear pass, quotes it before parsing). The LHP answers have none,
so the client declares none; every number is checked.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`packages/client/src/http.ts`](packages/client/src/http.ts)). The default (`nodeHttpTransport`) uses Node's
built-in `http`/`https`; tests inject a mock. This is the only HTTP seam.

**Retry / backoff.** Transient `429` (rate limit) and `503` responses, and reset
connections, are retried automatically up to `maxRetries` (default `2`), with a linear
backoff from `retryDelayMs` (200 ms, 400 ms, …). A `Retry-After` header (seconds or
HTTP-date as an IMF-fixdate; any other value counts as absent) can lengthen a wait, never
shorten it: `Retry-After: 0` or a date in the past waits the normal backoff, so retries
never burst, and a long one is clamped to 30 s so a hostile value cannot hang the CLI.
`HochwasserzentralenApiError` exposes `isRetryable`. CLI: `--max-retries`.
`apps/cli/test/conformance-p6-retry-policy.test.ts` covers it.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (credentials
masked) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`hochwasser.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`, `apps/cli/test/retry-log.test.ts`.

**maxResponseBytes.** A hard cap on response body size to defend against memory
exhaustion (default 100 MiB; `0` = unlimited). CLI: `--max-response-bytes`. The default
transport joins small chunks as they arrive (every 1024 chunks or 64 KiB), so the memory an
answer takes follows its bytes, not the number of chunks a server splits it into: a Buffer per
one-byte chunk held about 210 bytes of heap each.

**Transport contract.** The engine enforces its limits for *every* transport, not only the
built-in one: each call races a deadline (`timeoutMs`, passed to the transport as
`HttpRequest.signal`, aborted with the timeout error as its reason, which the default transport
honours: it stops with the signal's reason, and for a signal some other caller aborted (the MCP
server's tool call: its deadline, a cancellation) it says "Request aborted by its caller before it
finished", never a timeout it didn't have), the body it gets back is checked
against `maxResponseBytes`, headers are read from a plain object in any key case, a fetch
`Headers` or a `Map`, the body may be any ArrayBuffer view or an `ArrayBuffer` (from any
realm), a reset connection (`ECONNRESET`, `EPIPE`, `ECONNABORTED`, undici's
`UND_ERR_SOCKET`, anywhere in the cause chain) is retried like a 503, and whatever a
transport throws or returns malformed becomes a `HochwasserzentralenNetworkError`.
`apps/cli/test/conformance-p5-transport-contract.test.ts` covers it.

**GeoJSON converters.** [`packages/client/src/geojson.ts`](packages/client/src/geojson.ts) — pure
functions `alertsToGeoJson` / `stationsToGeoJson` producing RFC-7946
FeatureCollections (`[lon, lat]`), skipping items without usable geometry (`isUsableGeometry`:
the RFC 7946 §3.1 shape of each type — a Point one position of two or three numbers, a
LineString two or more, a Polygon closed rings of four or more, the Multi* forms and a
GeometryCollection non-empty — every position in range),
computing `bbox` (`[west, south, east, north]`) from the exported features
rather than copying the API's `[west, north, east, south]` Germany box, and
carrying attribution + `updated` as foreign members. `alertsWithoutGeometry` /
`stationsWithoutCoordinates` list what the converters leave out; the CLI names those
items on stderr (an `INFO` record of `hochwasser.output`: `2 alerts left off the map (no usable geometry): …`) and adds
the count to the `-o` confirmation, so a map that lacks a warning never looks complete.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`apps/cli/src/cli/io.ts`](apps/cli/src/cli/io.ts)): a client factory, an I/O object
(`out`/`err`) and the `-o` file seam (`files`: `state`/`write`; unset, the real file system).
Lets the whole CLI run in tests with a mocked client, captured output and in-memory files
(`memoryFiles`, `discardFiles`, `noFiles` in `apps/cli/test/helpers.ts`) — no subprocess.

**Error types.** [`packages/client/src/errors.ts`](packages/client/src/errors.ts):
`HochwasserzentralenApiError` (non-2xx incl. unfollowed 3xx, and a 2xx whose envelope
`status` isn't `"success"` — then `status` is 200 and `apiStatus` holds the envelope's
status; carries `status`, `detail`, `url` (userinfo redacted), `method`, `body`), `HochwasserzentralenNetworkError` (transport
failure/timeout/size cap, and anything a custom transport throws; its message names the
request, `GET <url> failed: <reason>` with the userinfo redacted and ` (after N retries)` when
it was retried, and the original is its `cause`), `HochwasserzentralenValidationError` (a rejected
input, thrown before any request; CLI exit 2), `HochwasserzentralenParseError` (bad JSON, an empty body, a compressed body (`Content-Encoding`;
the client sends no Accept-Encoding and doesn't decompress), a number a double can't carry exactly, or a
top-level shape the CLI can't use: not a JSON object, `data` not an array, no
`"status": "success"`, a `data` item that is not a JSON object, a station without a string
`id`, a nationwide `/data/stations` answer without any station; logged under
`hochwasser.api`), all
extending the base `HochwasserzentralenError`.

Every rejected input is a `HochwasserzentralenValidationError`, never a raw
`TypeError`: wrong-typed method parameters, a non-function `transport` or `sleep`, and a
malformed response object handed to one of the exported pure transforms
(`filterStations`, `aggregateSituation`, `onlyStates`, `stationClass`, the GeoJSON
converters; `responseArgProblem`). Server text in a message (an error `detail`, a skipped
item's label) goes through `sanitizeServerText`: whole terminal escape sequences (CSI, OSC and
the other control strings) are dropped, then any other C0/C1 control, DEL and every Unicode
format character (bidi controls, zero-width characters, the soft hyphen), and whitespace runs
become one space. It reads at most the first 16 384 characters of its input and works in linear
time (a control string ends at the next ESC or introducer, so an unterminated run of U+009D can't
make the pattern quadratic): a hostile error body costs neither seconds nor the heap after the
request's deadline has ended. An echoed value or server text in a message is cut at
500 characters (`cutForMessage`, `MAX_MESSAGE_VALUE_LENGTH`), shorter quotes (a
Content-Type, an envelope status, a station id, a skipped item's label) at their own
limits, never inside a surrogate pair (`cutText`), so the message stays well-formed; the
error's own properties keep the full value. A value the user gave is quoted visibly
(`quoteValue`, exported): JSON-quoted, with DEL, C1, U+2028/U+2029 and every Unicode format
character (a zero-width space, a soft hyphen, a bidi control) written as `\uXXXX`, so a refused
`"BY\u200b"` no longer reads as a valid `"BY"`; commander's own echo of a rejected argument is
escaped the same way (`escapeTerminalText` in `run.ts`). A non-2xx answer's `detail` is the API's own message — its JSend
`error.message` (`{"status":"fail","error":{"code":"BAD_REQUEST","message":"Unknown
states"}}`), else a top-level `message`/`description`/`detail`, else a plain-text snippet.
Every error about an answer names the request first, `GET <url>: …` (userinfo redacted; the
whole URL, so with a mirror as `--base-url` it says which host sent it): a body that doesn't parse
(`the answer is not valid JSON`, with the Content-Type when it isn't JSON, a proxy's HTML page, else
the parser's reason), an empty one, an unknown charset, an inexact number and a wrong shape
(`unexpected response shape: …`). `apps/cli/test/conformance-p8-p9-p13-responses-and-errors.test.ts`
checks the declared charset (P8), the envelope (P9) and the wrong-typed calls (P13).

**Input validation.** The library owns every rule about what a request may contain;
the CLI calls the same functions instead of keeping its own copy. A rule is a pure,
exported `Problem` ([`packages/client/src/validate.ts`](packages/client/src/validate.ts)): it returns the
reason a value is invalid, or `undefined`. The library enforces it with
`assertValid(name, value, problem)`, which throws `HochwasserzentralenValidationError`
with the message `Invalid <name>: <reason>` before any request (a constructor throws; a
method returning a promise rejects). The CLI's commander parsers turn the same reason
into a usage error (exit 2), and `run.ts` maps a `HochwasserzentralenValidationError`
raised during an action to exit 2 too, logged as an `ERROR` record of `hochwasser.cli`.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation (states join, cap boolean).
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, headers (Accept / Accept-Language), JSON decoding,
  error mapping, 429/503 retry incl. Retry-After precedence and clamping, 3xx-not-followed,
  control-character sanitisation — mocked transport.
- **`client.test.ts`** — endpoint/query/header mapping, state-code validation, typed
  fixtures, GeoJSON converters, `situation()` / `aggregateSituation` / `stationClass`
  — mocked transport.
- **`parity.test.ts`** — CLI <-> library parity: the same input through `run()` and the
  library (`parity()` in `apps/cli/test/helpers.ts`) gives the same requests and outcome.
- **`cli.test.ts`** — end-to-end command parsing, filter validation (exit 2 paths),
  the situation aggregation, GeoJSON export + overwrite guard, exit codes (0/2/4/6/1)
  — mocked client, captured output.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are
  P23's.
- **`io.test.ts`** — `handleOutputErrors` and `stderrAfterStdout` with fake streams (a
  closed pipe, a stdout write error as a record, a record held behind stdout's backlog)
  and `nodeFiles`, the real `-o` file system.
- **`output.test.ts`** — `-o` through `run()` against real files in a temp dir: the checks
  before any request, the atomic write, `--force`, a file appearing during the request, a
  write the file system refuses.
- **`validate.test.ts`** — `assertValid`, the `run.ts` mapping of
  `HochwasserzentralenValidationError`, and the `parity()` helper (`apps/cli/test/helpers.ts`),
  which sends one input through `run()` and through the library on one recording mock
  transport so a test can assert both give the same outcome.

- **`conformance-*.test.ts`** — the shared checks of the 2026-10-05 fix plan, copied from
  the sibling repos with only their adapter block changed: P1 CLI output redaction, P2
  library redaction, P4 base-URL validation (its P19 part is skipped: this CLI reads no
  environment variable), P5 the transport contract, P6 the retry policy, P7 pipes and
  exit codes (runs the built bin), P8/P9/P13 charset, envelope and error classes, P10
  strict keys and repeated flags, P12 `-o -`. From the 2026-10-21 kit: P24 the input corpus
  (`--states` runs as a token input; `--water` is matched client-side, never sent, so its
  refusals are checked in `parity.test.ts`; both endpoints are fixed paths), P25 the response
  corpus (a number a double can't carry, a subnormal, an empty or malformed answer naming the
  request, no big-integer member declared), P26 `-o` and stdout integrity (runs the built bin:
  under `ulimit -f` a write cut short leaves the old file and nothing else, stdout to a file cut
  short exits 1; a missing directory before any request; devices, FIFOs and `/dev/stdout` in
  place; a signal leaves no claim or temporary file), P27 big and odd answers (a large flat
  answer and 20 MB of DEL under a small heap, 90 MB of DEL refused cleanly, an answer in two
  million one-byte chunks under a small heap, a lone surrogate or invalid bytes replaced with a
  WARN). From the security audit 2026-10-27 (reference `create-cli-template`): P28 hostile
  error answers (a number with a long run of zeros, unterminated control-string introducers and
  a 16 MB error message, millions of lone surrogate escapes, all in time and within a small heap;
  a credential echoed behind JSON escapes, in a value a 2xx answer quotes (the envelope's
  `status`) and in a redirect's Location, scrubbed), P29 base-URL credentials (a token userinfo
  scrubbed, a backslash and a scheme without `//` and the host refused, requests to the parsed
  host, linear stdout redaction that finds glued URLs), P30 output links (`--force` follows no
  other user's link in a shared directory, EACCES isn't "exists", a stream is checked on its
  descriptor; its "still follows" test is skipped, as it reads back the template's answer, and
  `io.test.ts` checks those cases on this CLI's answer) and P31 the release pipeline
  (`release.yml` and `tools/sbom/` read as text). P26, P27 and P28's bin runs and
  `engine.test.ts`'s `scanNumbers` memory test start a process (30 s). `kitParity` in
  `apps/cli/test/helpers.ts` gives `parity` the shape their bodies read.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client. **images.yml** builds, smoke-tests and scans both container images on every
  push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), in three jobs: `pack`, read-only —
  verify the tag matches `apps/cli/package.json`, changelog, test, `npm pack --workspace
  apps/cli`, the tarball's and the notes' sha256 as job outputs; `sbom`, read-only — the two
  CycloneDX SBOMs scoped to the `apps/cli` workspace, from the tool locked in `tools/sbom/`
  (`npm ci --ignore-scripts --prefix tools/sbom`, never `npx`); `release`, the only job with
  `contents: write` — checks the downloaded files against those digests and runs only
  `gh release create` with the artifacts. To update the SBOM tool, change its version in
  `tools/sbom/package.json` and run `npm install --package-lock-only --ignore-scripts` there;
  don't chain that install into an npm script, as for `tools/docs`.
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/hochwasserzentralen-mcp` (bin
`hochwasser-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getFloodAlerts, getFloodSituation, listGauges, findGauge, getFloodMap), with their traps built in: the alerts scale (6..1, 1 an all-clear) is not the station scale (4..-1), no data (-1) and unclassified (null) are kept apart, a gauge with a class off the station scale is named apart (`offScale`) rather than failing the answer, border gauges are one site, a name matching several places is ambiguous, states are taken as codes or names, labels have their HTML entities decoded, a link is passed on only as an http(s) URL, and every result carries the CC BY attribution with the data's time as German local time (the API's `+01:00` holds also in summer). Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the five tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`HochwasserzentralenClient` as `Client`, `HochwasserzentralenError` as `ClientError`, …, `apiBase`). A result's `source` is the request under the API's base (`…/public/v1/data/alerts?states=BY`). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../hochwasserzentralen-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the five tools, the traps; the mock API and the recorded answers are the client's
`test/fixtures.ts`). The stdio tests start the built bin (30 s each). `tools/interop/` checks the
built server against the official client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28)
in ci.yml's `interop` job; it has its own lockfile and is never installed by the workspace, release
or publish runs; the calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/hochwasserzentralen-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/hochwasserzentralen-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/hochwasserzentralen-cli` and `…/hochwasserzentralen-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/hochwasserzentralen-cli/> in
English and <https://maschinenlesbar.org/hochwasserzentralen-cli/de/> in German — is
built from `site/` with [Jekyll](https://jekyllrb.com/),
[banira](https://sebs.github.io/banira/) web components and [Fylgja](https://fylgja.dev/) CSS,
and deployed by `docs.yml` together with the TypeDoc API reference under `/api/`. Its content
comes from this repository: the README intro and quick start, the command tree of the built CLI
(`site/scripts/cli-reference.mjs`), `Usage.md`, `GLOSSARY.md` and its German version
`GLOSSARY.de.md`, the skills, and the skill examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The
only repo-specific files are `site/_config.yml` (which also says where the published manifest
and the built program are: `manifest: apps/cli/package.json`, `program:
apps/cli/dist/src/cli/program.js`) and `site/_data/project.yml` (the German intro and the
access requirements); the rest of `site/` is identical in every maschinenlesbar.org
CLI, so change it in all of them together. When the README intro changes, update the German
intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/hochwasserzentralen-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**. The upstream **data**
is CC BY 4.0 — see **[DATA_LICENSE.md](DATA_LICENSE.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `hochwasser.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. Own messages already bound what they quote
at the source (`cutForMessage`, 500; the `-o` path is left to the record cap, it names a
file the user chose). The areas are `cli` (usage errors, commander's messages and the help it shows
after one, unexpected errors), `api` (the API's answers: an HTTP error status, an
envelope whose `status` isn't `success`, the redirect hint, a WARN when text of an answer was
replaced with U+FFFD (`onWarning`), and a malformed answer, a
`HochwasserzentralenParseError`: bad JSON, a proxy's HTML page, the wrong shape, an inexact number, the
GeoJSON representation, an off-scale `lhpClass`, an unknown charset), `http` (the connection, the size-cap hint, the cleartext
warning, one WARN per retry before it waits) and `output` (`Wrote …`, what a GeoJSON export left off the map, and every
failure of the `-o` file: an `OutputError`, exit 1, or exit 2 for a refusal before the request;
an answer too deep or too large to print, also an `OutputError`, exit 1; and a stdout write error). Code logs
through `logOf(deps)` and never writes diagnostics with `io.err` directly. `run()` builds
the logger from argv before commander parses it (`logFormatFromArgv`, which skips the
value of every global option that takes one, as commander does, takes the first
`--log-format` as `once()` does, and is used only for the records of a parse error; a
`preAction` hook then sets the format commander parsed, so `--user-agent
--log-format=jsonl` logs text), so commander's own usage errors are records too: its `error: …` an ERROR of `cli` (a `(Did you mean …?)` line joined to it),
the help it shows after one an INFO record per line, and the program run with options
but no command (or `help <unknown>`) an ERROR "missing command: `hochwasser
<subcommand>`" before that help, so every failed run has an ERROR record
(`writeCommanderErr`). The log is built with the run's redaction (`withRedactedOutput`), which replaces a secret
in the message only, before it is escaped: the frame is never touched, and a secret is
kept out of the log in either format. `CliDeps.now` makes the timestamps testable. stdout carries data only. What happens outside `run()`, in the bin shim, is logged
too, through `processLogger(argv)` (the format argv asks for, the run's redaction): a
stdout write error (`handleOutputErrors`) as an ERROR of `hochwasser.output`, and the
last-resort `Unexpected error: …` when `run()` itself rejects as an ERROR of
`hochwasser.cli`, and Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) as
WARN records of `hochwasser.cli`: the shim installs `installWarningLog`, which removes
Node's default `warning` listener and logs `(node) <name>: <message>`. In `defaultDeps`
a record waits for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and
written, in order, once it is gone, so with `2>&1 |` and a slow reader it never lands
inside the data. Conformance test P23 checks
all of this, and its body is shared across the *-cli repos.
