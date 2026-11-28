# ADR-0028 — Root 1.x stability and independent grammar versioning

**Status:** Accepted · 2026-11-24

## Context

The v0.6.0 Preview ships the root and 25 grammar modules. They have separate tags but share a version
number and root requirement. A grammar pin move can change trees and captures with the same root and
query text. Independent versions let consumers upgrade the root while keeping the grammars their
queries depend on. [ADR-0022 decision 2](ADR-0022-wave1-preview-versioning-and-release-memory-criterion.md#decision)

## Decision

1. **Release path (D).** Ship `v0.7.0` Preview with the proposed stable contract, version policy and
   support tables, then root `v1.0.0-rc.N` for migration against named grammar tags, then root
   `v1.0.0`. Plan about six weeks. The applicable release gates and owner approval determine when
   each release ships. Changes to the root candidate contract, code or inputs require a new RC and
   evidence for the affected claims. Grammar modules stay on `v0.x` throughout this transition.

2. **Root 1.x contract.** Preserve source compatibility of the stable public Go API and its
   documented behavior with a fixed released grammar. This covers parsing, errors, edits and changed
   ranges, ownership, lifetimes and concurrency, encodings and coordinates, and query validation,
   iteration, predicates and results. Before RC, classify the public exports, align the API
   documentation with implementation, mark experimental packages, and document `NewLanguage` as
   the generated-code entry point. [Public API design](../api-v2.md)

   Keep released engine ABI 1–4 modules buildable and loadable. ABI 1 parses and returns
   `ErrQueryUnsupported` for queries. ABI 2 adds queries, ABI 3 adds single-child field-lookup
   exceptions, and ABI 4 adds public symbol IDs. Preserve legacy field lookup in ABI 1/2, raw symbol
   IDs in ABI 1–3, and the documented rejection of unsupported formats and ABIs.
   [Engine ABI](../engine-abi.md) · [Parser result contract](../../specs/parser-result.md)

   A root patch preserves or restores the documented contract. A root minor adds compatible API or
   behavior, including new ABI support. Breaking a stable signature or documented behavior, or
   dropping a supported ABI, requires a root major. Document fixes that change results with a
   fixed grammar.

3. **Root release gates and grammar limits.** Gate the root RC and 1.0 solely on the root's Go API
   and documented behavior, engine ABI 1–4, packaging, and the Release-Critical and Release gates
   for that root scope. Exercise actual released modules for each ABI and mixed-version, CGO-free
   consumers. Grammar known gaps do not block either root release. Publish each gap as a documented
   limit in a per-grammar support table with the affected tags, input and impact. Keep existing
   grammar release and pin-move gates for grammar releases. Ship known-gap fixes in the affected
   grammar's independent minor releases. For Korean-input gaps, carry temporary patches in
   separate PRs under ADR-0023, with its approval, evidence and retirement requirements.
   [Validation gates](../../specs/validation.md#gates) · [ADR-0023](ADR-0023-temporary-upstream-grammar-patches.md)

4. **Independent grammar releases.** Keep each import path and `Language() *treesitter.Language`.
   Tag each module independently as `grammars/<dir>/v0.x.y`. A grammar source pin move takes a minor
   for each affected module, including both TypeScript and TSX when their shared pin moves.
   Report old and new pins, changes to CSTs, node types, fields, query compilation, matches and
   captures, and examples for consumers who need to migrate. Other same-pin fixes that preserve
   the declared contract may take a patch. Carry forward unaffected tags across root releases.
   For owner-maintained sources, cite the owner release and owner CHANGELOG.
   [ADR-0024 rule 7](ADR-0024-grammar-source-tiers.md#amendment-2026-11-18-rule-7-owner-maintained-repositories)

   Each new grammar tag requires the oldest published root that supplies its API, ABI and generated
   host imports. Its release module files record that minimum and its checksums without `replace`.
   A root release alone does not raise grammar requirements or trigger grammar tags. Test the
   minimum and recommended roots. Go selects the highest requirement for a given module path, so
   upgrading one grammar can raise the root selected for the whole application.
   [Go minimal version selection](https://go.dev/ref/mod#minimal-version-selection)

   Publish a root/grammar combination table with each root or grammar release. Record tested root
   versions, new and carried-forward grammar tags, source revisions, generator identities, ABI,
   minimum roots and evidence scope. Bind the results to the matching release commits.

5. **Go minimum.** Follow the oldest Go major release that the Go team supports. The current floor
   is Go 1.26 (`go 1.26.0` in `go.mod`, exercised by `engine-go126`). When a new Go major release
   changes that support window, raise the `go.mod` floor and update the CI job for the minimum
   Go version together in the next root minor release. Treat this floor increase as a minor change.
   [Go release policy](https://go.dev/doc/devel/release#policy) · [Engine CI](../../../.github/workflows/engine.yml)

6. **Tree-sitter toolchain.** Root 1.0 uses the pinned CLI and runtime 0.27.2. Handle the 0.28 move in
   a separate PR under #67. For that move, only grammars whose trees change get a grammar
   minor release. A compatible change that affects the root contract takes a root minor.
   [ADR-0027](ADR-0027-one-pinned-generator-cli.md) · [Issue #67](https://github.com/wotjr1649/go-treesitter/issues/67)

## Consequences

- Update [publication](../../specs/publication.md#multi-module-release) for independent tags, root-only
  and selected-grammar releases, combination and support tables, and per-module retraction. Publish
  a required root before tagging dependents. Preserve separate owner approvals and immutable tags.
  Exercise independent module ZIPs with empty-cache consumers and the public proxy.
- Update [`regen.sh`](../../../tools/gen/regen.sh), generator and packaging tools, and drift CI to handle
  development and release module files and minimum roots per grammar. A metadata-only conversion
  must leave generated engine files byte-identical.
- On acceptance, append a dated amendment to [ADR-0022](ADR-0022-wave1-preview-versioning-and-release-memory-criterion.md)
  replacing the lockstep tags and shared root requirement in decision 2. Decisions 1, 3 and 4
  continue to apply, including the resource criteria in decision 3. Update the index at that time.

## Amendment (2026-11-25): decisions 1 and 3, root scope, RC bench, RC exit and Windows resources

This defines "that root scope" in decision 3 and the RC to 1.0 conditions in decision 1. It replaces no other
text, except as item 5 states. [Validation contract](../../specs/validation.md#root-rc-and-10-scope) holds the gate rules.

1. **Root scope.** The Release-Critical and Release gates for the root RC and 1.0 cover all 25 grammar
   modules. Hosted engine and bench CI cover Linux amd64/arm64, macOS arm64 and Windows amd64/arm64.
   Hosted conformance covers Linux amd64/arm64. A grammar's resource-budget failure (bench) fails the root gate.
   A smaller scope exists only as a per-case exception that the owner records.
2. **RC bench.** Run the hosted bench exactly once on the RC candidate commit, and declare the run before it
   starts. If it fails, fix the cause and cut a new RC, or the owner decides a new per-case exception. The
   criteria do not change. The v0.7.0 Preview macOS kotlin exception does not carry into an RC or 1.0.
3. **RC exit.** Any change to root code, contract or inputs during an RC cuts a new RC. Without such a
   change, 14 days without root defect reports lead to 1.0.
4. **Windows resources.** The hosted Windows bench required before 1.0 is in place for amd64 and arm64.
   For the RC, also run the Windows amd64 local bench for all 25 grammars on the candidate commit.
5. **RC change classification (owner decision, 2026-11-26).** In decision 1 and in item 3, "root code, contract
   or inputs" reads "root code, the public API or contracts". Changes to grammar modules, `pins.json` and CI
   workflows are classified separately and recorded with the candidate-to-release diff.

## Amendment 2026-11-28: rc.1 exit

This is an owner decision of 2026-11-28 on the release schedule of `v1.0.0-rc.1` only. It replaces no other text.

1. **Shortened soak.** For `v1.0.0-rc.1` the 14 days of the 2026-11-25 amendment, item 3, are 3 days, counted from the publication of its GitHub release
   (2026-11-28T05:11:38Z). The soak ends 2026-12-01T05:11:38Z.
2. **Conditions for 1.0.** (a) No root defect report in the window: an issue that the owner judges to be a defect in the root package, `internal/engine`, the engine ABI,
   the packaging or the documented root contract, or a private report of such a defect. (b) The scheduled runs on `main` in the window pass: the nightly diff, the balancing
   cancellation run and the weekly bench of 2026-11-29. (c) A final published-consumers check of `v1.0.0-rc.1` passes on its five platforms. A defect report under (a) cuts a new RC.
   A failed run under (b) or (c) is kept and classified by the owner: a cause in the root package, `internal/engine`, the engine ABI, the packaging or the documented
   root contract cuts a new RC; an external cause (for example a proxy or runner outage) is recorded, and the owner may approve one new run of the same check, which must pass.
   The weekly upstream watch keeps its known external `wasm2go` failure ([limitations](../../reports/limitations.md), row 40); the owner's per-case exception for that row covers
   the watch runs up to and including 1.0.
3. **Scope.** The decision changes no root code, public API or behavior contract, and therefore does not cut a new RC under item 3 of the 2026-11-25 amendment. The gate
   rules, the root scope and the RC-exit conditions other than the duration stay as written.
4. **Later RCs.** Any later RC keeps the 14 days unless the owner decides otherwise in a new amendment.
5. **1.0 candidate.** The 1.0 candidate is the gated rc.1 candidate `8e3b271` (owner decision, 2026-11-28). The step-1 release gates
   of 1.0, including the scoped nightly diff, are its declared runs; the release commit adds its push runs, the root ZIP rehearsal, the
   tag and proxy checks and the published-consumers run, and its differences from `8e3b271` are classified on the status board.

## Amendment 2026-12-02: RC exit definitions

This amendment makes the RC-exit rules of the 2026-11-25 amendment (items 3 and 5) precise. It changes no gate criterion and no gate scope.

1. **Planning figure.** "Plan about six weeks" in decision 1 was a planning estimate for the whole path from `v0.7.0`. It binds nothing. The RC exit is the
   14-day rule of item 3 of the 2026-11-25 amendment.
2. **Root change.** A *root change* is a change, after an RC's release commit, to (a) root code: the root package's Go files, `internal/`, `experimental/`,
   `testdata/`, `go.mod` and `go.sum`; (b) the public API; or (c) a rule stated in `docs/specs/` or `docs/design/`. "Root code, the public API or contracts" in
   item 5, in `validation.md` and in `publication.md` means a root change. A root change cuts a new RC and repeats the affected gates. Changes to grammar
   modules, `pins.json` (including `mirrors`), CI workflows, `tools/` and documentation, and edits in `docs/specs/` or `docs/design/` that only record what a
   release did or fix wording without changing a rule, are classified separately and recorded with the candidate-to-release diff.
3. **Soak clock.** The 14 days run from the publication time of the RC's GitHub release (`published_at`) to the same time 14 days later. A new RC restarts the
   count. The owner's 2026-11-28 decision shortened the soak of `v1.0.0-rc.1` only; later RCs keep 14 days.
4. **1.0 and the gates.** When the candidate-to-release diff of the last RC contains no root change, the 1.0 release commit has that RC's gated candidate as its
   candidate and carries its Release-Critical and Release gate results, including the step 1 gates of the publication procedure. The release commit still needs
   the six push runs (first attempts; a job that no runner started may be re-run once and the re-run is recorded), the step 1 rehearsal and steps 3 and 6 of the publication procedure. A root change makes the release commit a new RC instead.
5. **Owner approval.** "14 days without root defect reports lead to 1.0" does not tag or publish. The owner's approval of the tag, the draft release and its
   publication (publication steps 2, 7 and 9) is still required.
