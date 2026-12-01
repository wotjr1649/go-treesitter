# tools/gen

Generates one grammar module (`grammars/<lang>`) from pinned runtime and grammar sources: clang (wasi-sdk) → wasm → wasm-opt
(recipe-dependent) → `wasm2go` → patched `memory_grow` → Go module. Design: `docs/design/engine-abi.md`, ADR-0020, ADR-0022.

## CP949 decode table

`go run . cp949` (from `tools/gen`) regenerates `../../cp949_table.go` from `testdata/index-euc-kr.txt`, the WHATWG
Encoding Standard `EUC-KR` index (windows-949) pinned by commit URL, sha256 and `Identifier:` header in `cp949.go`.
It needs no network and no `pins.json` entry; `TestCP949TableIsCurrent` compares the committed bytes with a fresh
run. To move the pin, replace the testdata file, update the constants in `cp949.go`, `LICENSES/whatwg-encoding.txt`
and its manifest entry, and regenerate.

## Offline node-type schema commands

From `tools/gen`, use only local `node-types.json` files:

```sh
go run . schema check /path/to/node-types.json
go run . schema diff /path/to/old/node-types.json /path/to/new/node-types.json
```

These commands run before generation flag parsing and do not load pins, fetch inputs, or need a C compiler.
JSON output binds the input filenames, byte counts and SHA-256 hashes. `staticOnly: true` means a static
contract check: it does not establish parse correctness, C agreement, SemVer safety, or release readiness.
Supertypes are compared as declared, without expansion. Entries, alternatives and object-key order do not
change the diff. Output order is node `(type, named)` (false first), then code order below, field and member.

`check` returns `PASS`, `FAIL` for malformed input, or `BLOCKED` for unsupported keys alone. Exact keys are
required at every level; duplicate decoded keys (including escape-equivalent keys), invalid UTF-8 or
unpaired Unicode surrogate escapes, null/missing/wrongly typed required values, duplicate `(type, named)`
identities or alternatives, unresolved subtype references and subtype cycles fail. Empty alias types are
valid. Undeclared field/children alternatives are warnings and can accompany `PASS`. JSON syntax errors
stop at the first error; structural findings are collected. The CLI limits inputs to 16 MiB. JSON nesting
allows at most 64 containers (the outermost array is level 1); decoded object keys are limited to 1024 UTF-8
bytes (`JSON_KEY_LIMIT`). Top-level nodes are decoded and checked one at a time. At most 1000 findings
are retained, followed by one error `FINDINGS_TRUNCATED` with the total number seen. All findings still
contribute to `FAIL`/`BLOCKED`; truncating warnings alone yields `FAIL` rather than an incomplete `PASS`.

`diff` checks both inputs first and emits no differences for invalid/unsupported inputs. A valid equal
pair has assessment `PASS`; a changed pair has assessment `FAIL` (a contract difference, not invalid input).
Both valid outcomes exit **0**, so differences can be reviewed. Invalid/unsupported input, usage or I/O
errors exit **1**. A check with warnings still exits 0. No baseline is inferred from Git or from missing files.

The 20 change codes retain the kit's six review risks, rather than a safety verdict:

| Codes (comparison order within a node) | Risk |
|---|---|
| `NODE_REMOVED`, `NODE_ADDED` | `REMOVAL`, `ADDITION` respectively |
| `NODE_NAMED_CHANGED`, `ROOT_CHANGED` | `IDENTITY` |
| `EXTRA_CHANGED` | `CLASSIFICATION` |
| `FIELDS_PRESENCE_CHANGED` | `IDENTITY` |
| `FIELD_REMOVED`, `FIELD_ADDED` | `REMOVAL`, `ADDITION` respectively |
| `FIELD_REQUIRED_CHANGED`, `FIELD_MULTIPLE_CHANGED` | required false→true or multiple true→false: `CARDINALITY_NARROWED`; inverse: `CARDINALITY_WIDENED` |
| `FIELD_TYPE_REMOVED`, `FIELD_TYPE_ADDED` | `REMOVAL`, `ADDITION` respectively |
| `CHILDREN_PRESENCE_CHANGED` | `ADDITION` when present after, otherwise `REMOVAL` |
| `CHILDREN_REQUIRED_CHANGED`, `CHILDREN_MULTIPLE_CHANGED` | same cardinality rule as fields |
| `CHILDREN_TYPE_REMOVED`, `CHILDREN_TYPE_ADDED` | `REMOVAL`, `ADDITION` respectively |
| `SUBTYPES_PRESENCE_CHANGED` | `ADDITION` when present after, otherwise `REMOVAL` |
| `SUBTYPE_REMOVED`, `SUBTYPE_ADDED` | `REMOVAL`, `ADDITION` respectively |

`NODE_NAMED_CHANGED` applies only to one removed and one added identity of the same spelling. Absence,
explicit false and empty fields are distinct. Added/removed whole nodes or fields emit the whole change;
children/subtype presence changes also list their added/removed alternatives. Before/after values use
canonical key and alternative order. Findings carry JSON Pointers; diff changes identify node, field and member.
Definitions and reused test data are attributed in [schema/NOTICE.md](schema/NOTICE.md); implementation uses
the Go 1.26 standard library only.

To exercise every pin against SHA-256-checked archives without downloading or modifying them:

```sh
TSG_SCHEMA_ARCHIVES=/absolute/regen-work/dl CGO_ENABLED=0 GOWORK=off go test -count=1 -v -run '^TestPinnedSchemas$' .
# Optional explicit pin file for reviewing a pin change:
TSG_SCHEMA_ARCHIVES=/absolute/regen-work/dl TSG_SCHEMA_PINS=/absolute/review/tools/gen/pins.json CGO_ENABLED=0 GOWORK=off go test -count=1 -v -run '^TestPinnedSchemas$' .
```

Without `TSG_SCHEMA_ARCHIVES`, this archive integration test is explicitly skipped; ordinary unit tests stay
offline. Archive hash mismatches and strict schema failures fail the test, with no allowlist. Schema provenance
is recorded in [the schema register](../../docs/validation/grammar-schemas.md#offline-strict-check-inputs).

## Pin-move CI evidence

`.github/workflows/pin-move.yml` fetches and verifies the PR `base.sha`, then compares the **merge base** of base and
head with the head commit (`--merge-base`), so a branch that is behind the base is never judged against pins it does
not contain. Full history is checked out; a missing merge base fails the step. The cache, Go setup and native work
are skipped when no grammar entry differs (`--detect`). It runs again when the PR body changes. The job has no `GITHUB_TOKEN`: its downloads are anonymous. Dispatch requires explicit `base` and `head`
refs; a push or dispatch without refs reports **diff skipped**, never an inferred baseline. Local replay uses
the same driver from the repository root (the named commits must already be available locally):

```sh
python3 tools/gen/pin-move.py --base OLD_COMMIT --head NEW_COMMIT \
  --out /new/empty/pin-move-out --cache /reusable/pin-move-cache \
  --pr-body-file /path/to/pr-body.txt
python3 -m unittest discover -s tools/gen -p pin_move_test.py
```

A move of any other pin (runtime, CLI, wasi-sdk, wasi-libc, binaryen, wasm2go, shim, memory_grow, abi, recipe; `mirrors` and
`localBinarySHA256` excepted) has no native comparison. The job fails closed with a "Toolchain move" summary until the PR
body carries one line `PIN-MOVE-TOOLCHAIN-OK <component>` per moved component (component names are in the summary; code fences and
comments do not count). That line records that the evidence the job cannot produce is green: the `regen.yml` drift check
for every grammar, the `engine.yml` module tests, and the component's extra check listed in the summary. The job itself
verifies that every `grammars/<name>/provenance.json` at the head already carries the new pin values of the moved
components (a move without regeneration fails). One PR moves one pin; a PR that moves a grammar entry too still runs the
grammar comparison.

Only changed `grammars` entries in `tools/gen/pins.json` run. `ADDED` entries receive a strict new-schema check;
`REMOVED` entries are listed. Changed entries receive strict old and new schema checks and a diff with its
codes/risks, then fresh `tools/native-ref` builds for both pins using the current wasi-libc ctype shims,
`-fsigned-char` and `-DNDEBUG`. Downloads are cached by SHA-256 and checked before archive/schema use.
The current native driver is used on both sides; this compares grammar sources, not historical host binaries.

Each native executable dumps every extracted old corpus input, every new corpus input and each selected grammar's
SHA-256-pinned large benchmark input from `tools/bench/ci/large.json`. The driver retains input hashes, both
dumps and per-input classifications: identical, changed, ok→error and error→ok. Existing error trees are retained
and reported; they are not successful clean parses. Corpus extraction uses `ciconf -inputs-only`; `:skip` annotations in the source corpus
and other-language exclusions are listed with reasons in the report and counted in the summary. A changed grammar
without a large manifest entry fails. A grammar whose large input is a corpus concatenation (T-SQL)
also needs that input's `sha256` in `tools/bench/ci/large.json` updated by the same PR whenever the move changes the
corpus, otherwise the hash check fails and cannot be overridden. The concatenation skips the corpus's `errors-*` inputs
(invalid on purpose; T-SQL v2.1.0's unterminated comment would otherwise turn 88% of the file into one ERROR node). A missing baseline/input, extraction/schema failure, process
failure, timeout or malformed dump fails the job. Schema `REMOVAL`/narrowing risks and changed trees alone do not.
Native runs have a 30-second per-input limit, build commands a 15-minute limit, and the CI job a 60-minute limit.

An ok→error regression fails unless the PR body contains a separate exact override line naming that input:

```text
PIN-MOVE-ALLOW-OK-TO-ERROR c/new/declarations-001.in
```

Corpus IDs are `<grammar>/<old|new>/<name>.in`; large IDs are `<grammar>/large/<file>`. Copy the exact ID from
the failed report; there is no wildcard or blanket override. The report shows the override beside the regression
so it remains visible in review. An override applies only to that ok→error result, not missing/invalid evidence,
schema failures or a native process failure. A reviewer still decides whether the regression is acceptable;
the override does not grant pin-change or release authority.

`--phase fetch` / `--phase run --sandbox tools/gen/sandbox-run.sh` (the owner-local evidence workflow; `pin-move.yml` still runs both
in one go, unsandboxed) split the same driver at the network boundary through `--cache`. `fetch` runs `native-ref -stage` for
both sides and downloads the `url`/`npm` large inputs, storing archives, npm tarballs and inputs in the cache, and compares
nothing (`report.json` only, no `summary.md`). `run` passes no `-fetch` (a missing cache entry is an error, never a download) and
sends two kinds of command through the sandbox: the `native-ref` build (repository read-only, only that side's `work`, `exe`
and `corpus` writable) and each native `dump` (only that grammar's tree read-only). The schema checks, `ciconf` and the
derived large inputs stay on the host. The analysis (`classify`, results, report) is unchanged; a command receipt in `logs/`
keeps the logical `args` and adds a `sandbox` list, and `report.json` records `phase` and the sandbox script hash.

`summary.md` is appended to the job summary even after a comparison failure. The artifact retains `report.json`,
per-grammar schemas/results, inputs, dumps and logs; extracted sources, executable binaries and download caches
are excluded. This is native-before/native-after evidence, not Go/native C agreement or release readiness.

### Later T-SQL releases

A later owner release from `wotjr1649/tree-sitter-mssql` uses one T-SQL-only pin-move PR:
resolve its full commit, download and hash its archive, update only the `tsql` pin with the new archive/tree/file/
licence/notice hashes (`go run . -hash -lang tsql -src <sources> -dl <archives>` from `tools/gen`), then run the
schema checks and `bash tools/gen/regen.sh <new-empty-work-dir> tsql`. Keep the CLI/runtime pins unchanged.
If the owner repository's corpus changes, compute the T-SQL `large.json` hash with `benchci fetch -print -langs tsql`
over `ciconf -inputs-only` data from that corpus, without the optional kit inputs. Run the generator gate,
fresh native/product conformance (including the repository's queries and Korean fixtures), and the commit-bound
pin-move replay above. The generator gate compares generated C with committed C; it does not replace product
conformance for T-SQL.

The PR updates `grammars/tsql`, the schema register, migration notes for node-kind changes, and any affected
Korean expectations or known-gap identities/entries; regenerate known-gap documents rather than editing them.
Do not refresh a changed gap signature without investigating it. Document the new archive's mirror status here;
repository/tier documents need another amendment only if that assignment changes. An ok-to-error result still
requires the owner's input-specific decision. Grammar-module versioning and publication remain separate decisions
under [publication.md](../../docs/specs/publication.md).

## Nightly CLI rehearsal (report only)

`.github/workflows/nightly-cli-rehearsal.yml` (weekly, Wednesday 04:23 UTC, and manual dispatch; Linux amd64 only) runs
`tools/gen/nightly-rehearsal.sh`, which regenerates every grammar with the pinned CLI and with the CLI of the `nightly`
release of `tree-sitter/tree-sitter` and compares the generated files. It is **not a gate**: nothing is written under
`grammars/`, no pin changes, no PR is opened or blocked ([ADR-0027](../../docs/design/decisions/ADR-0027-one-pinned-generator-cli.md#nightly-rehearsal-2026-11-20-report-only),
[validation.md](../../docs/specs/validation.md)). Locally (needs `gh`, `curl`, `gzip`; Linux amd64 or Windows amd64 with Git Bash;
a heavy job under the machine's one-slot rule):

```sh
bash tools/gen/nightly-rehearsal.sh all <new-empty-work-dir> [lang ...]     # all 25 grammars by default; Linux needs bwrap
NIGHTLY_REHEARSAL_UNSANDBOXED=1 bash tools/gen/nightly-rehearsal.sh all <dir> json   # Windows: explicit opt-in, no isolation
```

The workflow runs the phases as separate steps: `fetch` (pinned archives and CLI, fetched and SHA-256-verified exactly as
`regen.sh` does), `nightly` (the only step with a token: release metadata and the asset download; nothing is executed)
and `run`. The nightly CLI has no pin; its identity is recorded in `<work-dir>/nightly-meta.json` (asset URL, API size and
`digest`, commit of the `nightly` tag before and after the download) and in `out/report.json` (SHA-256 of the asset and
of the binary that ran, the `--version` line and its build commit), and cross-checked: API size and digest against the
file before decompressing it, the tag unchanged, the build commit equal to the tag commit. Any mismatch, and any failure
to read the asset or the metadata, to parse the metadata or to decompress the asset, makes `nightly.identity` `held`: the
problems and whatever was observed are recorded, no grammar is compared, there is no `digest.txt` and the command fails.
Without `-nightly-meta` the identity is `unchecked`.

`gen nightly-rehearsal` (the Go side, `rehearse.go`) first runs every grammar's common input check,
`grammarpatch.CheckInputs`: Prepare's own pre-generation steps (archive hash and extraction, input patches, npm inputs on
the patched tree, fetched and verified, and the generation input: the explicit `grammar.json`, or by default
`grammar.js` in the directory `generate` runs in). A failure there is `input-failed` and neither CLI runs. Then the same
`grammarpatch.Prepare` runs for both sides independently; C patches on generated files stay with each side. The nightly
side sets `Config.Unpinned`, which exists for this command only and refuses pin fields; it generates with `--output`
into a fresh directory beside each tree, and Prepare imports only the files that mode generates (regular `parser.c`,
`node-types.json`, `tree_sitter/{alloc,array,parser}.h`, and `grammar.json` only when generating from `grammar.js`; with
`generateFrom: grammar.json` the input stays and an output `grammar.json` fails the run). An expected file the CLI did
not write is removed, not left as the archive's copy, so a missing `node-types.json` reports as missing; a missing
`parser.c` fails the generation. Then the C patches and hashes follow. The nightly `--version` and `generate` processes
get the caller's environment without `GH_TOKEN`, `GITHUB_TOKEN`, `GH_ENTERPRISE_TOKEN`, `GITHUB_ENTERPRISE_TOKEN` and
the mount variables; only `generate` gets the two trusted mount paths. On
Linux every nightly execution goes through `nightly-sandbox.sh` (bubblewrap with unprivileged user namespaces: no network,
empty environment, read-only `/usr`, that call's tree, including npm inputs and Swift's `grammar.json`, read-only, its
output directory the only writable path, nothing else of the host mounted); the report records `"sandbox": "bwrap"`.
Without the wrapper `gen` stops before running anything downloaded, unless `-nightly-unsandboxed` is given; the script
passes it only with `NIGHTLY_REHEARSAL_UNSANDBOXED=1` (Windows has no sandbox), and the report then records
`"sandbox": "none"`. The `run` phase also starts `gen` itself without those token variables, also in `all`.

Output in `<work-dir>/out/`: `summary.md` (also the job summary and the issue comment), `report.json`, `digest.txt`, and gzipped copies
of the differing `parser.c`/`grammar.json`/`node-types.json` under `files/<lang>/<side>/`, for each side that has the file. Per
grammar the result is `identical`, `headers-only` (only other generated files such as `tree_sitter/*.h` differ), `differs`
(one of the three main files differs), `pinned-failed`, `nightly-failed`, `both-failed`
(each side's error and time are reported; files are compared only when both succeed) or `input-failed`. When both sides
generated, the `node-types.json` schema verdict is always included, also when no file differs: `identical` only for equal
hashes, `BLOCKED` with a reason when one or both sides lack it or it cannot be read. Unreadable files and failed copies
are `artifactErrors` and fail the command. The rehearsal also regenerates grammars with a recorded generator
exception. The conformance corpus runs in the native build lane for the pin-move pull request.
The digest covers the results (status, each differing file's change kind and both SHA-256s, the schema verdict and its
per-code and per-risk counts) and not the CLI identity, error text or timings, so the weekly job comments on issue #67
only when a result changed since the last comment.

## Sandbox for third-party execution (`sandbox-run.sh`)

`sandbox-run.sh [--ro PATH]... [--rw PATH]... [--chdir DIR] [--env NAME=VALUE]... -- COMMAND ...` is the general form of
`nightly-sandbox.sh`: bubblewrap with no network, an empty environment (`--env` refuses token, secret and `GITHUB_*`/`ACTIONS_*`/`RUNNER_*`
names), read-only `/usr`, an empty `/tmp`, and only the named paths mounted, each at its own absolute path. `sandbox-setup.sh`
installs bubblewrap on a hosted ubuntu runner and checks the isolation. `conformance.yml` runs the native build (gcc, and the
pinned CLI for grammars without a committed parser) in it after a token-holding `native-ref -stage` step has fetched and verified
every input; the native executables built there still run unsandboxed in `ciconf` and `go test`. `bench.yml` and `nightly-diff.yml` split their fetch the same way (a token step with `native-ref -stage`, then an offline build step without the token) but are not sandboxed. Linux only; there is no local
equivalent on Windows.

## Owner-local pin move (pinbump)

For the owner-repository grammars (ADR-0024 rule 7: java, javascript, typescript with tsx, tsql) a pin move to a newer owner
release tag is mechanical, and CI produces the evidence while the owner opens the PR. Nothing here pushes, comments or
opens a PR by itself.

```
cd tools/gen && go run ./pinbump -pins pins.json -grammar java -tag v3.0.4 [-out DIR]
```

`pinbump` resolves the tag to a commit (read-only GitHub API; an annotated tag is followed), requires the commit to be ahead of
the pinned one and the tag to be a stable release or a release-less tag, downloads the API tarball of that commit and computes
what the Pins table below requires: `archiveSHA256` of the tarball bytes, `extractDir`/`archive` (`<repo>-<commit12>`),
`treeSHA256` and the `files` hashes over the unchanged `dirs`/`grammarDir`, `licenseSHA256` and `noticeSHA256`. It edits only
those lines of `pins.json` (grammars that share the commit, typescript and tsx, move together) and prints the PR body
skeleton with the owner CHANGELOG link. It refuses a repository outside `https://github.com/wotjr1649/`, an entry with patches,
npm inputs, an archive URL or any other extra field, a pinned file missing from the new tree, a new unpinned `scanner.c` or
`NOTICE`, a repository without `CHANGELOG.md`, and anything that is not one pin. It never writes the archive to disk and runs
nothing from it. `TSG_PINBUMP_LIVE=1 go test -run TestLive ./pinbump` (network) re-derives the committed owner pins from their
real archives and requires them to be equal.

Runbook (the workflow is `upstream-autopr.yml`; it is dispatched by the owner and holds no write token):

1. `gh workflow run upstream-autopr.yml -f grammar=<name> -f tag=<tag>`. The `propose` job summary shows the move (commits,
   compare URL, release and CHANGELOG links, licence hash change). Approve Environment `autopr-untrusted` for the run only
   after reading it: the `evidence` job then runs third-party code (`tree-sitter generate`, the scanner compile, wasm2go, native
   C builds and the native dumps) and uploads `autopr-regenerated` and `autopr-evidence` (regen cost, pin-move summary).
   It has no token, and its steps are split at the network boundary (next paragraph); read the log of each fetch step and of
   `Prepare and check the sandbox` before trusting the run: a failed isolation check stops it before any execute step.
2. On a new branch from `origin/main` download into new empty directories: `gh run download <run> -n autopr-proposal -D P`
   and `-n autopr-regenerated -D G`.
   Where the job stands in S140 terms: the *fetch* steps (`REGEN_PHASE=fetch bash tools/gen/regen.sh`, `pin-move.py --phase
   fetch`) are the only ones with network. They download and sha256-verify the pinned archives, the npm inputs of regenerated
   grammars and the downloaded large comparison inputs, and run nothing that was downloaded (wasm2go is compiled by `go
   install`, not run). The *execute* steps (`REGEN_PHASE=run`, `pin-move.py --phase run --sandbox tools/gen/sandbox-run.sh`)
   run offline in bubblewrap with an empty environment (no token, no runner files), the checkout and the archives read-only,
   and only the moved `grammars/<name>`, the work directory (`regen`, `out/pin-move/<lang>/<side>/{work,exe,corpus}`) and
   Go's build cache writable. Not inside the sandbox: this repository's own Go and Python that orchestrate and read the results
   (`gen`, `native-ref`, `ciconf`, `benchci`, `pin-move.py`, `git`), and the compile of wasm2go. Run locally the same way
   (Linux with bubblewrap; there is no sandbox on Windows, so use the unphased forms there):
   ```
   REGEN_PHASE=fetch bash tools/gen/regen.sh W <name>…                       # network
   bash tools/gen/sandbox-run.sh --ro "$PWD" --rw "$PWD/grammars/<name>" --rw W --ro W/dl --ro "$(go env GOROOT)" \
     --rw GOBUILD --chdir "$PWD" --env "PATH=/usr/bin:$(go env GOROOT)/bin" --env REGEN_PHASE=run --env CGO_ENABLED=0 \
     --env GOENV=off --env GOWORK=off --env GOTOOLCHAIN=local --env GOCACHE=GOBUILD/cache --env GOTMPDIR=GOBUILD/tmp -- \
     /usr/bin/bash tools/gen/regen.sh W <name>…                               # offline (W, GOBUILD: absolute paths)
   ```
   Limits: a release-form grammar module (`go.mod` without `replace`) needs `go mod download` of the root module in `gen`
   (`rootGoSum`), which the offline run cannot do; the v1 grammars are development form. A tampered archive cannot get past the
   fetch step's sha256 check, but a pinned archive that is itself hostile still runs inside the sandbox only.
3. Verify, then apply: `cd tools/gen && go run ./autopr -main ../.. -proposal P -regenerated G` (add `-apply` to copy). The
   guard refuses a `pins.json` change outside the candidate's entries, files outside `grammars/<name>/`, links, and changed
   `go.mod`/`go.sum`. For an independent check run `pinbump -out Q` locally and compare `Q/pins.json` with `P/pins.json`;
   for the bytes run `bash tools/gen/regen.sh <new-empty-dir> <name>…` and `git diff --exit-code grammars/`.
4. Commit `tools/gen/pins.json` and `grammars/<name>` only; before pushing check `git diff --stat origin/main...HEAD`
   (AGENTS.md). Open the PR with `gh pr create --body-file` from the printed skeleton: fill the evidence links, cite the owner
   CHANGELOG. The required checks (`regen`, `pin-move` evidence, conformance) re-derive everything on other jobs; a tampered
   artifact shows as regenerate drift. Merge needs the owner's explicit authority (merge commit).

## Runtime-only rehearsal (test only, report only)

Before a runtime pin move (a new tree-sitter patch tag, later 0.28) this measures what changes in the engine's results when
`lib/` moves and nothing else does. Nothing is written under `grammars/`, no pin changes, no PR is opened. A difference is a
result; the numbers are local measurements of the named inputs and identity, not parity evidence
([validation.md](../../docs/specs/validation.md)).

```sh
bash tools/gen/runtime-rehearsal.sh <new-empty-work-dir> <v0.27.3 | 40-hex commit> <pins-key> ...        # generation
bash tools/conformance/runtime-rehearsal.sh <ciconf-data-dir> <work-dir> <new-out-dir> <pins-key> ...    # measurement
```

- **Generation** downloads the runtime archive (the GitHub API tarball of the commit, as the pin does), extracts it into the
  work directory and runs `gen runtime-pins`, which hashes archive, tree and LICENSE into a **pins copy** (`<work>/pins.runtime.json`)
  that equals `pins.json` outside its `runtime` block (`gen` refuses any other difference). Then `regen.sh` runs with the
  `RUNTIME_REHEARSAL_*` variables, so fetching, hash checks, the pinned CLI, wasm2go and wasi-sdk are the production path, and
  `gen -runtime-rehearsal <copy>` writes each module to `<work>/out/<lang>`. That directory must be new and empty and outside
  `grammars/` (the boundary of `-balance-probe`); `-keep-module-form`, `-root-version` and `-balance-probe` are refused. The
  modules' `provenance.json` carries `"testOnly": "runtime-rehearsal"` and the candidate runtime identity.
- **Measurement** (`TestRuntimeRehearsalDump`, `tools/conformance/rehearsal`, `cmd/rehearsal-compare`) parses every ciconf input
  (corpus, seeded edits; optionally large inputs from `TSG_REHEARSAL_LARGE`) with the committed modules and, through a copy of
  `tools/conformance/go.mod` (`go -modfile`, replace lines to `<work>/out`), with the generated ones. Each table row has the
  hashes of the canonical dump and the `Fields()` dump of the fresh parse and, for edits, of the incremental reparse and the
  ChangedRanges, and whether incremental equals fresh. The summary lists per grammar and kind (corpus, edit, large): tree
  changed, same tree with changed fields, incremental changed, ChangedRanges changed, incremental-vs-fresh flipped. It needs no
  native executable and no recorded native result; it says nothing about which side agrees with C.
- CI: `.github/workflows/runtime-rehearsal.yml` (manual dispatch from `main` only; `permissions: {}`, no secrets, no caches)
  runs both steps on ubuntu and uploads the tables. The native C reference is built only there, to record the seeded edits.

## Runtime + CLI pair rehearsal (test only, report only, CI sandbox only)

A 0.28 move changes the runtime **and** the CLI (ADR-0027): the candidate CLI changes `parser.c`, the field maps (tree-sitter
#6050 changes how supertype fields are inherited) and `node-types.json`, which the runtime-only rehearsal cannot show. This
extends the runtime-only rehearsal with the CLI. The same limits apply: nothing under `grammars/`, no pin or PR, numbers are
measurements of the named inputs and identity, not parity evidence.

```sh
bash tools/gen/nightly-rehearsal.sh fetch <work>                                   # pinned CLI + grammar archives (verified)
bash tools/gen/cli-candidate.sh <work> 0.28.0                                       # candidate release asset + API facts; runs nothing
CANDIDATE_CLI_VERSION=0.28.0 bash tools/gen/nightly-rehearsal.sh run <work> [lang ...]   # CLI-only report (sandboxed)
RUNTIME_REHEARSAL_CLI_VERSION=0.28.0 RUNTIME_REHEARSAL_CLI_GZ=<work>/nightly/tree-sitter-linux-x64.gz \
  bash tools/gen/runtime-rehearsal.sh <new-empty-dir> <v0.28.0 | 40-hex> <pins-key> ...    # pair generation (sandboxed)
bash tools/conformance/runtime-rehearsal.sh <ciconf-data-dir> <dir> <new-out-dir> <pins-key> ...   # measurement, unchanged
```

- **The candidate CLI is code nothing pins.** It runs only through `nightly-sandbox.sh` (bubblewrap), the repository's one path for
  an unpinned CLI (`grammarpatch.Config.Unpinned`); the scripts refuse a non-Linux host or one without `bwrap` and there is no
  unsandboxed switch. `gen` runs the sandboxed `--version` first, after checking in trusted code that the binary is the
  decompressed archive whose sha256 the pins copy holds. The run needs no token: the asset and release facts are fetched
  anonymously (`cli-candidate.sh`, `jq`), and nothing but the sandbox executes the asset. Run it only where the workflow does
  (`runtime-cli-rehearsal.yml`), never on a developer host.
- **Pins copy.** `gen runtime-pins -cli-version X.Y.Z -cli-archive <asset>` additionally sets `tools.treeSitterCLI` and this
  host's entry of `tools.treeSitterCLIArchives` (the release URL and the sha256 of the downloaded asset; other platforms'
  archives belong to the committed version and are removed) and drops each grammar's `upstreamTestException` (today Swift's: it is
  bound to the committed CLI version, and the real move has to re-decide it). `gen` refuses a copy that differs from
  `pins.json` anywhere else, and a copy that moves the CLI unless `-cli-sandbox` is given (and `-cli-sandbox` without one).
  `runtime-identity.json` gains a `cli` block; provenance says `"testOnly": "runtime-cli-rehearsal"`.
- **CLI-only report** is `gen nightly-rehearsal` with the candidate release in the nightly's place (`-asset-prefix`, `-label
  candidate`, `-expect-version`: a release's `--version` names no build commit, so the identity is API size and digest against the
  bytes, the tag unchanged around the download, and the version the tag names). It adds a **field map** column to the table: the
  `ts_field_map_slices`/`ts_field_map_entries` of `parser.c` (entries, inherited entries, field names whose counts differ). The
  field-map cell is not part of the result digest (`parser.c` already is).
- **Pair tables** are the runtime-only tables (`rehearsal-compare`), over modules built with both candidates.
- CI: `.github/workflows/runtime-cli-rehearsal.yml`, manual dispatch from `main`, `permissions: {}`. It checks that the pair
  used the bytes the report verified (`runtime-identity.json` `cli.archiveSHA256` against `report.json`).

## Pins (`pins.json`)

Everything a generation consumes is pinned, and the identity of a generated module never depends on the host:

| Input | Pinned as |
|---|---|
| tree-sitter runtime, grammars | canonical `https://github.com/...` repository and full commit, archive sha256 (GitHub API tarball by default; grammar `archiveURL` preserves a pinned codeload URL), tree and file sha256 |
| wasi-sdk, binaryen | version plus the upstream release archive sha256 **per host platform** (`<GOOS>-<GOARCH>`; windows-amd64 and linux-amd64) |
| wasi-libc license texts | `wasiLibc`: the commit named by the sdk's `VERSION` file (the sdk ships no license text), tarball sha256, and each copied file's sha256; copied to `LICENSES/wasi-libc/` in every module and listed in its `provenance.json` outputs |
| wasm2go | module version and its `go.sum` `h1:` hash; built per host with `go install -trimpath` |
| host binaries | `localBinarySHA256`, checked only with `-verify-binaries`; never part of an identity |

`provenance.json` and the compiled `engine.Identity` record tool versions (`wasi-sdk`, `clang`, `binaryen`, `wasm2go`,
`wasm2go-sum`, `recipe`), not host binary hashes. Another host must reproduce the same `engine_gen.go` / `engine_gen.dat`.

## Regenerate

```
bash tools/gen/regen.sh <new-empty-work-dir> [lang ...]      # all 25 modules by default
ROOT_VERSION=v0.6.0 bash tools/gen/regen.sh <new-empty-work-dir> json  # switch JSON to the release go.mod form
```

`regen.sh` builds `gen`, prints the fetch plan (`gen -plan host`), downloads every archive into the new directory,
verifies its sha256 **before** extracting, builds wasm2go from the pinned version, then runs `gen` per module into
`grammars/<lang>`. `.github/workflows/regen.yml` runs it on Linux and requires `git diff --exit-code -- grammars/`.
Without `ROOT_VERSION`, `regen.sh` reads each selected grammar's existing `go.mod` (`gen -keep-module-form`). A
development module keeps `replace ../..`. A release module keeps its minimum root and has no `replace`. The drift
check therefore also works on a mixed tree. `ROOT_VERSION` (`gen -root-version`) applies to every grammar in that
invocation. Pass an explicit language list for a subset and use a separate invocation for each minimum root version.

`REGEN_PHASE=fetch|run` splits a run at its network boundary (the owner-local evidence workflow, Owner-local pin move above).
`fetch` builds `gen`, downloads and verifies the archives, builds wasm2go and fetches the npm inputs of the selected grammars
(`native-ref -stage`), and extracts nothing. `run` needs that work directory, downloads and builds nothing (a missing or
changed archive is an error), extracts the verified archives and runs `gen` without `-fetch-npm`; its `gen` calls are the same
as in an unphased run otherwise (`fetch_test.sh` compares them). Unset: both, as before.

A stopped run continues with `REGEN_RESUME=1 bash tools/gen/regen.sh <same-work-dir> [remaining langs ...]`: the work directory
may be non-empty, an archive already in it is downloaded again only if its sha256 does not match the pin (the check before
extraction is unchanged and applies to every reused file), and every extraction directory is replaced by a fresh extraction.
The language list is the only unit of resumption: the `== <lang>` lines of the stopped run's log show the last one reached, and
that language runs again from the start. `runtime-rehearsal.sh` still needs a new directory.

The modules are `bash`, `c`, `cpp`, `csharp`, `css`, `dart`, `golang`, `html`, `java`, `javascript` (including JSX), `json`,
`kotlin`, `php`, `postgres`, `powershell`, `python`, `r`, `ruby`, `rust`, `swift`, `tsql`, `tsx`, `typescript`, `xml`, and `yaml`. Each has a grammar-specific generated smoke-test sample.
Downloads allow three attempts with 1s/2s backoff only for transient transport failures. HTTP, certificate and local
write errors end that URL attempt; transient HTTP 408/429/5xx responses also receive bounded retries. A failed primary download or hash check then tries each configured mirror; sha256 verification remains mandatory before extraction. The retry self-check is
`bash tools/gen/fetch_test.sh`; `bash tools/gen/sandbox_run_test.sh` checks the argument handling of `sandbox-run.sh` against a stub `bwrap`.

Compare raw format-2 field-exception records with `python tools/gen/check-field-export.py --before BEFORE_TREE --after AFTER_TREE --jobs JOBS_JSON --out NEW_DIR`; exact arguments of the 2026-11-15 field-export-cost run (`q13/run.py`, `differential-final`), input hashes (`differential-jobs.json`) and results (`differential-final/receipt.json`) are kept in the maintainer-local evidence archive. The source and result identities are recorded in [engine-abi.md](../../docs/design/engine-abi.md#field-lookup-evidence).

## go.mod forms

- default (development): `require github.com/wotjr1649/go-treesitter v0.0.0` and `replace … => ../..`;
- `-root-version vX.Y.Z` or `vX.Y.Z-prerelease` such as `v1.0.0-rc.1` (release, ADR-0022; no build metadata): `require github.com/wotjr1649/go-treesitter vX.Y.Z`, no `replace`, and a `go.sum` with the root module's two `h1:` lines taken from
  `go mod download -json` through the default GOPROXY/GOSUMDB (generation fails if they are unavailable). The development
  form writes no `go.sum` and removes a stale one. `go.mod` and `go.sum` are not listed in `provenance.json`.

The release form cannot be built before the root tag exists; the generator's meta runner always uses its own local
`replace`, so generating in release mode works before then.

## Test-only balancing cancellation

`-balance-probe` adds reset observations and a no-reset negative control by including the unmodified pinned runtime
and product shim in `probe/balance.c`. It uses the normal recipe and memory provider patch. It requires a new empty
output outside `grammars/`, rejects `-root-version`, and marks its provenance `testOnly: "balancing-cancel"`; its wrapper
hash and extra exports are bound into its identity. These modules are test artifacts, never product grammar modules.

`bash tools/gen/balance-probe.sh <new-empty-work-dir> [lang ...]` fetches SHA-verified pinned inputs and builds all 25 probes
under `<work-dir>/probes/` and native references under `<work-dir>/native/`, without regenerating product modules.
With language arguments it builds only those probes and native executables, for example `... <work-dir> javascript`.
Then, from `tools/conformance`:

```sh
CGO_ENABLED=0 GOWORK=off TSG_BALANCE_PROBE_DIR=<absolute-work-dir>/probes \
  TSG_NATIVE_EXE_DIR=<absolute-work-dir>/native TSG_CONF_OUT=<absolute-work-dir>/out \
  go test -count=1 -timeout 90m -v -run '^TestBalancingCancel$' .
```

The nightly/manual Linux job `.github/workflows/balancing-cancel.yml` runs this lane. It is not a PR-required check.

## Recorded grammar patches (ADR-0023)

Each grammar's optional `patches` list keeps the existing single-file records: `file` (under `patches/<grammar>/`),
`source` (archive-root-relative), `sha256` (patch bytes), `beforeSHA256`, `afterSHA256`, and `upstreamReport` (HTTPS).
Only owner-approved patches may be added. C-only patches keep their existing identities and disclosure format.
No real grammar patch is introduced by the regeneration mechanism itself.
Recorded C-only patches exist for bash and ruby (`0001-heredoc-utf8`), yaml (`0001-no-early-eof`,
`0002-bound-serialized-indent-bytes`, `0003-widen-scanner-rows`), python (`0001-bound-serialized-indent-bytes`), rust
(`0001-block-comment-code-points`). HTML applies
`0001-greater-than-text` and `0002-bare-ampersand-text` before generation.
Go applies `0001-new-value-argument` before generation to accept Go 1.26 expression arguments to `new`.
Ruby applies `0002-global-variable-non-ascii` before generation to accept non-ASCII global-variable names, and
`0003-non-ascii-symbol` (`src/scanner.c`, after generation) so the scanner compares whole code points in plain `:symbol` names.
CSS applies `0001-non-latin1-names` and then `0002-non-latin1-value` before generation to accept non-Latin-1 names and
a single unquoted, unescaped identifier as a declaration value when it starts with a code point beyond Latin-1,
optionally after a hyphen. See the [migration notes](../../MIGRATING.md#css-non-latin-1-declaration-values)
for recovery and query capture changes.
XML applies `0001-non-ascii-names` (`common/common.mjs`) before generation and `0002-tag-name-code-points` (`xml/src/scanner.c`) after it.
PowerShell applies `0001-non-ascii-names` (`grammar.js`) before generation to accept non-ASCII variable, parameter, hash-key, member and type names (statement labels stay ASCII-only).
Python applies `0002-await-power-precedence` (`grammar.js`) before generation so that `await` binds tighter than `**`; its `0001` scanner patch applies after generation.
`gen -patch-status` lists 18 records in total: three each for Ruby and YAML, two each for CSS, HTML, Python and XML, and one each for Bash, Go, PowerShell and Rust. Retire each with an approved pin move to a source that contains the fix (for an owner-maintained repository, an owner release; ADR-0024 rule 7.6).
JavaScript retired `0001-jsx-bare-ampersand` with its owner v4.4.0 pin (`e5ada307a6f1741a573d5c8d4dafee9234330b1f`).
The fix first shipped in [owner v2.0.0](https://github.com/wotjr1649/tree-sitter-javascript/releases/tag/v2.0.0)
([fix commit](https://github.com/wotjr1649/tree-sitter-javascript/commit/4765cd79603fa478da221da50500162757859e20)).
PostgreSQL retired `0001-non-ascii-identifiers` and `0002-dollar-tag-code-points` with upstream v19.0.0,
which includes [upstream PR #102](https://github.com/gmr/tree-sitter-postgres/pull/102). See the
[retirement record](patches/postgres/README.md).
`native-ref -unpatched` supplies the required corpus, fuzz-seed and patch-regression baseline for active patches.

ADR-0027 sets `regenerate: true` for every grammar except entries with a recorded `generatorException`
(reason and exact failing input IDs). An exception retains the committed reference C. C# v0.24.0
retires the initial exception. Its two independent generations match upstream's committed sources, and
`regen.yml` runs the full behaviour gate in the group that contains C#. The original archive, tree and file pins
identify bytes from the pinned source. Generation adds identities for the generated files.
`gen` and `native-ref` share one implementation: verify the full archive, extract a private copy, apply grammar-input
patches, then run the pinned CLI twice on independent trees using `generate --abi 15 --js-runtime native`.
C/header patches apply after generation. Every resulting file must match. When generated C differs from committed C,
a patch records `generatedBeforeSHA256`/`generatedAfterSHA256` alongside the original reference hashes; the same
hash-checked patch bytes apply to each variant (YAML `0001-no-early-eof` uses this).

Selected `npmDependencies` are unpacked from the upstream `package-lock.json` tarball after SHA-512 integrity
verification; npm and install scripts never run. QuickJS resolves these packages from the grammar working
directory's `node_modules`. TypeScript and TSX load `third_party/tree-sitter-javascript/grammar.js` from their
shared owner archive via `common/define-grammar.js`. The vendored directory is covered by each pin's tree hash.
The pinned CLI uses its native JavaScript runtime for both forms.
npm tarballs are cached in `<dl>/npm` by integrity identity. Direct `gen` calls require explicit `-fetch-npm`
for a missing tarball; `native-ref` requires `-fetch`. `regen.sh` and `balance-probe.sh` opt in with `-fetch-npm`.
Without that flag, generation uses only verified cached tarballs and fails if one is missing. npm inputs are selected
from the verified upstream lockfile after source extraction, outside `-plan`; this explicit opt-in keeps generation
from silently adding network access. Corrupt cached tarballs fail instead of being replaced.

The CLI gzip and decompressed executable are checked against the per-platform pin before execution.
`grammarGeneration` provenance records CLI/runtime, input-tree hash (after grammar-input patches and npm supply),
lockfile/tarball/dependency identities, and generated source hashes. `native-ref` writes the same record under
`work/patches-<lang>/provenance.json`. Both compilers read C from this private result; the extracted source and
archive remain intact. `regen.sh` fetches the CLI; direct `gen` calls supply `-tree-sitter` and its pinned gzip
in `-dl`. `native-ref -fetch` downloads it on demand. Ordered single-file records represent multi-file patches.

`gen -patch-status [-patch-alert N]` lists all grammar patch counts, including zero; counts greater than `N` warn
(default 3). Both builders print the selected grammar's count. `PATCH_ALERT_THRESHOLD=N` configures the shell
entry points; `native-ref` accepts `-patch-alert N`. The synthetic integration test is enabled with
`TREE_SITTER_CLI_ARCHIVE=<pinned-host-gzip> CGO_ENABLED=0 go test ./...` from this module.

## Immutable release source mirror

`pins.json` has an ordered `mirrors` array of release-asset base URLs. The fetch plan's sixth TSV column contains
those bases with the exact archive filename appended (comma-separated; `-` means none). The primary URL is tried first;
transport/HTTP failure or a wrong SHA-256 tries the next mirror. Both `regen.sh` and `balance-probe.sh` check the original
archive hash before extraction. `native-ref -fetch` follows the same rule. Existing cached native archives are still
checked and a corrupt cache fails, rather than being silently replaced.

List the pinned archive candidates from all platforms (deduplicated TSV: filename, SHA-256, primary download URL,
kind `source`/`toolchain`; no header):

```sh
(cd tools/gen && CGO_ENABLED=0 go run . -mirror-assets) > release-assets.tsv
awk -F '\t' '$4 == "source"' release-assets.tsv > release-source-assets.tsv
```

The command lists 35 rows for the current pins (the `windows-arm64` CLI adds a `toolchain` row; the pre-add count was 34). The v0.6.0, v0.7.0, v1.0.0-rc.1 and v1.0.0 releases each mirror all 26 `source` archives plus
`SHA256SUMS` (v1.0.0-rc.1 and v1.0.0 have the same set as v0.7.0). The nine `toolchain` rows are excluded (the v0.6.0 and v0.7.0 releases predate the ninth). The v0.5.0 release mirrors its original 25 source archives plus `SHA256SUMS`.
The v0.6.0 inventory adds the Swift archive, the T-SQL owner release v2.8.0 archive `tree-sitter-mssql-3d42c1a55fb5.tar.gz`,
the Java v3.0.3 archive `tree-sitter-java-358048c1c6f9.tar.gz`, the shared TypeScript/TSX owner release v3.1.0 archive
`tree-sitter-typescript-c37edc69610d.tar.gz`, the JavaScript v4.4.0 archive `tree-sitter-javascript-e5ada307a6f1.tar.gz`,
the PostgreSQL upstream v19.0.0 archive `tree-sitter-postgres-83c0cc2f.tar.gz`, the PHP upstream v0.25.2 archive
`php-c1e13490bd65.tar.gz` and the C# upstream v0.24.0 archive `tree-sitter-c-sharp-d4bbe18103c3.tar.gz`.
The v0.6.0 base supplies fallback downloads for those archives. The v0.7.0 inventory changes one row: the Swift
archive `tree-sitter-swift-fef12360.tar.gz` replaces `tree-sitter-swift-a1d4a7b8.tar.gz`. The XML, CSS, Ruby and
PowerShell patches change generated files, not archives. The immutable v0.6.0 release does not contain the new Swift
archive; the v0.7.0 base supplies it.
Check the selected filenames against `runtime.archive`,
`wasiLibc.archive`, and each grammar's `archive` in `pins.json`, deduplicating TypeScript/TSX's shared archive;
the [publication procedure](../../docs/specs/publication.md#pinned-archive-release-assets) specifies the inventory
and digest checks. The v0.5.0 base carries the historical T-SQL origin archive
`tree-sitter-mssql-2e34d86ec58f.tar.gz`. The eight SDK/binaryen/CLI host archives are excluded until complete bundled notices can be
established. Those tools are fetched from their official releases with pinned SHA-256 checks and have no assets
in this release to provide mirror fallback, even if the fetch plan lists URLs at the configured bases.

The pins use v1.0.0 and then v1.0.0-rc.1 as mirror bases. All 26 source archives downloaded anonymously from the
published v1.0.0 base matched the pinned SHA-256 hashes.
A configured base can supply only the exact files already published there. A new source archive gains fallback coverage when a
carrying release is published and its base is configured. Published releases are immutable. This command does not
upload anything. `wasm2go` remains a Go module installed through Go's checksum-verified module mechanism
(`wasm2goSum`), not an archive in this list. The Go toolchain and system C compiler are host prerequisites, not
downloads managed by this pin file.

## Reviewed scanner patch expectations

The conformance matrix checks tracked `patches/<grammar>/scanner-expectations.json` files under ADR-0023.
The comparison uses fresh native dumps for the pinned corpus and kit inputs, fixed fuzz inputs, and the
same regression bytes used by the product tests. Native builds share the pinned generator run and C patch
prefixes. The unchanged YAML early-EOF step runs the existing whole-stack comparison.

When adding or changing a scanner patch, review a candidate file and its raw comparison before updating
the tracked expectations. For example, with the pinned archives in an absolute `$dl` directory, set `$work`
to a new absolute directory and run these commands from the repository root.

```sh
lang=yaml
mkdir -p "$work"
(cd tools/native-ref && go build -o "$work/native-ref" . && go build -o "$work/ciconf" ./ciconf && go build -o "$work/patchcompare" ./patchcompare)
"$work/native-ref" -pins tools/gen/pins.json -dl "$dl" -work "$work/build" -out "$work/exe" \
  -corpus "$work/corpus" -scanner-stages "$work/stages" "$lang"
"$work/ciconf" -pins tools/gen/pins.json -corpus "$work/corpus" -out "$work/data" \
  -lang "$lang" -kit tools/conformance/testdata/kit -inputs-only
ulimit -c 0
"$work/patchcompare" -scanner-build "$work/stages/$lang.json" -corpus "$work/data/corpus/$lang" \
  -fuzz-source tools/conformance/fuzz_test.go -regressions tools/conformance/testdata \
  -out "$work/evidence" -write-candidate "$work/candidate.json"
```

Match each changed case to the patch's documented effect. Fill in `reason` and `retireWhen` for each patch
and `review` for every changed clean baseline and recorded baseline crash. A baseline crash row lists its
class under `baselineCrashes` per `GOOS/GOARCH`; add each platform's class from that platform's run. Keep the candidate's exact
signatures and preserve unexplained failures for investigation. Re-run with a fresh `-out` directory and
`-expectations tools/gen/patches/$lang/scanner-expectations.json` in place of `-write-candidate`.
Check the Linux amd64 and arm64 conformance results before accepting the update. CI never writes the
sidecar. Pin changes require re-review and retirement deletes the affected entry.

## PostgreSQL regeneration cost

`postgres` uses the upstream v19.0.0 grammar inputs from `gmr/tree-sitter-postgres`. The generator gate retains the
[Korean identifier corpus](patches/postgres/corpus/korean-identifiers.txt) after patch retirement.
Its archived `postgres/src/parser.c` is an
LFS pointer; the original pointer and input tree remain pinned, and both builders compile the twice-generated C.
PL/pgSQL is excluded. The CLI is pinned for Windows x64, Linux x64/arm64 and macOS arm64.

Windows feasibility measurement: one CLI generation took about 180 seconds and 4.52 GiB peak commit. `grammarpatch`
allows 10 minutes per generation and runs the two independent generations sequentially. Balancing jobs have
60 minutes; regen group jobs have 90 minutes (PostgreSQL is alone in group g1, the others hold 8 grammars each, regenerated one after another); conformance, nightly and bench native builds also remain one grammar per job with 60 minutes.
The balancing job generates both a probe and a fresh native reference, so it performs four sequential CLI runs.
No generated-C cache or skip bypasses the drift check. Other regen groups fetch the PostgreSQL archive but do not generate it.

[GitHub's hosted-runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
list 16 GB RAM for public Ubuntu x64/arm64 and 7 GB for macOS arm64 (private Ubuntu: 8 GB). Each CLI run precedes
C compilation and the grammars of a group regenerate one after another, never at the same time. macOS has the least headroom; hosted results
remain pending and an OOM/timeout must fail visibly. Windows measurements do not establish hosted memory or timing.

The PostgreSQL regen group also runs the small patched and unpatched CLI integration tests using the
same verified CLI archive. A missing archive fails the step before Go can skip those tests. Pin-move CI
selects grammars from `pins.json`: adding `postgres` checks its new schema, and later pin changes require
the old/new native comparison. Its unpatched regeneration flag also prepares the pinned CLI for that job.
CLI errors (including OOM), compiler errors and timeouts propagate as job failures; no memory-dependent
skip or `continue-on-error` is used for PostgreSQL generation.

## Swift regeneration

`swift` uses unmodified `alex-pinkus/tree-sitter-swift` grammar inputs; upstream commits no `parser.c`, so
`regenerate: true`, `generateFrom: "grammar.json"` with the pinned CLI 0.27.2 produces `parser.c` and `node-types.json` twice
independently, for both engine and fresh native C builds. There are zero patches. Of the current 25 grammar
modules, Swift alone pins `reference: "none"`: no committed-parser comparison exists, and the gate explicitly
records `NOT_APPLICABLE_NO_COMMITTED_PARSER`. Direct `native-ref -reference swift` fails with that status.
The gate still requires candidate determinism, a strict generated-schema check, product-vs-fresh-native corpus,
seeded edits and field lookups, pinned large-input comparisons, and the upstream repository's own tests.
Swift reads the unmodified upstream-committed `src/grammar.json` (including emoji patterns); it never evaluates
`grammar.js`. Other grammars keep the default JS input. `grammarGeneration.generateFrom` and
`generateFromSHA256` identify the selected input before generation; the full input-tree hash is retained.
The sole owner-approved upstream-test exception is the CLI 0.27.2 outline query-path defect, recorded in
`pins.json` separately from generator exceptions. The original full-suite exit 1 and raw log are retained.
The gate requires all 313 corpus cases and eight highlight cases to pass, matches the exact query error, then
runs `tree-sitter query queries/outline.scm test/outline/outline.swift`; any other failure fails the gate.
A CLI pin move invalidates the exception; retire it after the fixed CLI passes the full suite.
The absent reference is not a pass for the remaining checks. The CLI generation takes about a second
on the Windows measurement host. The scanner's allocation-failure branch calls `fprintf(stderr, ...)` and `exit(1)`; the engine
host maps the resulting WASI `proc_exit` import to a trap (EngineFault), so `checkImports` allows it. See
[limitations](../../docs/reports/limitations.md#swift-v060).
