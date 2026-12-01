# Release-Critical status board

Updated 2026-12-01 for the v1.0.0 release (25 grammar modules, no new grammar tag, engine ABI 4).
The latest published release is v1.0.0 (see [Released](#released)); `@latest` selects v1.0.0.
Historical gate tables retain their original commits, pins and scope.
The v1.0.0-rc.1 soak was shortened to 3 days by an owner decision ([ADR-0028, Amendment 2026-11-28](../design/decisions/ADR-0028-root-stability-and-independent-grammar-versioning.md#amendment-2026-11-28-rc1-exit)) and ended 2026-12-01T05:11:38Z ([scope](#v100-release-scope), [gates](#v100-preparation-gates)).
The previous board for the `gotreesitter` carrier is in Git history at main `9ad82eb`.

## v1.0.0 release scope

v1.0.0 was published on 2026-12-01; its publication is recorded under [Released](#released). The scope and gate rows below were written before the tag and completed by the post-release update.

- **Release-Critical scope.** Root `v1.0.0` and the same 25 grammar modules, engine ABI 4, at the tags of the `v1.0.0-rc.1` combination: `css` `v0.8.0`,
  `python` `v0.7.0`, `swift`, `xml`, `ruby` and `powershell` at `v0.7.0` and 19 at `v0.6.0`. No grammar module gets a new tag and no grammar `go.mod` requires
  `v1.0.0`, so Go selects the new root only when a consumer asks for it or resolves `@latest`. The
  [migration notes](../../MIGRATING.md#upgrading-from-v100-rc1-to-v100) describe the upgrade and the
  [compatibility table](compatibility.md) binds each tested combination to its commits and evidence.
- **RC exit (owner decision, 2026-11-28).** The `v1.0.0-rc.1` soak is 3 days counted from the publication of its GitHub release, 2026-11-28T05:11:38Z, and ended
  2026-12-01T05:11:38Z ([ADR-0028, Amendment 2026-11-28](../design/decisions/ADR-0028-root-stability-and-independent-grammar-versioning.md#amendment-2026-11-28-rc1-exit);
  [validation](../specs/validation.md#root-rc-and-10-scope)). Conditions and results: (a) root defect reports in the window: none
  (`gh issue list`, `gh search issues` and `gh pr list` listed in the soak-exit record: no issue or pull request created in the window; issue #42 was updated only by the scheduled upstream watch; private reports confirmed by the owner: none);
  (b) scheduled runs on `main` in the window: nightly diff [46135893549](https://github.com/wotjr1649/go-treesitter/actions/runs/46135893549), [46253104785](https://github.com/wotjr1649/go-treesitter/actions/runs/46253104785), [46412700479](https://github.com/wotjr1649/go-treesitter/actions/runs/46412700479) (50/50 jobs each), balancing cancellation [46143963939](https://github.com/wotjr1649/go-treesitter/actions/runs/46143963939), [46262768625](https://github.com/wotjr1649/go-treesitter/actions/runs/46262768625), [46438441844](https://github.com/wotjr1649/go-treesitter/actions/runs/46438441844) (25/25 jobs each) and the weekly bench of 2026-11-29 [46268489667](https://github.com/wotjr1649/go-treesitter/actions/runs/46268489667) (125/125 jobs);
  (c) a final published-consumers check of `v1.0.0-rc.1` on five platforms: run [46677296541](https://github.com/wotjr1649/go-treesitter/actions/runs/46677296541), passed on all five platforms. The weekly upstream watch keeps its known external
  `wasm2go` finding; its exception (limitations row 40) covers the watch runs up to and including 1.0: [46439680415](https://github.com/wotjr1649/go-treesitter/actions/runs/46439680415) (2026-11-30). The same run also reported a new `swift` warning (nvim-treesitter pins `alex-pinkus/tree-sitter-swift` at `a8bf5cf40bf3` of 2026-11-28; the pin here is `fef1236022cc`), which the owner classified on 2026-12-01 as external: a grammar-pin freshness notice, not a root defect; the `swift` pin move is a separate pin move after 1.0.
- **Candidate and release commit.** The 1.0 candidate is the gated candidate `8e3b27146ae7a34c8fb7a6850420151c03f36648` (the
  [declaration](https://github.com/wotjr1649/go-treesitter/pull/180#issuecomment-7206947173), SHA-256 `9d4f4de61eb49a9ac35508912dde3b24cf7aaa440da1f3cfc0c9a5a9b622befc`): the step 1
  gates, including the scoped nightly diff (run [45920184625](https://github.com/wotjr1649/go-treesitter/actions/runs/45920184625)), are its runs. `main` was frozen except soak records
  from 2026-11-28 until the release commit [`9aab5ab`](https://github.com/wotjr1649/go-treesitter/commit/9aab5ab7560abe9591c7713f2100e6b43b1a7c63) (the merge of [#185](https://github.com/wotjr1649/go-treesitter/pull/185)), so the release commit is the candidate plus documentation and data plus PR #184
  (merged since `v1.0.0-rc.1`: PR [#183](https://github.com/wotjr1649/go-treesitter/pull/183), the grammar release form, whose `go.mod`/`go.sum` changes PR #184 reverted, and PR [#184](https://github.com/wotjr1649/go-treesitter/pull/184)). No separate step-1 nightly diff runs on the release commit: the owner declared the 1.0 candidate to be `8e3b271` ([ADR-0028, Amendment 2026-11-28](../design/decisions/ADR-0028-root-stability-and-independent-grammar-versioning.md#amendment-2026-11-28-rc1-exit), item 5). Tags, tag pushes, the GitHub release and its publication each require separate owner authority.
- **Candidate-to-release diff** (`git diff --name-only --no-renames 4c2c3cf 9aab5ab`: 21 paths; `git diff --name-only --no-renames 8e3b271 9aab5ab` for the candidate: 22 paths). The rule that covers each group:
  - Root code, `go.mod`, `go.sum`, `internal/`, `experimental/`, `testdata/`: 0 paths. A change here cuts a new RC; none was made.
  - `.github/workflows/api-guard.yml` and `published-consumers.yml` (PR #184: baseline tag and default inputs), `tools/gen/pins.json` (PR #184: `mirrors` only; the pins SHA-256 at the release commit is `aa722a2b74def413cb11741a58cc671c905d662ca26fc061c74c317c02eb26dd`), `tools/bench/go.mod`,
    `tools/conformance/go.mod`, `tools/gen/README.md` and `tools/lane/published_consumers.py` (PR #184): classified separately and recorded with this diff (ADR-0028 amendment item 5; the lane driver with the CI workflows it runs). No grammar module changed.
  - `docs/specs/publication.md`, two lines of PR #184 (the step-11 example and the archive count): a record-only change, owner classification of 2026-11-28; no rule changed
    (`git diff 4c2c3cf 4eb35de -- docs/specs/publication.md`).
  - `docs/design/decisions/ADR-0028-*.md` and `README.md` in that directory, one clause each in `docs/specs/validation.md` and `docs/specs/publication.md`: the Amendment 2026-11-28, an owner decision on the rc.1 release
    schedule only. It changes no root code, public API or behavior contract and does not cut a new RC. Later RCs keep 14 days.
  - Documentation and data (`README.md`, `MIGRATING.md`, `docs/reports/`, `tools/lane/published-consumers/v1.0.0.json`): the 1.0 documentation commit.
  - `SECURITY.md`, `docs/README.md`, `docs/guides/getting-started.md`: wording that ends the Preview (owner decision of 2026-11-28); no rule changed.
  The rc.1 rule below that a path outside the documentation and data paths "needs a new candidate" was written for the diff from the rc.1 candidate to its release commit. For the diff from the rc.1 release commit to
  1.0, ADR-0028 amendment item 5 governs.
- **Root changes since `v1.0.0-rc.1`.** None. The root `v1.0.0` tree equals the `v1.0.0-rc.1` tree in root code, public API and `go.mod`; the root ZIP differs only in documentation (including the record-only line in `docs/specs/publication.md`
  and the amendment clauses), CI workflow and lane-driver defaults, and the `v1.0.0` profile; its `h1` differs because the module version is part of the ZIP, and the `go.mod` hash is unchanged.

## v1.0.0 preparation gates

Gate results on the candidate `8e3b271` are those of the [v1.0.0-rc.1 table](#v100-rc1-preparation-gates); they bind root code that `v1.0.0` does not change. The rows below belong to the soak window and to the release commit
[`9aab5ab`](https://github.com/wotjr1649/go-treesitter/commit/9aab5ab7560abe9591c7713f2100e6b43b1a7c63).

| Gate | v1.0.0 result | Scope |
|---|---|---|
| RC exit (soak) | **PASS** (owner, 2026-12-01) | The three conditions of the amendment and the classified diff above; the record is the local soak-exit file of 2026-12-01. |
| Scheduled runs in the soak window | **PASS**, 7/7 runs on `4eb35de` | Nightly diff [46135893549](https://github.com/wotjr1649/go-treesitter/actions/runs/46135893549), [46253104785](https://github.com/wotjr1649/go-treesitter/actions/runs/46253104785), [46412700479](https://github.com/wotjr1649/go-treesitter/actions/runs/46412700479) (50/50 jobs each), balancing cancellation [46143963939](https://github.com/wotjr1649/go-treesitter/actions/runs/46143963939), [46262768625](https://github.com/wotjr1649/go-treesitter/actions/runs/46262768625), [46438441844](https://github.com/wotjr1649/go-treesitter/actions/runs/46438441844) (25/25 jobs each), weekly bench [46268489667](https://github.com/wotjr1649/go-treesitter/actions/runs/46268489667) (125/125 jobs), all on `main` after 2026-11-28T05:11:38Z. Observations that the owner's condition (b) requires to pass; not declared gate runs. |
| Final published-consumers check of the RC | **PASS**, 5/5 jobs | Root `v1.0.0-rc.1`, profile `v1.0.0-rc.1`, five platforms, run [46677296541](https://github.com/wotjr1649/go-treesitter/actions/runs/46677296541) on `4eb35de`. In attempt 1 no hosted runner acquired the `darwin/arm64` job (cancelled with no step run; owner classification: external); attempt 2 re-ran only that job, the four other jobs are those of attempt 1. |
| Upstream watch (observation) | **FAIL**, E1, 1/2 jobs (`watch` failed, `issue` passed); external | The latest scheduled runs before the tag: [46439680415](https://github.com/wotjr1649/go-treesitter/actions/runs/46439680415) (2026-11-30), two unaccepted warnings: the `wasm2go` finding and a new `swift` warning (nvim-treesitter pins `alex-pinkus/tree-sitter-swift` at `a8bf5cf40bf3` of 2026-11-28; the pin here is `fef1236022cc`), which the owner classified on 2026-12-01 as external: a grammar-pin freshness notice, not a root defect; the `swift` pin move is a separate pin move after 1.0. The `wasm2go` finding of [limitations](limitations.md) row 40 is covered by the owner's per-case exception up to and including 1.0. |
| API compatibility | No incompatible change: no Go file differs from `v1.0.0-rc.1`, so the diff against `v0.7.0` is the 11 additions of the [rc.1 row](#v100-rc1-preparation-gates) (derived, not a new run) | Derived from the empty Go-file diff against `4c2c3cf`; no new `apidiff` run. The `api-guard` push run on the release commit compares with `v1.0.0-rc.1` ([46689499366](https://github.com/wotjr1649/go-treesitter/actions/runs/46689499366), passed). |
| Push runs on the release commit | **PASS**, 52/52 jobs | The six push workflows on [`9aab5ab`](https://github.com/wotjr1649/go-treesitter/commit/9aab5ab7560abe9591c7713f2100e6b43b1a7c63): API guard [46689499366](https://github.com/wotjr1649/go-treesitter/actions/runs/46689499366), pin-move [46689499131](https://github.com/wotjr1649/go-treesitter/actions/runs/46689499131), Windows [46689499424](https://github.com/wotjr1649/go-treesitter/actions/runs/46689499424), Engine [46689499111](https://github.com/wotjr1649/go-treesitter/actions/runs/46689499111), conformance [46689499431](https://github.com/wotjr1649/go-treesitter/actions/runs/46689499431), Regeneration [46689499178](https://github.com/wotjr1649/go-treesitter/actions/runs/46689499178), all first attempts except Engine: in its attempts 1 and 2 no hosted macOS arm64 runner acquired `grammar (macos-latest, Go 1.27.x, shard 2)` (cancelled with no step run, which also failed `engine (macos-latest)` and `engine-gate`); the owner classified this as external and approved re-running only the failed jobs, which passed in attempt 3. |
| Root ZIP rehearsal (step 1) | **PASS** | Commit [`9aab5ab`](https://github.com/wotjr1649/go-treesitter/commit/9aab5ab7560abe9591c7713f2100e6b43b1a7c63), Windows amd64, Go 1.27.4, file `GOPROXY`, empty module cache, no `replace`: root `v1.0.0` with all 25 grammars at the `v1.0.0-rc.1` combination tags. Root ZIP 711,211 bytes, 192 entries, SHA-256 `ab40b7b22cc4a60ca90d622c10184ad1c0174fc42820ac82508d7ba7d51e0ca7`, reproducible (two packs and `modulezip` identical); ZIP `h1:sw4blNTwqkbXtn77j9BcRBn1x1r1CLna06J1Dr64pDc=`, `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=` as expected. Root-only, mixed and six single-grammar consumers passed; their `go.sum` lines equal the checksum database. |
| Tag/proxy resolution (steps 3 and 6) | **PASS** | `GOPROXY=direct` and `https://proxy.golang.org` resolve `v1.0.0` to [`9aab5ab`](https://github.com/wotjr1649/go-treesitter/commit/9aab5ab7560abe9591c7713f2100e6b43b1a7c63) (annotated tag object `888dbd93`, time 2026-12-01T16:18:03Z) with the rehearsal checksums, and `sum.golang.org` holds both lines; `@latest` and the version list give `v1.0.0`. Root-only and mixed consumers passed on both routes on Windows amd64, Go 1.27.4 (graph, build, 25 parses, `go mod verify`, `linux/arm64` build). |
| Hosted published-consumers run | **PASS**, 5/5 jobs | Profile [`v1.0.0.json`](../../tools/lane/published-consumers/v1.0.0.json), five platforms, run [46724931647](https://github.com/wotjr1649/go-treesitter/actions/runs/46724931647) on [`9aab5ab`](https://github.com/wotjr1649/go-treesitter/commit/9aab5ab7560abe9591c7713f2100e6b43b1a7c63), first attempt. |
| Draft assets, publication, published mirror assets and configured-base check (steps 7 to 11) | **PASS** | 27 assets: the 26 source archives and `SHA256SUMS`, the same set as `v1.0.0-rc.1`; draft and published digests matched the inventory; `gh release verify v1.0.0` passed; anonymous download of all 27 assets from the published base matched and `gh release verify-asset` passed for each, and, after the post-release update, from the configured first base. |

## v1.0.0-rc.1 release scope

- **Release-Critical scope.** Root `v1.0.0-rc.1` (a pre-release) and the same 25 grammar modules, engine ABI 4. Two modules get new tags:
  `css` `v0.8.0` (the declaration-value patch, [#138](https://github.com/wotjr1649/go-treesitter/pull/138)) and `python` `v0.7.0` (the `await` patch, [#139](https://github.com/wotjr1649/go-treesitter/pull/139)). Each declares root
  `v0.7.0` as its minimum, so no grammar `go.mod` requires the RC and Go selects the RC root only when a consumer asks for it (owner
  decision, 2026-11-26). The other 23 modules keep their published tags: `swift`, `xml`, `ruby` and `powershell` at `v0.7.0` and 19
  at `v0.6.0`. The [migration notes](../../MIGRATING.md#upgrading-from-v070-to-v100-rc1) describe the consumer-visible changes and
  the [compatibility table](compatibility.md) binds each tested combination to its commits and evidence.
- **Root changes since v0.7.0** (`git diff v0.7.0..8e3b271`): parser, pool and tree guards ([#141](https://github.com/wotjr1649/go-treesitter/pull/141)), per-call
  `MatchLimit` ([#145](https://github.com/wotjr1649/go-treesitter/pull/145)), opt-in query budgets, an additive API ([#143](https://github.com/wotjr1649/go-treesitter/pull/143), [ADR-0030](../design/decisions/ADR-0030-query-budgets.md)),
  the snapshot `childCount` column removed ([#152](https://github.com/wotjr1649/go-treesitter/pull/152)),
  single-copy initial engine memory ([#154](https://github.com/wotjr1649/go-treesitter/pull/154)), engine live-state cleanup on address
  reuse ([#166](https://github.com/wotjr1649/go-treesitter/pull/166)), and `ErrQueryMatchLimit` matching `ErrResourceLimit`
  ([#168](https://github.com/wotjr1649/go-treesitter/pull/168)). The diff changes 17 root code files (1,106 lines added and 299 removed in
  total), including `internal/engine/memory.go`; besides the pull requests above, [#127](https://github.com/wotjr1649/go-treesitter/pull/127), [#140](https://github.com/wotjr1649/go-treesitter/pull/140), [#162](https://github.com/wotjr1649/go-treesitter/pull/162) and
  [#164](https://github.com/wotjr1649/go-treesitter/pull/164) change only doc comments (#127 adds `doc.go`), and [#153](https://github.com/wotjr1649/go-treesitter/pull/153) changes only Markdown (the `ChildByFieldName` wording tied to the module's pinned runtime).
- **Release policy (ADR-0028, [publication.md](../specs/publication.md#multi-module-release)).** The candidate `C` is a single main commit
  ([`8e3b27146ae7a34c8fb7a6850420151c03f36648`](https://github.com/wotjr1649/go-treesitter/commit/8e3b27146ae7a34c8fb7a6850420151c03f36648), the merge of [#180](https://github.com/wotjr1649/go-treesitter/pull/180)), frozen after the [declaration](https://github.com/wotjr1649/go-treesitter/pull/180#issuecomment-7206947173) (SHA-256
  `9d4f4de61eb49a9ac35508912dde3b24cf7aaa440da1f3cfc0c9a5a9b622befc`). The owner set no fixed date for `C`.
  The release commit [`4c2c3cf`](https://github.com/wotjr1649/go-treesitter/commit/4c2c3cf9f2dc7ec79445ce9743e1efc3bd2fae27) (the merge of [#182](https://github.com/wotjr1649/go-treesitter/pull/182)) has `C` as an ancestor and differs from it only in these paths: `MIGRATING.md`, `README.md`,
  `docs/reports/` and `tools/lane/published-consumers/` (`git diff --name-only --no-renames 8e3b271 4c2c3cf`: `MIGRATING.md`, `README.md`,
  `docs/reports/compatibility.md`, `docs/reports/grammar-support.md`, `docs/reports/limitations.md`,
  `docs/reports/release-critical-status.md` and `tools/lane/published-consumers/v1.0.0-rc.1.json`). A path
  anywhere else (root code and tests, `internal/`, `go.mod`, the contracts under `docs/specs` and `docs/design`, workflows, grammars, pins)
  is a root, contract or input change and needs a new candidate. A change to root code, the public API or contracts cuts a new RC and repeats
  the affected gates; 14 days without root defect reports lead to 1.0, with owner approval. Tags, tag pushes, the GitHub release and its
  publication each require separate owner authority.

## v1.0.0-rc.1 preparation gates

Candidate: [`8e3b27146ae7a34c8fb7a6850420151c03f36648`](https://github.com/wotjr1649/go-treesitter/commit/8e3b27146ae7a34c8fb7a6850420151c03f36648) (main after the merges listed above). Every hosted gate run below reports it as its head SHA. The pins SHA-256 is
`7dce99ecb96294a661fc5055b7b09d00d6088fa873c4a3fadc77dacf04b7a3d9`; the candidate uses tree-sitter runtime and CLI 0.27.2, recipe `v2-O3` and engine ABI 4. Product results use
`CGO_ENABLED=0`. The declared gate runs are listed with their counts. The six CI gates use the first-attempt push runs on C.
If a push run was superseded or main moved past C, the declaration records a full dispatch at C for the missing workflow
([validation contract](../specs/validation.md#main-push-runs)). Each CI gate counts as passed only when its `*-gate` job
(`windows-gate`, `regen-gate`, `conformance-gate`, `engine-gate`, `api-guard-gate`, `pin-move-gate`) succeeded, the job list equals
the one in the declaration and no job was skipped. Failed or unstarted runs keep their first results. The declaration classifies
them and records the outcome. Every hosted run finished on its first attempt and none was re-run. All ten gate runs passed. The
upstream-watch observation failed on one external warning, which the owner recorded as a per-case exception (see Source watch
below and [limitations](limitations.md), row 40).

| Gate | v1.0.0-rc.1 candidate result | Scope |
|---|---|---|
| Windows CI | PASS, 4/4 jobs | Licence checks and the diagnostic CGO race job. Native Windows amd64/arm64 product execution (CGO 0) is in Engine CI. [45917256568](https://github.com/wotjr1649/go-treesitter/actions/runs/45917256568) |
| Grammar pin move evidence | PASS, 3/3 push jobs, diff skipped | The push supplies no explicit comparison refs. The CSS value patch and the Python `await` patch have their own old/new evidence in the [schema register](../validation/grammar-schemas.md). [45917256700](https://github.com/wotjr1649/go-treesitter/actions/runs/45917256700) |
| Reproducible generation | PASS, E3, attempt 1, 7/7 jobs | Four Linux amd64 groups regenerate all 25 grammar modules and compare them with the committed bytes, including `css` and `python`; the aggregate passed. [45917256552](https://github.com/wotjr1649/go-treesitter/actions/runs/45917256552) |
| Conformance | PASS, E5 (retained known gaps: E3), 14/14 jobs | Five grammar groups on each Linux architecture (amd64 and arm64) and one aggregate per architecture: native dumps, seeded edits and ranges, raw query matches, strict fresh/edited fields, symbol lookups and retained known gaps. The group filters select and run their tests: each of the ten group jobs passed its three `go test` steps (the native comparisons, the query tests, and the fuzz seeds and examples), `TestMemoryLimitRealEngine` passed in group `g3` and `TestQueryMatchLimitIsPerCall` in group `g5` on each architecture. [45917256637](https://github.com/wotjr1649/go-treesitter/actions/runs/45917256637) |
| Engine CI | PASS, E3, 21/21 jobs | Grammar shard jobs, the engine jobs (native Linux amd64/arm64, macOS arm64, Windows amd64/arm64 on Go 1.27.x, Linux amd64 on the oldest supported Go 1.26.x; their `Engine and root package` step also runs the root `TestAPIInventory`) and `engine-consumer-compat`, which is not the exact-version ZIP rehearsal. [45917256641](https://github.com/wotjr1649/go-treesitter/actions/runs/45917256641) |
| API compatibility | PASS, E3: no incompatible change reported | `api-guard` runs `apidiff` of the root API against `v0.7.0` and the struct-literal check; the first column says whether either reported an incompatible change (the query budgets are additions by design, [ADR-0030](../design/decisions/ADR-0030-query-budgets.md)). The hosted job prints only incompatible changes; the full compatible diff, from a local run of the same pinned `apidiff` (`tools/apiguard`) on the root package (its Go files are identical to `8e3b271`) against `v0.7.0`, lists 11 additions and no incompatible change: `(*Tree).MatchesWithOptions`, `NewQueryWithOptions`, `QueryCompileOption`, `QueryMatchOption` and the seven `WithMaxQuery*` options (`Captures`, `MemoryBytes`, `MetadataBytes`, `PredicateWork`, `RegexUnits`, `Results`, `SourceBytes`). `TestAPIInventory` belongs to the engine row. [45917256629](https://github.com/wotjr1649/go-treesitter/actions/runs/45917256629) |
| Speed / memory bench (hosted, exactly one run) | PASS, E4, 125/125 grammar/platform jobs | Paired product/native speed and memory on hashed large inputs and the pinned small corpora, all 25 grammars on Linux amd64/arm64, macOS arm64 and Windows amd64/arm64, with the declared parameters (5 rounds x 5 reps for large inputs, 3 x 7 for small files, 3 fresh processes per memory condition). The criteria are fixed: large-input geomean at most 2.5x native, small files at most 1 ms or 2.5x native, peak at most 100x the input plus 64 MB, private-byte growth at most 16 MB. Every job passed every measured criterion. The highest large-input geomean was 2.243x native (YAML, Linux amd64); the highest on the other platforms were 2.216x on Linux arm64 and 2.146x on macOS arm64 (both Python), 1.904x on Windows amd64 (XML) and 1.975x on Windows arm64 (Python). All 8,184 eligible small files passed on each platform. All 86 memory rows per platform passed and returned every engine region after `Close`; the highest peak was 0.927 of its limit (Ruby, macOS arm64) and the largest private-byte growth 5.0 MiB (macOS arm64, after the ADR-0022 adjustment). Exceptions: none. [45920175363](https://github.com/wotjr1649/go-treesitter/actions/runs/45920175363) |
| Windows amd64 local bench | PASS, E4, maintainer-local, 25/25 grammars | Candidate `8e3b271`, Windows amd64, Go 1.27.4, `CGO_ENABLED=0`, all 25 grammars with the declared repetitions, one run. Every measured criterion passed: the highest large-input geomean was 1.766 (Python; limit 2.5), all 8,184 small files passed, private-byte growth was at most 5.7 MiB (limit 16) and every engine region was returned. Smallest peak margin: the Ruby snapshot of `gb18030-tbl.rb`, 177.6 MiB against the 193.5 MiB limit (0.918 of the limit). The host was not idle, a deviation from the declared idle host: the owner waived the reboot, other user sessions stayed open, and an unrelated process of about 6 GB ran during the preparation phase, which ended before measurement started; the CPU load before each grammar's measurement, 29 to 66 %, was recorded and is not a criterion. The evidence covers these inputs and this host only and is not E5. Declaration record: SHA-256 `9d4f4de61eb49a9ac35508912dde3b24cf7aaa440da1f3cfc0c9a5a9b622befc`; its local-bench row quotes the machine-read bench declaration, SHA-256 `2f063162b103a524ec4c25f9ad61bbdfa781cce5c377b52777db8b8ecede56b4`. |
| Balancing cancellation | PASS, E5 probe builds, 25/25 jobs | Linux amd64. Across the pinned big and follow-up inputs, 6,175 stops landed in balancing and all 8,618 next parses matched the native reference; the JSON no-reset control disagreed in all three comparisons. [45920180138](https://github.com/wotjr1649/go-treesitter/actions/runs/45920180138) |
| Nightly diff | PASS, E5 for sampled cases, 50/50 jobs | All 25 grammars on Linux amd64/arm64. Seed `100782277401`, four minutes per grammar and 30 seconds per Go fuzz target. [45920184625](https://github.com/wotjr1649/go-treesitter/actions/runs/45920184625) |
| Upstream watch (observation, not a gate) | **FAIL**, E1, 1/2 jobs (`watch` failed, `issue` passed); external, per-case exception ([limitations](limitations.md), row 40) | 1 unaccepted warning: `wasm2go` is pinned at `v0.4.21` and its newest stable release is `v0.4.23`. See Source watch below. [45920188239](https://github.com/wotjr1649/go-treesitter/actions/runs/45920188239) |
| Root ZIP rehearsal (step 1) | PASS, local E3 packaging | Commit [`4c2c3cf`](https://github.com/wotjr1649/go-treesitter/commit/4c2c3cf9f2dc7ec79445ce9743e1efc3bd2fae27), Windows amd64, Go 1.27.4, file `GOPROXY`, empty module cache, no `replace`: root `v1.0.0-rc.1` with all 25 grammars at their `v0.6.0` tags. The module graph was exact; the build, the parse smoke test (25/25) with `CGO_ENABLED=0`, `go mod verify` and the `linux/arm64` build passed. Root ZIP 704,390 bytes, 191 entries, SHA-256 `fbaed91db6106f7bf85151d7941cac5ff54126d29ab5391718b068b202959266`, reproducible (two `archive/zip` packings and `tools/modulezip -version` identical), file list equal to the tracked files minus the nested modules. Go checksums: ZIP `h1:3KU+HZhkBJkijAQ9RqugW7W4nxEoiQb17JfuZqO9CgU=`, `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=`. |
| New-grammar ZIP rehearsal (steps 1 and 4) | PASS, local E3 packaging, 8 consumers | Release-form commit `5ba8627` (its grammar trees equal the tagged merge [`15657ad`](https://github.com/wotjr1649/go-treesitter/commit/15657ade2b837bb84743ecdc6ec80f52533ecc0b)), file `GOPROXY`, Windows amd64, Go 1.27.4: all eight consumers of the `v1.0.0-rc.1` profile, `css` `v0.8.0` and `python` `v0.7.0` each alone at root `v0.7.0` (Go selected `v0.7.0`), `swift`, `xml`, `ruby` and `powershell` each alone at root `v0.6.0`, the root-only consumer and the mixed consumer (root `v1.0.0-rc.1`, the two new tags, four carried-forward `v0.7.0` tags, 19 `v0.6.0` tags). Each passed MVS selection, build, parse smoke, `go mod verify` and a `linux/arm64` cross-build. Grammar ZIPs SHA-256 `48c076cc1dc7b52ce1fb185999e71f68b815d5c964a5c54be930dd4fad0a86ed` (`css`) and `8fbfa45a913a843c44966a422a0b0d050f8e3e35029ba7db6e1c0e5a23d07371` (`python`), reproducible (two packings equal to `tools/modulezip`). |
| Candidate source-row inventory | PASS, local E1 | `gen -mirror-assets` on `8e3b271` listed 35 rows: 26 `source` and 9 `toolchain`. The draft upload is the 26 source archives plus `SHA256SUMS` (27 assets; the pins' source set is unchanged since v0.7.0). |
| Tag/proxy resolution (steps 3 and 6) | PASS, read-only publication checks | Root (step 3, 2026-11-28T01:08Z, empty module, checksum database on): `GOPROXY=direct` and `https://proxy.golang.org` both resolve `v1.0.0-rc.1` to `4c2c3cf` (Time 2026-11-28T00:39:38Z) with ZIP `h1:3KU+HZhkBJkijAQ9RqugW7W4nxEoiQb17JfuZqO9CgU=` and `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=`, equal to the step-1 rehearsal; `go list -m github.com/wotjr1649/go-treesitter@latest` stays `v0.7.0`. Grammars (step 6): `python` `v0.7.0` resolves on both routes with `h1:m4qljGWQ8bfohZhK1DQFD4bc6AoDVPdR/ZPO2s4m9fY=` and `go.mod` `h1:2tbD20qDn+K7UFI9emfDrWmNK/IhbVMl4oLQXYRvdJ4=`, equal to the rehearsal. For `css` `v0.8.0` the first lookups (02:27 to 02:42Z) returned 404 from proxy.golang.org and sum.golang.org (server side `Failed to connect to github.com port 443`, a transient proxy-side GitHub connection failure, then the negative cache); from 02:59Z both routes resolve it with `h1:o6tCHSoyq81g5zPEy081v67OvaHBDy5c/aW6XnlM28U=` (`go.mod` `h1:GgpIuQFVzeVuov3B5MbaHbt+tqPjMc5uYa/QRgvgxmU=`), equal to the rehearsal. sum.golang.org now records both lines of each new grammar tag. |
| Hosted published-consumers run | PASS, 5/5 platforms (run 46100762910); one earlier external failure kept | Five platforms, profile [`v1.0.0-rc.1.json`](../../tools/lane/published-consumers/v1.0.0-rc.1.json). Root-only window: run [46094461299](https://github.com/wotjr1649/go-treesitter/actions/runs/46094461299) (root `v1.0.0-rc.1`, combination `v0.7.0`, on `4c2c3cf`, before the grammar tags) succeeded on 5/5 platforms. RC profile: run [46098751643](https://github.com/wotjr1649/go-treesitter/actions/runs/46098751643), dispatched right after the grammar tags, failed on all five platforms; only the `mixed` and `single-css` consumers failed, because `css` `v0.8.0` was still a 404 on the proxy (external; kept, not re-run). With owner approval, one re-dispatch, run [46100762910](https://github.com/wotjr1649/go-treesitter/actions/runs/46100762910) (head `15657ad`, attempt 1), succeeded on 5/5 platforms (linux/amd64, linux/arm64, darwin/arm64, windows/amd64, windows/arm64). |
| Draft assets, publication and published mirror assets (steps 7 to 10) | PASS, read-only publication checks | Draft pre-release `v1.0.0-rc.1 release candidate` with 27 assets: the 26 source archives (the source rows of `gen -mirror-assets`, hashes equal to the pins) plus `SHA256SUMS`, the same set as v0.7.0. The remote digests matched local `SHA256SUMS` 27/27, none missing or extra. Published 2026-11-28 05:11:38 UTC as an immutable GitHub pre-release, not marked latest; `gh release verify v1.0.0-rc.1` verified the attestation for tag object `c6bf942e` and all 27 asset digests. All 26 source rows downloaded anonymously from the published base matched the row and `SHA256SUMS` (26/26). See [Released](#released). |

- **Scheduled runs.** The scheduled bench, nightly-diff, balancing and upstream-watch workflows that started while main equalled `8e3b271` are
  extra observations, kept and reported, not declared gate runs. By 2026-11-27T23:23Z two had run: nightly diff [45986575257](https://github.com/wotjr1649/go-treesitter/actions/runs/45986575257)
  (success, 50/50 jobs) and balancing cancellation [46003999181](https://github.com/wotjr1649/go-treesitter/actions/runs/46003999181) (success, 25/25 jobs). The scheduled bench and
  upstream watch had not run on `8e3b271`.
- **Push runs on the release commits.** All six first-attempt push runs on `4c2c3cf` succeeded: API guard [46089070771](https://github.com/wotjr1649/go-treesitter/actions/runs/46089070771), pin-move [46089070781](https://github.com/wotjr1649/go-treesitter/actions/runs/46089070781),
  Windows [46089070794](https://github.com/wotjr1649/go-treesitter/actions/runs/46089070794), Engine [46089070787](https://github.com/wotjr1649/go-treesitter/actions/runs/46089070787), conformance [46089070840](https://github.com/wotjr1649/go-treesitter/actions/runs/46089070840) and Regeneration [46089070780](https://github.com/wotjr1649/go-treesitter/actions/runs/46089070780); all six on `15657ad`: pin-move [46098044524](https://github.com/wotjr1649/go-treesitter/actions/runs/46098044524),
  Windows [46098044010](https://github.com/wotjr1649/go-treesitter/actions/runs/46098044010), API guard [46098043994](https://github.com/wotjr1649/go-treesitter/actions/runs/46098043994), conformance [46098044125](https://github.com/wotjr1649/go-treesitter/actions/runs/46098044125), Engine [46098044182](https://github.com/wotjr1649/go-treesitter/actions/runs/46098044182) and
  Regeneration [46098044059](https://github.com/wotjr1649/go-treesitter/actions/runs/46098044059).
- **Conformance.** Each Linux architecture recorded 8,463 fresh corpus inputs, 24,729 seeded edit/range comparisons,
  115,956 query/input pairs (stride 1), 76,414 fresh-field rows and 179,899 edited-field native result rows, with zero
  differences against the native reference. Incremental trees differ from fresh in 30 cases per architecture, none of them a
  difference from native. Totals are sums of the per-grammar `SUMMARY` lines in the five group logs of each architecture.
  On Linux amd64 groups `g2`, `g3`, `g4` and `g5`, and on Linux arm64 groups `g2` and `g3`, restored their native reference build from
  the cache written by the main push run [45915565449](https://github.com/wotjr1649/go-treesitter/actions/runs/45915565449) (commit `6055706`) after `cachesums.sh` checked it; amd64 `g1` and
  arm64 `g1`, `g4` and `g5` built it.
  [Conformance run](https://github.com/wotjr1649/go-treesitter/actions/runs/45917256637)
- **Nightly inputs.** The 50 job logs record seed `100782277401`, one input-set hash per grammar (the same on both
  architectures) and kit manifest SHA-256 `2e694d893c5cfd74cbb46f2c9b1837bccd75c8da101cac7f2da9491e82afed8c`. They report 670,689 cases on Linux amd64
  and 573,072 on Linux arm64 with zero mismatches. [Nightly run](https://github.com/wotjr1649/go-treesitter/actions/runs/45920184625)
- **Bench exceptions and failures.** None: the hosted bench and the local Windows amd64 bench passed every measured criterion. Each failure is kept as run; an accepted exception is a limitations row with the owner decision date.
- **Source watch.** The watch run reports 1 unaccepted warning: `wasm2go` is pinned at `v0.4.21` and its newest stable release
  is `v0.4.23`, so the `watch` job failed; the `issue` job passed. On 2026-11-27 the owner classified the result as external: it
  concerns a newer release of a pinned tool and says nothing about the candidate, which stays unchanged. The RC and 1.0 keep
  `v0.4.21`; the move to `v0.4.23` is a separate pin move after 1.0. The exception covers this run only ([limitations](limitations.md),
  row 40). The CSS, Go (`golang`), HTML and Python tier-review notices and the Java, JavaScript, TSX and TypeScript
  different-repository notices are covered by existing acceptances (8); no stale acceptance was listed. Watch run
  [45920188239](https://github.com/wotjr1649/go-treesitter/actions/runs/45920188239).
- **Order and approvals.** Per the [publication procedure](../specs/publication.md#multi-module-release), the root tag, the two grammar tags, the draft
  release and its publication each need separate owner approval; the gates, both local file-`GOPROXY` rehearsals and the read-only checks need none.

The [known limitations](limitations.md) describe the scope of this pre-release.

## v0.7.0 release scope

- **Release-Critical scope.** Root v0.7.0 and 25 grammar modules. Five modules get new `grammars/<dir>/v0.7.0` tags:
  `swift` (pin move `a1d4a7b` to `fef1236`, PR [#112](https://github.com/wotjr1649/go-treesitter/pull/112)), `xml`
  (two ADR-0023 patches, [#114](https://github.com/wotjr1649/go-treesitter/pull/114)), `css` (one patch,
  [#118](https://github.com/wotjr1649/go-treesitter/pull/118)), `ruby` (a third patch,
  [#120](https://github.com/wotjr1649/go-treesitter/pull/120)) and `powershell` (one patch,
  [#122](https://github.com/wotjr1649/go-treesitter/pull/122)). The other 20 modules keep their `v0.6.0` tags. Since
  v0.6.0 the root changed only in tests, the engine CI workflow, the license manifest and documentation; it has no API,
  engine or behavior change. The candidate bench has one failing job, accepted as an explicit Preview exception (see the gate notes). The release also documents the consumer-compatibility job
  ([#117](https://github.com/wotjr1649/go-treesitter/pull/117)), the API contract decisions
  ([#119](https://github.com/wotjr1649/go-treesitter/pull/119)) and the per-tag support table
  ([#121](https://github.com/wotjr1649/go-treesitter/pull/121)). The [README](../../README.md#use) lists
  modules and tags and the [migration notes](../../MIGRATING.md#upgrading-from-v060-to-v070) describe consumer-visible
  changes.
- **Release policy (ADR-0022).** The [publication procedure](../specs/publication.md#multi-module-release) governs
  this Preview pre-release. The owner chose on 2026-11-25 to release the merged scope. Tags, tag pushes, the GitHub
  release and publication each require separate owner authority.

## v0.7.0 preparation gates

Candidate: [`7e243318b5b1f8223ac0e1f49e06e10a9b107757`](https://github.com/wotjr1649/go-treesitter/commit/7e243318b5b1f8223ac0e1f49e06e10a9b107757),
main after PRs #117 to #123 merged. The release-preparation commit differs from this candidate only in documentation.
The grammar release-form commit (publication step 4, `11bafe0`) additionally changed only the selected modules' `go.mod` and
`go.sum`. Every hosted run below reports the candidate as its head SHA. The pins SHA-256 is
`538a27f991d48a81d7958b23f8d148ba492e1df75110fcf39586720b6fb406a8`. The candidate uses tree-sitter runtime and CLI
0.27.2, pins schema 3, recipe `v2-O3` and engine ABI 4. Product results use `CGO_ENABLED=0`. All nine hosted runs finished on their
first attempt; none was re-run. Eight passed and the bench failed (see the exception below). The rows after the bench list the publication checks of steps 1 to 10, with their results.

| Gate | v0.7.0 candidate result | Scope |
|---|---|---|
| Windows product lane | PASS, E3 product (push run): 2 native product jobs, 1 licence job and 1 diagnostic CGO race job, 4/4 | Native Windows amd64/arm64 product execution (CGO 0) and licence checks. The race job contributes diagnostic evidence only. [45540776291](https://github.com/wotjr1649/go-treesitter/actions/runs/45540776291) |
| Grammar pin move evidence | PASS, 1/1 push job, diff skipped | The push supplies no explicit comparison refs. Swift `fef1236` has its own old/new pin evidence on PR [#112](https://github.com/wotjr1649/go-treesitter/pull/112) (run [45351697893](https://github.com/wotjr1649/go-treesitter/actions/runs/45351697893)). [45540776201](https://github.com/wotjr1649/go-treesitter/actions/runs/45540776201) |
| Reproducible generation | PASS, E3, attempt 1, 26/26 jobs | All 25 Linux amd64 grammar shards matched the committed bytes, including the five regenerated patched or moved modules (`swift`, `xml`, `css`, `ruby`, `powershell`). The aggregate passed. [45540776220](https://github.com/wotjr1649/go-treesitter/actions/runs/45540776220) |
| Conformance | PASS, E5, 52/52 jobs | 25 grammar shards and one aggregate per Linux architecture (amd64 and arm64). Pinned corpora and bounded kit inputs cover native dumps, seeded edits and ranges, raw query matches, strict fresh/edited fields, symbol lookups and retained known gaps. [45540776333](https://github.com/wotjr1649/go-treesitter/actions/runs/45540776333) |
| Engine CI | PASS, E3, 157/157 jobs | 150 grammar jobs, six engine jobs (native Linux amd64/arm64, macOS arm64 and Windows amd64/arm64 on Go 1.27.x, plus native Linux amd64 on the oldest supported Go 1.26.x) and `engine-consumer-compat`, a required check on main. That job runs published grammar tags against a synthetic candidate root version, so it is not the exact-version ZIP rehearsal. [45540776204](https://github.com/wotjr1649/go-treesitter/actions/runs/45540776204) |
| Speed / memory bench | **FAIL**, E4, 74/75 grammar/platform jobs; one explicit Preview exception (see below) | Paired product/native speed and memory on hashed large inputs and the pinned small corpora, all 25 grammars, Linux amd64/arm64 and macOS arm64. The macOS arm64 `kotlin` job failed the small-file criterion on one of its 1,462 files; every other job passed all criteria. The highest large-input geomean among all 75 jobs was 2.239x native (HTML, Linux amd64); TSX job geomeans were 1.644x / 1.831x / 2.105x on Linux amd64 / Linux arm64 / macOS arm64. Of 8,184 eligible small files per platform, all passed on Linux amd64 and arm64 and 8,183 on macOS arm64. macOS uses the ADR-0022 private-byte adjustment; its memory rows also counted engine regions, and all 86 macOS memory rows returned every region after `Close`. The Windows amd64 local bench below is separate. [45540883659](https://github.com/wotjr1649/go-treesitter/actions/runs/45540883659) |
| Balancing cancellation | PASS, E5 probe builds, 25/25 jobs | Linux amd64. Across the pinned big and follow-up inputs, 6,175 stops landed in balancing and all 8,618 next parses matched the native reference. The JSON no-reset control disagreed in all three comparisons. [45540887195](https://github.com/wotjr1649/go-treesitter/actions/runs/45540887195) |
| Nightly diff | PASS, E5 for sampled cases, 50/50 jobs | All 25 grammars on Linux amd64/arm64. Seed `20261125`, four minutes per grammar and 30 seconds per Go fuzz target. [45540891798](https://github.com/wotjr1649/go-treesitter/actions/runs/45540891798) |
| Upstream watch | PASS, E1, 2/2 jobs | 0 unaccepted warnings. `swift` is at `fef1236`, the same revision as nvim-treesitter, and has no exception. CSS, Go (`golang`), HTML and Python source-age tier-review notices and the Java, JavaScript, TSX and TypeScript different-repository notices are covered by existing acceptances; no stale acceptance was listed. [45540895804](https://github.com/wotjr1649/go-treesitter/actions/runs/45540895804) |
| Windows amd64 local bench of the five new tags | PASS, E4, maintainer-local, 5/5 grammars | Candidate `7e24331`, Windows amd64, Go 1.27.4, `CGO_ENABLED=0`, `swift`, `xml`, `css`, `ruby` and `powershell`, with the hosted bench's workflow steps and its declared repetitions (5 rounds x 5 reps for large inputs, 3 x 7 for small files, 3 fresh processes per memory condition). Every measured criterion passed, with no failure or re-check: large-input geomean 1.388 over the 7 registered large files (geomean of per-file medians 1.376; limit 2.5), per-grammar small-file medians at most 0.018 ms (Swift 313, XML 16, CSS 40, Ruby 291 and PowerShell 165 files, all passing on the first pass), peaks within their limits, private-byte growth at most 5.6 MiB (limit 16) and every engine region returned. The smallest peak margin is Ruby's snapshot: 183.3 MiB against the 193.5 MiB limit. The evidence covers these inputs and this host only and is not E5 or a release gate. The other 20 grammars on Windows and Windows arm64 are NOT_RUN; the hosted bench has no Windows lane. |
| Root ZIP rehearsal (step 1) | PASS, local E3 packaging | Merge commit `7e777f7` (PR [#124](https://github.com/wotjr1649/go-treesitter/pull/124)), Windows amd64, Go 1.27.4, file `GOPROXY`, empty module cache and no `replace`: root v0.7.0 with the 25 carried-forward v0.6.0 grammar tags. All 25 samples parsed cleanly with `CGO_ENABLED=0`, `go mod verify` passed and the consumer linked for `linux/arm64`. The root ZIP (SHA-256 `642c8becf69610e05a9217b988b66ef1e124621c3d954f61e716e2af1d8e7aa1`) was reproducible and its file list equalled the tracked files minus the nested modules. |
| New-grammar ZIP rehearsal (steps 1 and 4) | PASS, local E3 packaging, 73 assertions | Release-form commit `11bafe0` (tree `677a785`, equal to the merge commit `2d11c3f` of PR [#125](https://github.com/wotjr1649/go-treesitter/pull/125)), same host and settings. Each new tag alone at root v0.6.0 (five consumers, Go selected root v0.6.0) and the mixed consumer (root v0.7.0, five new tags, 20 carried-forward tags, Go selected root v0.7.0) built, parsed their samples cleanly, passed `go mod verify` and cross-built for `linux/arm64`. The five grammar ZIPs and the root ZIP were reproducible. |
| Candidate source-row inventory | PASS, local E1 | `gen -mirror-assets` listed 34 rows: 26 `source` and eight `toolchain`. The draft upload was the 26 source archives plus `SHA256SUMS`. The anonymous downloads are in the last row. |
| Tag/proxy resolution (steps 3 and 6) | PASS, read-only publication checks | With `GOPROXY=direct` and `https://proxy.golang.org` (checksum database on, empty module and cache, no `replace`): root v0.7.0 resolved to ZIP `h1:3ACDdctZaRFxr56ZNrmiVfgtPtQzEExl7Oe50GGrOdw=` and `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=` on both routes, equal to the step-1 rehearsal. On each route five consumers (root v0.6.0 and one new grammar tag), one mixed consumer (root v0.7.0, five new tags and 20 carried-forward v0.6.0 tags) and one root-only consumer (root v0.7.0 and all 25 grammars at v0.6.0; `go list -m all` saved) passed `go list -m all`, `CGO_ENABLED=0` build, parse smoke, `go mod verify` and the `linux/arm64` cross-build. Their `go.sum` lines were identical on both routes and equal to the file-`GOPROXY` rehearsal. The selections of the single and mixed consumers were printed and recorded, but their `go list -m all` output was not saved. See [Released](#released). |
| Draft assets, publication and published mirror assets (steps 7 to 10) | PASS, read-only publication checks | All 27 draft asset digests matched the local files. `gh release verify v0.7.0` passed after publication. All 26 anonymous source archive downloads and `SHA256SUMS` matched their pinned SHA-256 hashes. See [Released](#released). |

- **Conformance.** Each Linux platform recorded 8,463 fresh corpus inputs, 24,729 seeded edit/range comparisons,
  115,956 query/input pairs (stride 1), 76,414 fresh-field rows and 179,899 edited-field native result rows, with
  zero differences against the native reference. Incremental trees differ from fresh in 30 cases per platform, none of
  them a difference from native. Totals are sums of the per-grammar `SUMMARY` lines in the 25 shard logs of each architecture.
  [Conformance run](https://github.com/wotjr1649/go-treesitter/actions/runs/45540776333)
- **Nightly inputs.** The 50 job summaries record seed `20261125`, the per-shard input-set hashes and kit manifest SHA-256
  `2e694d893c5cfd74cbb46f2c9b1837bccd75c8da101cac7f2da9491e82afed8c`. They report 683,167 cases on Linux amd64 and
  579,372 on Linux arm64 with zero mismatches. [Nightly run](https://github.com/wotjr1649/go-treesitter/actions/runs/45540891798)
- **Bench: FAIL, recorded as one explicit Preview resource-budget exception.** The failing file is
  `jetbrains_contracts_good_returnsImplies_conditionLogic-001.in` (2,392 bytes) in the macOS arm64 `kotlin` job. The
  criterion for a small file is a product median of at most 1 ms or at most 2.5x native. On the first pass the product
  took 1.547 ms against 0.615 ms native (ratio 2.52). The one paired confirmation pass took 1.631 ms against 0.622 ms
  (ratio 2.62). Both passes failed, so the file fails. The same job's large-input geomean is 1.631x (per-file medians 1.608x;
  limit 2.5x) and its memory rows all passed. Two other `kotlin` files failed their first pass and passed their
  confirmation pass (`jetbrains_annotation_functionalTypes_withParentheses_withParameter-001.in`,
  `jetbrains_typeParams-001.in`). The v0.6.0 candidate run
  [45318803258](https://github.com/wotjr1649/go-treesitter/actions/runs/45318803258) passed the same file with product round
  medians of 0.91 to 1.00 ms. What is known about the difference: the `kotlin` grammar, `internal/engine` and the root's
  non-test code are unchanged since that candidate; the `bench` product binary hash differs (`3efe48a184b4` to
  `56eb6375b53b`) and `tools/bench/go.mod` now requires root v0.6.0 instead of v0.5.0 (whether that alone accounts for the
  hash difference is not established); the native binary
  `b793c26cc847` is identical; and in the same job one native round median for
  `jetbrains_annotation_functionalTypes_withParentheses_withParameter-001.in` was 2.22 ms where the v0.6.0 run measured about
  0.55 ms. These facts do not establish the cause, and this board does not name one. Under
  [validation.md](../specs/validation.md#gates) a benchmark is never repeated until it passes, so the run was not repeated and
  the FAIL stands. On 2026-11-25 the owner decided to publish this FAIL as one explicit Preview resource-budget exception and
  continue. The exception covers only this file in the macOS arm64 `kotlin` job; it does not widen the criterion and is not
  evidence that the bench passed. It is also listed in [limitations](limitations.md), row 34.
- **Changed source archive.** Only the Swift archive differs from the v0.6.0 release inventory:
  `tree-sitter-swift-fef12360.tar.gz` replaces `tree-sitter-swift-a1d4a7b8.tar.gz`. The XML, CSS, Ruby and PowerShell
  patches change generated files, not source archives. The immutable v0.6.0 release cannot receive the new archive.
- **Patch evidence.** Each patched module records its own old/new comparison and native agreement in the
  [schema register](../validation/grammar-schemas.md#v070-xml-name-patches) and in [limitations](limitations.md), rows 30
  to 33. Those results are local Windows amd64 E4/E5 on the recorded inputs; they are not candidate-commit evidence.
- **Source watch.** The watch run reports 0 unaccepted warnings. The `swift` pin moved to `fef1236`, the nvim-treesitter revision named by the v0.6.0 watch. The
  v0.6.0 board keeps its historical note: the owner accepted the Swift `we are behind` warning until 2027-02-24
  ([#109](https://github.com/wotjr1649/go-treesitter/issues/109), now closed). PR #112 removed that acceptance from
  `accepted-warnings.json` when it moved the pin, so the v0.7.0 candidate has no Swift exception. The candidate watch run
  is [45540895804](https://github.com/wotjr1649/go-treesitter/actions/runs/45540895804).

- **Order and approvals.** Per the [publication procedure](../specs/publication.md#multi-module-release), the root tag, the grammar tags,
  the draft release and its publication each had separate owner approval. The gates, both local file-`GOPROXY` rehearsals, the direct and
  public-proxy checks and the mirror download check needed none (the checks are read-only).

The [known limitations](limitations.md) describe the scope of this Preview.

## v0.6.0 release scope

- **Release-Critical scope.** All 25 grammar pins, including the first Swift module and PostgreSQL SQL (`postgres`).
  The [README](../../README.md#use) names the source tiers and the [migration notes](../../MIGRATING.md#upgrading-from-v050-to-v060-engine-abi-4)
  describe consumer-visible changes.
- **Release policy (ADR-0022).** The [publication procedure](../specs/publication.md#multi-module-release) governs
  this Preview pre-release. Tags and publication require separate owner authority.

## v0.6.0 preparation gates

Candidate: [`8c14a15083c38fbc692cd08bb10e4fed90d4c46c`](https://github.com/wotjr1649/go-treesitter/commit/8c14a15083c38fbc692cd08bb10e4fed90d4c46c).
The release-preparation commit differs from this candidate only in documentation. Every hosted run below
reports the candidate as its head SHA. The pins SHA-256 is
`66f7fda502664f8104f42d001b7bb63cf24a8bef51841f3e38ddee3074d8f7e2`. The candidate uses tree-sitter
runtime and CLI 0.27.2, pins schema 3, recipe `v2-O3` and engine ABI 4. Product results use `CGO_ENABLED=0`.

| Gate | v0.6.0 candidate result | Scope |
|---|---|---|
| Windows product lane | PASS, E3 product, 4/4 jobs | Native Windows amd64/arm64 product execution and licence checks. The separate race job contributes diagnostic evidence. [45311382045](https://github.com/wotjr1649/go-treesitter/actions/runs/45311382045) |
| Grammar pin move evidence | PASS, 1/1 push job, diff skipped | The push supplied no explicit comparison refs. C# v0.24.0 has separate old/new pin evidence on PR [#104](https://github.com/wotjr1649/go-treesitter/pull/104). [45311382097](https://github.com/wotjr1649/go-treesitter/actions/runs/45311382097) |
| Reproducible generation | PASS, E3, attempt 2, 26/26 jobs | All 25 Linux amd64 grammar shards matched committed bytes, including regenerated C# v0.24.0. The aggregate passed. The first attempt is recorded below. [45311381991, attempt 2](https://github.com/wotjr1649/go-treesitter/actions/runs/45311381991/attempts/2) |
| Conformance | PASS, E5, 52/52 jobs | 25 grammar shards and one aggregate per Linux architecture (amd64 and arm64). Pinned corpora and bounded kit inputs cover native dumps, seeded edits and ranges, raw query matches, strict fresh/edited fields, symbol lookups and retained known gaps. [45311382111](https://github.com/wotjr1649/go-treesitter/actions/runs/45311382111) |
| Engine CI | PASS, E3, 156/156 jobs | 150 grammar jobs and six engine jobs. Native Linux amd64/arm64, macOS arm64 and Windows amd64/arm64 on Go 1.27.x, plus native Linux amd64 on supported Go 1.26.x. [45311382038](https://github.com/wotjr1649/go-treesitter/actions/runs/45311382038) |
| Speed / memory bench | PASS, E4, 75/75 grammar/platform jobs | Paired product/native speed and memory on hashed large inputs and the pinned small corpora, on Linux amd64/arm64 and macOS arm64. The macOS jobs used the ADR-0022 private-byte adjustment and measured engine-region counts with `vmmap`; all 86 macOS memory rows reported one engine region while the parser was open and zero after `Close`. [45318803258](https://github.com/wotjr1649/go-treesitter/actions/runs/45318803258) |
| Balancing cancellation | PASS, E5 probe builds, 25/25 jobs | Linux amd64. Across the pinned big and follow-up inputs, 6,175 stops landed in balancing and all 8,618 next parses matched the native reference. The JSON no-reset control disagreed in all three comparisons. [45318808525](https://github.com/wotjr1649/go-treesitter/actions/runs/45318808525) |
| Nightly diff | PASS, E5 for sampled cases, 50/50 jobs | All 25 grammars on Linux amd64/arm64. Seed `20261124`, four minutes per grammar, 30 seconds per Go fuzz target and a 30-second watchdog per Go case/native operation. [45318813099](https://github.com/wotjr1649/go-treesitter/actions/runs/45318813099) |
| Upstream watch | PASS, E1, 2/2 jobs | One Swift warning, accepted in this PR until 2027-02-24 ([#109](https://github.com/wotjr1649/go-treesitter/issues/109)), with existing tier-review notices for CSS, Go, HTML and Python. Bash was below the age threshold in this run. [45318817150](https://github.com/wotjr1649/go-treesitter/actions/runs/45318817150) |
| Candidate module ZIP rehearsal | PASS, local E3 packaging | Windows amd64, Go 1.27.4, file `GOPROXY`, empty module cache and no `replace`. The root and all 25 grammar ZIPs resolved at v0.6.0, all 25 samples parsed cleanly with `CGO_ENABLED=0`, and the consumer linked for `linux/arm64`. |
| Candidate source-row inventory | PASS, local E1 | 34 fetch-plan rows: all 26 selected source archives matched their pins after download and eight toolchain rows were excluded. The draft upload included the 26 source archives plus `SHA256SUMS`. |
| Tag/proxy resolution and published mirror assets | PASS, read-only publication checks | Both Go download routes resolved all 26 modules. All 27 draft asset digests matched. `gh release verify v0.6.0` passed, and all 26 anonymous source archive downloads matched their pinned SHA-256 hashes. See [Released](#released). |

- **Regeneration attempt 1.** Twenty-four grammar shards passed. The C shard stopped before comparing generated
  bytes after the official WASI SDK 34 Linux x86-64 URL and the v0.5.0 and v0.4.0 mirror requests each
  returned HTTP 403. The aggregate also failed. A single rerun on the same candidate passed every shard.
  [First C job](https://github.com/wotjr1649/go-treesitter/actions/runs/45311381991/job/138167676328) ·
  [First aggregate job](https://github.com/wotjr1649/go-treesitter/actions/runs/45311381991/job/138173733682)
- **Conformance.** Each Linux platform recorded 8,462 fresh corpus inputs, 24,726 seeded edit/range comparisons,
  115,938 query/input pairs (stride 1), 76,405 fresh-field rows and 179,919 edited-field native result rows, with
  zero differences against the native reference. Native and Go incremental trees differ from fresh in the same
  30 cases per platform. The shard inputs include the [bounded kit register](../validation/workloads.md#bounded-grammar-kit-inputs).
  [Conformance run](https://github.com/wotjr1649/go-treesitter/actions/runs/45311382111)
- **Bench.** The highest all-paired-round large-input geomean was 2.347x native (Python, Linux amd64). TSX
  `App.tsx` geomeans were 1.783x / 1.838x / 1.892x on Linux amd64 / Linux arm64 / macOS arm64. All 8,183
  eligible small files passed on the first pass on each platform (24,549 file/platform decisions). The ratios
  describe the paired measurement windows on these shared runners. [Bench run](https://github.com/wotjr1649/go-treesitter/actions/runs/45318803258)
- **Nightly inputs.** Each shard mutates its pinned `test/corpus` and [bounded kit](../validation/workloads.md#bounded-grammar-kit-inputs)
  seeds, generates edits and compares dumps, incremental dumps and changed ranges with the pinned native
  executable. The 50 job summaries record per-shard input-set hashes and kit manifest SHA-256
  `2e694d893c5cfd74cbb46f2c9b1837bccd75c8da101cac7f2da9491e82afed8c`. Under seed `20261124`, the
  summaries report 670,491 cases on Linux amd64 and 563,508 on Linux arm64 with zero mismatches.
  [Nightly run](https://github.com/wotjr1649/go-treesitter/actions/runs/45318813099)
- **Source watch.** nvim-treesitter is ahead of the Swift pin at `fef1236022cc`, two commits that add
  multi-pattern catch clauses. The owner accepted the warning until 2027-02-24: v0.6.0 ships the gated pin, and the
  pin moves after the release ([#109](https://github.com/wotjr1649/go-treesitter/issues/109)). CSS, Go (`golang`), HTML and Python have source-age tier-review notices
  covered by existing acceptances expiring 2027-05-16 UTC (exclusive). Bash matched the reference pin and had
  no age warning on 2026-11-24. [Watch run](https://github.com/wotjr1649/go-treesitter/actions/runs/45318817150) ·
  [Bash follow-up #107](https://github.com/wotjr1649/go-treesitter/issues/107)

The local rehearsal above packaged the tested candidate tree. The public module checks under [Released](#released)
used the tagged root and grammar modules. The [known limitations](limitations.md) describe the scope of this Preview.

## v0.5.0 release scope

- **v0.5.0 Release-Critical scope:** the 24 release pins, including `postgres` (SQL only, no PL/pgSQL). Swift is excluded from v0.5.0 (its first release is v0.6.0, [limitations](limitations.md#swift-v060)); the T-SQL pin stays unchanged. Sources and tiers are in the [README](../../README.md#use).
- **Release policy (ADR-0022):** Preview (GitHub pre-release), following [publication.md](../specs/publication.md) step by step. Tags and publication require separate owner authority.
- Identity: tree-sitter v0.27.2 and the grammar commits in `tools/gen/pins.json`; Go 1.27.4; `CGO_ENABLED=0`.

## v0.5.0 preparation gates

Preparation base: `a6391abf7746aa216d9f4fdc86151bc6948d1dcf` = main `0372fb53a200272a8ba2eac077f739c41d25e259`
plus one C# known-gap documentation correction. Pins SHA-256:
`5467afce00a76529acf5dd13243a51d8218fa164c595ce171fc7fe6d78ea9913`; ABI 3, recipe `v2-O3`.
C now uses `tree-sitter-grammars/tree-sitter-c@f3202ac`; four new ADR-0023 scanner patches join YAML's retained
`0001`. Snapshot arrays use 25 rather than 41 bytes per node, plus source, sparse exceptions and a lazy line index.
The release commit candidate is `02d10aa18cf70baea757d17e9cac39070c774fd9` (main after PR #50).
All nine hosted runs below completed successfully on 2026-11-16; each run's `headSha` equals this candidate.
The pins hash above is unchanged. Counts and measurements below bind this commit, these pins and the named
inputs/platforms; they do not establish E6 or publication approval. Retain and classify failures rather than retrying until green.

| Gate | v0.5.0 state | Scope / required evidence |
|---|---|---|
| Conformance | PASS, E5; [43835484209](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484209): 48 grammar/platform shards + two aggregate jobs; per Linux platform 4,616 inputs, 13,188 edits/range comparisons, 58,574 query/input pairs (stride 1), 46,401 fresh-field and 103,966 edited-field native result rows, zero differences | All 24 grammars, native dumps, seeded edits/ranges, queries, fresh/edited fields and retained known gaps; include bounded grammar-kit inputs; E5 only on the inputs/platforms run |
| Engine CI | PASS, E3; [43835484351](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484351): 150/150 jobs (144 grammar jobs + six engine jobs) | Hosted Linux/macOS/Windows amd64 and arm64 execution, per-platform identities |
| Reproducible generation | PASS, E3; [43835484231](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484231): 24/24 grammar drift shards + aggregate job; no committed-byte differences | All 24 committed grammar modules; PostgreSQL unpatched CLI regeneration and provenance |
| Windows product lane | PASS, E3 product; [43835484319](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484319): amd64/arm64 product jobs, licenses and diagnostic race job, 4/4 total | Native Windows amd64/arm64 execution, CGO=0 |
| Speed / memory bench | PASS, E4; [43835556351](https://github.com/wotjr1649/go-treesitter/actions/runs/43835556351): 72/72 grammar/platform combinations, highest large-input geomean 2.385x (HTML, Linux amd64); no small-file confirmation needed | All 24 grammars on configured platforms; TSX large workload; preserve first-pass small-file failures and their single paired confirmation results |
| Balancing cancellation | PASS, E5 probe builds; [43835560830](https://github.com/wotjr1649/go-treesitter/actions/runs/43835560830): 24/24 grammars on Linux amd64; 5,929 balancing stops, 8,266 next-parse comparisons with zero differences; JSON no-reset control mismatches 3/3 | All 24 grammar probe builds; input-specific recovery evidence |
| Nightly diff | PASS, E5 only for sampled cases; [43835565191](https://github.com/wotjr1649/go-treesitter/actions/runs/43835565191): 48/48 grammar/platform jobs, Linux amd64/arm64, seed 20261116; no mismatches | One release-commit run over every pinned grammar; retain/classify failures, seeds and reproducers |
| Upstream watch | PASS, E1 source-health observation; [43835569820](https://github.com/wotjr1649/go-treesitter/actions/runs/43835569820): zero unaccepted warnings, nine accepted warnings (expiry 2027-05-16 UTC, exclusive); two jobs passed | Pin reachability/source warnings, accepted warnings with six-month expiry; no automatic pin moves |
| Local module ZIP rehearsal | PASS, local E3 packaging | Windows amd64 empty-cache file GOPROXY, root + 24 grammars at v0.5.0, CGO=0 run and linux/arm64 build; packaging evidence only |
| Source-row inventory | PASS, local static check | 33 rows: 25 pin-matching source rows, eight toolchain rows excluded; publication requires those 25 archives plus SHA256SUMS |
| Tag/proxy resolution and published mirror assets | PASS, read-only verification | Root tag on `a53a506`, grammar tags on `84c20bd`; `GOPROXY=direct` and proxy.golang.org with the checksum database resolve root + 24 grammars; uploaded digests 26/26 matched; `gh release verify` passed; all 25 source archives downloaded from the published release match their pins |

Hosted scope on `02d10aa18cf70baea757d17e9cac39070c774fd9`:

- Conformance [43835484209](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484209): the per-platform totals include the bounded kit subset (279 fresh
  inputs and 177 edit pairs across seven grammars); native and engine incremental trees differ from fresh in
  the same 22 cases per platform, with zero engine/native differences. Strict fresh/edit fields and all seven
  retained known-gap inputs passed on each Linux platform. PostgreSQL contributes 71 inputs, 213 edits/range
  comparisons and 923 query/input pairs per platform; its fresh/edit named-field result counts are zero because
  the grammar has no named fields. Input scope is the pinned upstream corpora plus the
  [bounded kit register](../validation/workloads.md#bounded-grammar-kit-inputs), not arbitrary inputs.
- Engine [43835484351](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484351) executes Linux amd64/arm64, macOS arm64 and Windows amd64/arm64 on Go
  1.27.x; Linux amd64 also executes the oldest supported Go 1.26.x. Product jobs use `CGO_ENABLED=0`.
  Regeneration [43835484231](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484231) includes PostgreSQL's two independent unpatched C regenerations
  using pinned CLI 0.27.2 and compares generated modules/provenance with committed bytes on Linux amd64.
  Pin-move [43835484205](https://github.com/wotjr1649/go-treesitter/actions/runs/43835484205) also passed on this candidate; pins were not changed by these runs.
- Bench [43835556351](https://github.com/wotjr1649/go-treesitter/actions/runs/43835556351) covers all 24 grammars on Linux amd64/arm64 and macOS arm64. TSX
  `App.tsx` large-input geomeans are 1.579x / 1.882x / 1.790x on those platforms respectively.
  All 4,337 eligible small files per platform passed their first pass (13,011 file/platform decisions total);
  no file entered the single paired confirmation pass, so there are no second-pass measurements.
  Parameters were five large rounds x five repetitions, three corpus rounds x seven repetitions, and three
  fresh memory processes per input/operation. Ruby `gb18030-tbl.rb` snapshot maxima from raw `mem.csv`
  are 175.602 / 175.480 / 180.375 MiB against the calculated 193.456 MiB limit (rounded), leaving
  17.855 / 17.976 / 13.081 MiB on Linux amd64 / Linux arm64 / macOS arm64. Thus Ruby headroom ranges
  from 13.081 to 17.976 MiB. Memory rows passed peak, private-byte and region-return checks on these runs;
  macOS private bytes use the ADR-0022 adjustment (raw deltas remain reported). Ratios describe shared
  runners in the paired measurement windows, not absolute performance on other hardware.
- Nightly [43835565191](https://github.com/wotjr1649/go-treesitter/actions/runs/43835565191) used default four-minute differential budgets per grammar, 30-second
  Go fuzz-target budgets and a 30-second per-operation watchdog, with seed 20261116 on Linux amd64/arm64.
  The 48 differential summaries record 1,202,392 cases and no mismatches; this is sampled E5 evidence,
  not universal parity. Earlier failed nightly runs remain in the historical sections below.
- Upstream watch [43835569820](https://github.com/wotjr1649/go-treesitter/actions/runs/43835569820) accepted CSS, Go, HTML, Java, JavaScript, Python, TSX and
  TypeScript source-age warnings plus the newer T-SQL stable release warning under the recorded 2026-11-16
  decisions; each expires 2027-05-16 UTC (exclusive). Zero unaccepted warnings does not mean zero warnings.

Publication (2026-11-16): the publication-step-1 rehearsal was rerun on the release commit `a53a506`
(file GOPROXY, empty caches, root + 24 grammar ZIPs, 24/24 clean parses with `CGO_ENABLED=0`, linux/arm64 build);
the rehearsal below on the preparation base is kept as history. Tags, proxy resolution and mirror assets are in
the gate table above and under Released.

Local rehearsal on the preparation base above (Windows amd64, Go 1.27.4, CGO=0) used
`golang.org/x/mod/zip` to create/check 25 v0.5.0 module ZIPs from a tracked snapshot with documentation edits.
Only the separate packaging copy receives release-form grammar module files; committed generated engine bytes
are unchanged. Initially empty module/build caches resolve root + 24 grammars from a file GOPROXY without
replacements; all 24 embedded samples parse cleanly, and linux/arm64 builds. This is packaging/link evidence,
not native C agreement, hosted platform execution or completion of the release-commit gates. The final release
commit still needs step 1 repeated under the publication procedure. Source inventory was compared with pin
filenames and hashes; it does not establish uploaded/downloaded asset digests or a new license audit.

## Wave 1 gates (session 15, Windows amd64, working-tree grammar modules generated by `tools/gen`)

| Gate | State | Evidence level |
|---|---|---|
| Fresh corpus vs native C (1,586 inputs) | PASS, 0 differences | E5 (that corpus only) |
| Edit cases vs native C (5,919) incremental and fresh | PASS, 0 differences; 5 `incremental != fresh` T-SQL cases also differ in native C (ratcheted) | E5 |
| `ChangedRanges` vs native `ts_tree_get_changed_ranges` (5,919) | PASS | E5 |
| Invalid UTF-8 inputs (189) | PASS | E5 |
| Cancel then reparse a different source (7 grammars x large inputs) | PASS | E3 |
| Cancel during balancing, then reparse (deterministic k-th callback stop; json 5 MB, typescript.js; test-only probe build with the product shim) | PASS: 494 of 682 stops landed in balancing; 682/682 next parses equal native; without the reset 6/6 fail | E5 (probe build, those inputs) |
| C agreement in CI from the grammars' own `test/corpus` (943 inputs, 2,829 seeded edits) | PASS on Linux x64 and arm64 and Windows x64, 0 differences | E5 (those inputs) |
| Fuzz (7 grammars, ~2.6M execs) | 0 crashers | E3 |
| Large-input speed (12 inputs) | PASS, geomean 1.356x native on the committed bytes `3bb05a4` (limit 2.5x; host load 71-78 %) | bench lane |
| Small-file speed (1,586) | PASS, 1,586/1,586 on `3bb05a4` | bench lane |
| Memory peak / release (ADR-0022 criterion) | PASS 72/72: worst peak 0.53 of limit; engine regions returned 72/72; worst private delta 6.0 MB of 16 MB | bench lane |
| Reproducible generation | PASS for the modules checked (byte-identical regeneration) | E3 |
| `-race` (diagnostic) | all 7 grammars: no race (sampled edits, quick cancel) | diagnostic |
| Linux amd64/arm64, macOS arm64, Windows amd64/arm64 execution | PASS: engine CI run 43499796838 on `1c9a204`, 10/10 packages per platform (engine, root, generator, 7 grammar modules with embedded samples). C-reference conformance ran on Windows amd64 only | E3 per platform |

## Released

- **v1.0.0** (2026-12-01 23:18:46 UTC, immutable GitHub release, marked Latest). Root tag `v1.0.0` (annotated, tag object `888dbd93`) points to `9aab5ab` (merge of PR [#185](https://github.com/wotjr1649/go-treesitter/pull/185)).
  No grammar tag is new: `css` `v0.8.0` and `python` `v0.7.0` (`15657ad`), `swift`, `xml`, `ruby` and `powershell` at `v0.7.0` (`2d11c3f`) and 19 at `v0.6.0` (`a8af436`).
  `GOPROXY=direct` and `https://proxy.golang.org` returned the same root ZIP `h1:sw4blNTwqkbXtn77j9BcRBn1x1r1CLna06J1Dr64pDc=` and `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=`, equal to the step-1
  rehearsal; `@latest` is v1.0.0. The hosted published-consumers run [46724931647](https://github.com/wotjr1649/go-treesitter/actions/runs/46724931647) passed on five platforms. The release
  includes 26 pinned source archives and `SHA256SUMS`. The configured mirror order is v1.0.0, then v1.0.0-rc.1.
  [GitHub release](https://github.com/wotjr1649/go-treesitter/releases/tag/v1.0.0)
- **v1.0.0-rc.1 pre-release** (2026-11-28 05:11:38 UTC, immutable GitHub pre-release, not marked latest). Root tag `v1.0.0-rc.1`
  (annotated, tag object `c6bf942e`) points to `4c2c3cf` (merge of PR [#182](https://github.com/wotjr1649/go-treesitter/pull/182)). The grammar tags `grammars/css/v0.8.0` and
  `grammars/python/v0.7.0` point to `15657ad` (merge of PR [#183](https://github.com/wotjr1649/go-treesitter/pull/183), grammar trees equal to the step-4 release-form commit `5ba8627`).
  The other 23 grammars keep their tags: `swift`, `xml`, `ruby` and `powershell` at `v0.7.0` (`2d11c3f`) and 19 at `v0.6.0` (`a8af436`).
  `GOPROXY=direct` and `https://proxy.golang.org` returned the same root ZIP `h1:3KU+HZhkBJkijAQ9RqugW7W4nxEoiQb17JfuZqO9CgU=` and `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=`, equal to the step-1
  rehearsal; `@latest` stays v0.7.0. The hosted published-consumers run [46100762910](https://github.com/wotjr1649/go-treesitter/actions/runs/46100762910) passed on five platforms. The release
  includes 26 pinned source archives and `SHA256SUMS`. The configured mirror order is v1.0.0-rc.1, then v0.7.0.
  [GitHub release](https://github.com/wotjr1649/go-treesitter/releases/tag/v1.0.0-rc.1)
- **v0.7.0 Preview** (2026-11-25 07:52:05 UTC, immutable GitHub pre-release). Root tag `v0.7.0` points to `7e777f7` (merge of
  PR [#124](https://github.com/wotjr1649/go-treesitter/pull/124)). The five grammar tags `grammars/{swift,xml,css,ruby,powershell}/v0.7.0` point to
  `2d11c3f` (merge of PR [#125](https://github.com/wotjr1649/go-treesitter/pull/125), tree equal to the step-4 release-form commit `11bafe0`). The other
  20 grammars keep their `grammars/<lang>/v0.6.0` tags (`a8af436`). `GOPROXY=direct` and `https://proxy.golang.org` returned the same root ZIP
  `h1:3ACDdctZaRFxr56ZNrmiVfgtPtQzEExl7Oe50GGrOdw=` and `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=`. On each route empty-cache consumers
  on Windows amd64 (Go 1.27.4) without `replace` installed each new grammar tag with root v0.6.0 (five consumers), the mixed set of root v0.7.0, the
  five new tags and the 20 carried-forward tags, and root v0.7.0 with all 25 grammars at v0.6.0, built with `CGO_ENABLED=0`, parsed the samples cleanly and cross-built for `linux/arm64`. The release
  includes 26 pinned source archives and `SHA256SUMS`. The configured mirror order is v0.7.0, then v0.6.0.
  [GitHub release](https://github.com/wotjr1649/go-treesitter/releases/tag/v0.7.0)
- **v0.6.0 Preview** (2026-11-24 06:44:40 UTC, immutable GitHub pre-release). Root tag
  `v0.6.0` points to `f723d8e`. All 25 grammar tags `grammars/<lang>/v0.6.0`, including Swift's first module release,
  point to `a8af436`. `GOPROXY=direct` and `GOPROXY=https://proxy.golang.org` returned the same root ZIP
  `h1:bNNFnhjblXsISqfDNS9yjqvuV+edaepfVl8mlDglAFg=` and `go.mod` `h1:KJIvMYLvodmn4BQJCoD6xv78V+az/OFejtkmaybKoGk=`.
  On each route an empty-cache consumer on Windows amd64 (Go 1.27.4) installed the root and all 25 grammar modules
  without `replace`, built with `CGO_ENABLED=0`, parsed all 25 samples cleanly and cross-built for `linux/arm64`.
  The release includes 26 pinned source archives and `SHA256SUMS`. The configured mirror order is v0.6.0, then v0.5.0.
  [GitHub release](https://github.com/wotjr1649/go-treesitter/releases/tag/v0.6.0)
- **v0.5.0 preview** (2026-11-16, immutable GitHub pre-release, attestation verified): twenty-four grammars, engine
  ABI 3. Root tag `v0.5.0` on `a53a506` (root ZIP `h1:JYGKNCLcI4vGNR9UBjjPfd7J/86hKcnWGy91hcv2348=`, equal to the
  step-1 rehearsal ZIP), grammar tags `grammars/<lang>/v0.5.0` on `84c20bd`. Verified after tagging: `GOPROXY=direct`
  and proxy.golang.org, with the checksum database, resolve all twenty-five modules; an empty-cache external module
  installs root + all twenty-four grammars without `replace`, parses each grammar's sample cleanly with
  `CGO_ENABLED=0` and cross-builds linux/arm64 (Windows amd64 host, Go 1.27.4). The release carries its twenty-five
  pinned source archives with `SHA256SUMS`; uploaded digests matched before publication and all twenty-five
  downloaded from the published release match their pins. The post-v0.5.0 mirror bases were `v0.5.0`, `v0.4.0`.
- **v0.4.0 preview** (2026-11-15, immutable GitHub pre-release, attestation verified): twenty-three grammars, engine
  ABI 3. Root tag `v0.4.0` on `09f4c2f` (root ZIP `h1:swsqEf42qDrpBltRaE1rQ7cTxuQqrWDJcpLJAAZABs0=`, precomputed),
  grammar tags `grammars/<lang>/v0.4.0` on `eb1fbd5`. Verified after tagging: `GOPROXY=direct` and proxy.golang.org,
  with the checksum database, resolve all twenty-four modules with the precomputed root checksum; an empty-cache
  external module installs root + all twenty-three grammars, parses with each, runs six queries and cross-builds
  linux/arm64 without `replace`. The release carries its twenty-four pinned source archives (grammars, runtime,
  wasi-libc) with `SHA256SUMS`; uploaded digests matched before publication and all twenty-four downloaded from the
  published release match their pins. Toolchain archives are not mirrored (ADR-0026 amendment). The post-v0.4.0
  mirror bases were `v0.4.0`, `v0.3.0`.

- **v0.3.0 preview** (2026-11-15, immutable GitHub pre-release, attestation verified): fifteen grammars. Root tag
  `v0.3.0` on `60f1d33`, grammar tags `grammars/<lang>/v0.3.0` on `ee25291`. Verified after tagging: `GOPROXY=direct`
  and proxy.golang.org resolve all sixteen modules with the precomputed root checksum; an empty-cache external module
  installs root + all fifteen grammars, parses with each, runs a query and cross-builds linux/arm64 without `replace`.
  The release carries its sixteen pinned source archives (grammars, runtime, wasi-libc) with `SHA256SUMS`.
- **v0.2.0 preview** (2026-11-14, immutable GitHub pre-release, attestation verified): queries. Root tag `v0.2.0` on
  `bd4d01e`, grammar tags `grammars/<lang>/v0.2.0` on `b4af8ce`. Verified after tagging: `GOPROXY=direct` and
  proxy.golang.org resolve all eight modules with the rehearsal checksums; an empty-cache external module installs
  root + all seven grammars, builds, runs (parse and query) and cross-builds linux/arm64 without `replace`. The
  release carries the pinned T-SQL grammar source archive (its commit is not on the upstream default branch).
- **v0.1.0 preview** (2026-11-14, GitHub pre-release): root tag `v0.1.0` on `98165ce`, grammar tags
  `grammars/<lang>/v0.1.0` on `2b0c9ec`. Verified after tagging: `GOPROXY=direct` and proxy.golang.org resolve all
  eight modules; an empty-cache external module with default Go settings installs root + csharp + tsql, builds, runs
  and cross-builds linux/arm64 without `replace`.

## v0.2.0 gates (queries; CI on `acbb8da` unless stated)

| Gate | State | Evidence level |
|---|---|---|
| Raw query matches vs native C (grammars' own `queries/*.scm` + probe queries over the corpora) | PASS, 0 differences: 22,047 query/input pairs on Windows amd64 (local); 12,584 per platform in CI on Linux x64 and arm64 | E5 (those queries and inputs) |
| Query predicates vs tree-sitter CLI 0.27.2 | Historical v0.2.0 behavior: agree except the RE2/Rust regex difference (Unicode `\w`); 20/20 acceptance probes agree. This predates the [v0.6.0 regex change](../design/query-abi.md#regex-predicate-subset-v060). | E3 (retained CLI probes; not native C evidence) |
| Cancel during balancing, then reparse (all 7 grammars, test-only probe builds) | PASS: 1,729 stops in balancing, 2,411/2,411 next parses equal native, no-reset control 3/3 mismatches (Windows); Linux x64 run 43583147260 PASS with identical callback counts | E5 (probe builds, those inputs) |
| Large-input speed (bench run 43584133627) | PASS: geomean 1.705x (Linux x64), 1.959x (Linux arm64), 1.818x (macOS arm64); limit 2.5x | bench lane |
| Memory peak / release (same run) | PASS on all three; macOS private bytes under the ADR-0022 §3 macOS amendment | bench lane |
| Engine, conformance, regeneration, licenses, race (required checks) | PASS on `acbb8da` | E3-E5 per lane |
| Release rehearsal (module ZIPs from a file proxy, empty-cache consumer, Go 1.26 and 1.27, linux/arm64 build, v0.1.0 grammar on root v0.2.0 returns `ErrQueryUnsupported`) | PASS | local |

## v0.3.0 gates (wave-2 batch 1; CI on `2f9e000`/`3212a5a`)

| Gate | State | Evidence level |
|---|---|---|
| Corpus + seeded edits + changed ranges vs native C (15 grammars, 1,761 inputs, 5,283 edits) | PASS, 0 differences on Linux x64/arm64 (CI) and Windows (local); 13 native-identical incremental != fresh cases recorded | E5 (those inputs) |
| Raw query matches vs native C (each grammar's `queries/*.scm` + probes) | PASS, 0 differences (CI, stride 1) | E5 |
| Native reference character semantics | scanners built with the pinned wasi-libc `isw*`/`tow*` on every platform (PR #25; glibc's C locale differed on U+00E9 in html) | definition |
| Cancel during balancing, then reparse (15 grammars) | PASS, nightly run 43603462204 | E5 (probe builds) |
| Nightly differential fuzzing (15 grammars, Linux x64/arm64) | PASS, run 43603459593 | E5 (those cases) |
| Large-input speed (bench run 43606388464, per grammar) | PASS: 1.46x-2.38x native; highest HTML 2.375x (Linux x64), Python 2.23x (macOS); TSX has no large input | bench lane |
| Memory peak / release (same run) | PASS on Linux x64/arm64 and macOS arm64 | bench lane |

## Historical batch-2 measurements

The following wave-2 batch 2 and fwcd Kotlin observations (2026-11-14/15) predate this ABI 3 integration. They retain their original identities and do not
pass any ABI 3 integration gate or extend the fifteen-grammar ABI 3 field-lookup evidence.

## Wave-2 batch 2 candidates (archive `2026-11-15-q9-batch2`)

YAML, PHP (the `php` parser only), PowerShell, R, Dart, XML (the `xml` parser only), and Ruby passed the local
Windows amd64 gates on the batch 2 detached working tree based on `2f9e0005f11c8520a37cf2878cc30219aac1950f`.
Grammar identities are those recorded in the batch 2 artifacts and preserved by the fwcd Kotlin patch
`da79b3cc909c93f8d05ebc545bc0966f750d4b8590400ba8b8e771c2f11325fa`, not the current ABI 3 module identities.
The native reference used the same pinned sources and wasi-libc character functions. These results do not claim hosted platforms or release approval.

| Grammar | Corpus / edits (E5) | Raw query pairs (E5, stride 1) | Balancing stops / trials (E5 probe) | Large speed geomean / median (E4) |
|---|---:|---:|---:|---:|
| yaml | 131 / 393 | 1441 | 253 / 343 | 1.159x / 1.218x |
| php | 143 / 429 | 2002 | 258 / 350 | 1.283x / 1.239x |
| powershell | 147 / 441 | 1764 | 266 / 355 | 0.301x / 0.312x |
| r | 89 / 267 | 1157 | 241 / 340 | 1.266x / 1.270x |
| dart | 187 / 561 | 2431 | 250 / 351 | 1.377x / 1.353x |
| xml | 16 / 48 | 176 | 236 / 340 | 1.268x / 1.293x |
| ruby | 291 / 873 | 3783 | 255 / 349 | 1.046x / 1.065x |

Corpus (1,004 inputs), seeded edits (3,012, including changed ranges), raw query pairs (12,754) and every next
parse after a sampled balancing cancellation agree with native C, with zero mismatches. All 22 module test suites
passed. Memory passed all 42 fresh-process cases under ADR-0022: peak at most 100 x input + 64 MB, private delta
within 16 MB, and all engine regions returned. The seven large inputs and their licenses are SHA-256-pinned in
[`tools/bench/ci/large.json`](../../tools/bench/ci/large.json). No benchmark was repeated after observing a gate result.
YAML and R each matched two independent regenerations; the existing 15 modules regenerated byte-identically.

At that measurement YAML carried the owner-approved temporary [ADR-0023](../design/decisions/ADR-0023-temporary-upstream-grammar-patches.md)
patch `0001-no-early-eof` (Bash, Ruby and Python patches and YAML `0002` came later; see
[limitations](limitations.md)). Native unpatched/patched comparison (E4) covered 159 inputs: 18 existing error trees changed, ten first-NUL
truncations became full-length error trees, and every other error-free tree stayed identical. Patched root-end faults: zero.
PHP four, Dart one and Ruby one seeded edits differ between incremental and fresh in native and engine alike;
these are [native characterizations](../validation/known-regressions.md#wave-2-batch-2-seed-1-native-incremental-vs-fresh-characterization),
not engine/native mismatches. See [limitations](limitations.md). Kotlin was evaluated separately on fwcd in the next section.

## Kotlin from fwcd (2026-11-15)

Kotlin uses the unmodified tier-3 `fwcd/tree-sitter-kotlin` default-branch commit
`d6af96d2e23ef0a8ff5ab512864378cf08fba311` (2026-10-31; selected 2026-11-15), per ADR-0024.
Its module uses the development go.mod form. The old kit grammar and its scanner patch are absent.
These are local Windows amd64 results on the detached fwcd Kotlin tree based on `2f9e000`, not hosted or release approval.

| Gate | Kotlin result | Level |
|---|---|---|
| Module + root/generator/native-ref/conformance/bench tests | PASS, all 23 grammar modules (CGO disabled) | E3 |
| Corpus / edits / ChangedRanges vs native | 1,462 / 4,386 / 4,386; zero differences | E5, those inputs |
| Raw query comparisons (upstream highlights.scm and tags.scm + ten probes, stride 1) | 17,544, zero differences | E5 |
| Balancing stop / trials | 258 / 350, every next parse matches native | E5, test-only probe |
| Kotlin hang/minimized/variant inputs (2026-11-14 scanner-guard verification) with an outer 60s watchdog on each side | 55 / 55 finish and match | E5, those inputs |
| Eleven JetBrains inputs, large speed geomean / per-file median geomean | 1.023x / 1.041x native (limit 2.5x) | E4 |
| Small corpus speed | 1462 / 1462 pass (<=1ms or <=2.5x native) | E4 |
| Memory (11 inputs x parse/snapshot x 3 fresh processes) | 66 / 66 pass, regions returned, private delta <=16 MiB, peak <=100 x input +64 MiB | E4 |
| Regeneration | 17 / 17 files byte-identical in one independent regeneration | E3 |

Three seeded incremental trees differ from fresh exactly as native C does; their complete signatures are
in the [native characterization register](../validation/known-regressions.md#fwcd-kotlin-seed-1-native-incremental-vs-fresh-characterization).
No new grammar patch, weakened criterion or benchmark retry was used. The original batch-2 seven grammar
engine bytes and the 256 wave-1/batch-1 files are unchanged. The nightly differential lane now isolates its Go
case and native commands with the [30s wall-clock watchdog](../specs/validation.md); timeout inputs are retained
and fail that grammar while the supervisor continues. Hosted Linux/arm64 nightly execution has not run.

## Wave-2 batch 2 ABI 3 integration (2026-11-15)

Candidates: YAML (patched), PHP, PowerShell, R, Dart, XML, Ruby and unpatched fwcd Kotlin. The baseline is
`35233d365418147ee8cac8bd7c54f5f617bfe753` plus the ABI 3 field-lookup patch (2026-11-15 field-lookup ABI and field-export-cost runs). Existing fifteen-module
results above remain bound to their recorded identities; they do not transfer to the eight new modules.

| Gate | ABI 3 integration state | Measured scope |
|---|---|---|
| Module tests | PASS 23/23, E3 | Fifteen ABI-v3 modules plus eight new modules, CGO disabled; unchanged root/engine code |
| Root / generator / native-ref / full conformance | PASS, E3 | Root and fifteen tests in ABI-v3 phase; final generator/native-ref and integrated full conformance pass |
| Corpus / edits / raw native queries (stride 1) | PASS, E5 | All 23: 4,227 inputs, 12,681 edits, 53,371 query pairs, zero differences from fresh native builds |
| Strict field lookup | PASS, E5 | 4,227 fresh corpus inputs, 36,117 native/Go result rows, zero differences; `TSG_REQUIRE_FIELD_LOOKUP=1` |
| YAML root ends and unpatched comparison | PASS, E5 | 159 inputs; 28 allowed changes, including 10 NUL fixes; product dump/field/root-end differences zero |
| Balancing cancellation | PASS 8/8, E5 | Test-only builds; nonzero balancing stops and zero subsequent-parse differences for each grammar |
| Large speed / ADR-0022 memory | PASS, E4 | Eight geomeans <=2.5x native, small corpus passes, 108/108 memory runs pass; Ruby minimum peak margin 1.40 MiB |
| Regeneration | PASS, E4 bytes | YAML and R twice each, 17/17 files identical every run; original fifteen 256 files byte-identical to T13b |
| Patch / mirror inventory and actionlint | PASS, E3/static | YAML one patch, others zero; 30 archive candidate rows (historical inventory; v0.4.0 publishes 24 source rows only); workflow lint passed |

T13b is `60ccaf3ab36aff760e6633aa99bd0d1f6d1469f9`: base plus the ABI 3 field-lookup patch and the F1–F4 fixes from the 2026-11-15 independent review of the field-export cost filter. Its shim SHA-256 is
`b8ee914f19412a811ee7f83cca555d6e95e2e84310bf02c3afb267d1fbe1ca05`; the 23-grammar pins SHA-256 is
`8ce3944348352142818521d96d99785f3dc720cc9a1b5f732c4cebaf5560a6e9`. The maintainer-local evidence archive (`2026-11-15-q14-batch2` handoff)
binds the Windows/Go/tool identities, input hashes, original failures and interrupted attempts, raw results and patches.
The nine recorded native incremental/fresh differences for PHP/Dart/Ruby/Kotlin exactly match their old input,
edit-coordinate, dump and range signatures. Existing fifteen-grammar differences remain unchanged. No criterion was relaxed.

| Grammar | Corpus | Edits | Query pairs | Native field results | Large speed ratio | Memory runs |
|---|---:|---:|---:|---:|---:|---:|
| yaml | 131 | 393 | 1441 | 367 | 1.124x | 6/6 |
| php | 143 | 429 | 2002 | 2093 | 1.250x | 6/6 |
| powershell | 147 | 441 | 1764 | 230 | 0.263x | 6/6 |
| r | 89 | 267 | 1157 | 2299 | 1.166x | 6/6 |
| dart | 187 | 561 | 2431 | 759 | 1.355x | 6/6 |
| xml | 16 | 48 | 176 | 16 | 1.282x | 6/6 |
| ruby | 291 | 873 | 3783 | 2054 | 0.997x | 6/6 |
| kotlin | 1462 | 4386 | 17544 | 533 | 1.015x | 66/66 |

Hosted checks subsequently ran on the earlier pin set: conformance run
[43707969139](https://github.com/wotjr1649/go-treesitter/actions/runs/43707969139) on `dc3b23d` passed 48/48 jobs;
engine run [43707969156](https://github.com/wotjr1649/go-treesitter/actions/runs/43707969156) on `dc3b23d` passed
144 jobs; bench run [43705487569](https://github.com/wotjr1649/go-treesitter/actions/runs/43705487569) on `d44273c`
passed 69/69 grammar/platform combinations (23 grammars, Linux x64/arm64 and macOS arm64). These are historical
results, not gates for the later PHP/PowerShell/Dart pin moves or for the release commit.

## v0.4.0 preparation after the pin refresh and schema-tool fixes

Baseline for this preparation is `506e4f7`: the 2026-11-15 nvim-treesitter pin refresh moved PHP to `58d5643086ae`, PowerShell to `65ea6919e816` and
Dart to `0038280b774b`; the 2026-11-15 schema-tool fixes added offline schema commands and ADR-0025. The v0.4.0 preparation pins SHA-256 was
`18a8497b6e0fa028b4d7d1607ff2505a51fc3a182a4989f61dd55b114255c3a1`. The wave-2 batch 2 ABI 3 integration's aggregate counts above keep their
old pins identity. The pin refresh's maintainer-local evidence archive (`2026-11-15-q17-pins-nvim`) records Windows amd64 / Go 1.27.4 measurements on the
new three pins (base `dc3b23d`, candidate tree `a0f905db15810e380dac3256317931eaa6c70b80`):

| Grammar | Corpus / seeded edits | Raw query pairs | Fresh-field result rows | Scope |
|---|---:|---:|---:|---|
| PHP | 146 / 438 | 2,044 | 2,122 | E5; zero product/native differences |
| PowerShell | 165 / 495 | 1,980 | 271 | E5; zero product/native differences |
| Dart | 205 / 615 | 2,665 | 864 | E5; zero product/native differences |

The 2026-11-15 edited-tree `ChildByFieldName` E5 evidence covers the original fifteen grammars (5,283 seeded edits and five
retained T-SQL cases, Windows amd64, base `2a1d01d`); it does not cover the eight additions. CI now has the strict
edited-field shard for every grammar; release-commit conformance run [43718543939](https://github.com/wotjr1649/go-treesitter/actions/runs/43718543939) (`f8a9f29`) passed it for all 23 grammars on Linux x64 and arm64 (per platform: 12,798 edits, 97,858 edited-field native result rows, zero differences).

Release commit `f8a9f29`: engine [43718543915](https://github.com/wotjr1649/go-treesitter/actions/runs/43718543915) 144/144 jobs, regeneration [43718543860](https://github.com/wotjr1649/go-treesitter/actions/runs/43718543860) 24/24, Windows
[43718543945](https://github.com/wotjr1649/go-treesitter/actions/runs/43718543945) 4/4, bench [43718548275](https://github.com/wotjr1649/go-treesitter/actions/runs/43718548275) 69/69 (highest large-input ratio 2.334x, YAML Linux x64),
balancing-cancel [43718551120](https://github.com/wotjr1649/go-treesitter/actions/runs/43718551120) 23/23, upstream watch [43718596677](https://github.com/wotjr1649/go-treesitter/actions/runs/43718596677) pass (T-SQL pin reachable).
Packaging and compatibility (v0.4.0 local release rehearsal on `f8a9f29`, Windows amd64): release-form regeneration leaves all 23
`engine_gen.*` byte-identical; empty-cache consumers on Go 1.26.0 and 1.27.4 parse every grammar and run six
queries; linux/arm64 builds; `grammars/json` v0.1.0 (ABI 1) and v0.3.0 (ABI 2) work with root v0.4.0.
Ruby headroom: 2.0 MiB (macOS arm64) to 8.3 MiB (Linux x64).

The prior fifteen-grammar nightly run
[43699872727](https://github.com/wotjr1649/go-treesitter/actions/runs/43699872727) (`a9c0077`, seed 20261115)
failed on Bash linux/arm64 at iteration 43175. The maintainer-local evidence archive of the failure classification classifies it as native C
`char` signedness: signed/unsigned probes on Windows reproduce the runner's Go/native dumps respectively (E2 probe,
that input); Ruby also shows a native signedness difference. Baseline `506e4f7` does not yet force signed `char` in
the native reference. The reference now builds with `-fsigned-char` (PR #36, `3213f3c`); conformance run
[43718543939](https://github.com/wotjr1649/go-treesitter/actions/runs/43718543939) passed, and the required 23-grammar nightly-diff run [43718545692](https://github.com/wotjr1649/go-treesitter/actions/runs/43718545692) (`f8a9f29`) passed
46/46 jobs. Owner disposition (2026-11-15): native-reference platform difference, not an engine defect. Do not erase the failed run.

Mirror coverage follows the configured bases and their immutable contents. After publication and first-base
asset checks, one PR sets `mirrors` to the v0.4.0 base followed by v0.3.0 and restores the development module form,
as specified in [publication.md](../specs/publication.md). Those v0.4.0 publication steps were subsequently completed (see Released above).
The owner's 2026-11-15 ADR-0026 amendment limits v0.4.0 assets to 24 source archives plus `SHA256SUMS`.
The six wasi-sdk/binaryen/tree-sitter CLI host archives are fetched from official releases with pinned SHA-256
checks; this release supplies no toolchain fallback assets until complete bundled notices are established.
The source-only release scope removes the SDK redistribution-notice blocker; collected texts stay in the
maintainer-local evidence archive for later SBOM work.


## PostgreSQL adoption evidence (Windows amd64, local, before the rebase)

This historical adoption run added a 24th grammar candidate, outside the immutable v0.4.0 release. Base `45f9071328d66cd665fd20fb89991b589cf0fa23`,
Go 1.27.4, `CGO_ENABLED=0`, ABI 3 / recipe v2-O3; pins SHA-256
`ec6fac800e2821eb50d22f84ee7828fc230906c653232b4ab4973c9c6c73f773`.
Module `postgres` uses owner-designated `gmr/tree-sitter-postgres@59d0d8cd7506d68de1229fb4bbce838c83b60c8a`,
BSD-3-Clause, SQL only (PL/pgSQL excluded). Unmodified grammar inputs regenerate with CLI 0.27.2 / native JS;
the engine and a fresh native build have identical generated-source provenance. No patches are applied.

Local E5: 71 corpus inputs, 213 edits (fresh, incremental and changed ranges), 923 raw-query comparisons
(stride 1, three upstream files plus ten structural probes), zero differences. Strict field tests cover the
71 fresh and 213 incremental trees; this grammar has no named fields, so both sides emit zero field-result rows.
The retained module tests, PostgreSQL fuzz seeds and the hashed realistic small SQL workload pass (E3).

On the [registered Pagila input](../validation/workloads.md#postgresql-candidate), E4 three paired windows
(warmup 1, timed 3 each) give Go/native 1.127257x (range 1.102759–1.160900); the 351-byte SQL report gives
1.702076x and 0.052673 ms Go median geomean. The shared Windows host does not establish absolute performance.
ADR-0022 memory: parse peak WS 905,232,384 bytes, snapshot 1,276,252,160 (limit 2,019,769,864); Close+GC private
deltas 2,367,488 / 3,993,600 bytes; engine regions and committed bytes after Close are zero in both fresh processes.
These are local input-specific results, not E6 or hosted platform evidence.

Two independent full PostgreSQL module generations matched all 17 files; regeneration of the other 23 modules
matched their complete committed file sets and hashes. Archive strict schemas (24), generated PostgreSQL schema,
patch-status, mirror inventory and actionlint passed.

The first generation attempt stopped at the unchanged 2.5 GiB free-physical-memory guard; its failure and partial
outputs are retained. One declared recovery after a sustained headroom check completed. The Korean PostgreSQL adoption report,
patch digest, logs and identity-bound receipts are in the maintainer-local PostgreSQL adoption handoff archive. Hosted drift,
platform, nightly, balancing, bench and release/packaging gates remain pending; no release approval is inferred.
