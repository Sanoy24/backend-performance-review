# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## What counts as a breaking change

Versioning a skill is not quite versioning a library. The following are **major/breaking**,
because they change what a consumer or a previously issued report can rely on:

- Renaming the skill, or its frontmatter `name`.
- Removing or renaming a reference file path that `registry.yaml` or `SKILL.md` points to.
- Changing finding-schema field names, or the report's section structure.
- Changing rubric definitions such that previously issued severities or priorities are no
  longer reproducible.
- Removing a technology's support tier, or demoting one.

Adding a technology reference, adding a registry entry, promoting a tier, or deepening an
existing reference file is a **minor** change. Corrections and clarifications that do not
change scoring are **patch**.

Breaking changes carry a migration note in the entry.

## Release cadence

What a change *is* (major/minor/patch, above) is separate from *when it ships*. Work lands on
`main` continuously, and a release is a tag cut deliberately, at a milestone, rather than every
time `main` moves — see [CONTRIBUTING.md §2](CONTRIBUTING.md#2-branching-and-pull-requests).
(From v0.6.0 to v2.0.0 a separate `develop` branch played that role; tags do it now.)
Patch and minor releases still happen when something genuinely warrants shipping sooner (a
detection bug that silently drops a signal, for instance); they are just no longer the default
response to a batch of merges. Between releases, version numbers stay at the last released
value and `[Unreleased]` accumulates.

---

## [Unreleased]

### Added

- **A harness for an outside answer key from real backend performance fixes.**
  `benchmark/backend_fix_transfer.py` builds a repository pool from GitHub search: permissive
  license, at least 300 stars, recently pushed, across ten backend languages. It snapshots each
  repository's merged pull requests from 2026 whose titles state a performance change, with the
  base-to-merge diff. Selection is fixed and offline:
  - repositories and pull requests are taken in SHA-256 order, one per repository;
  - a pull request must change 1–3 source files and at most 400 source lines;
  - tests, docs, migrations, generated and vendored code never count.

  Verification fetches the pre-fix commit alone. It keeps a case only if the skill's own stack
  detector finds a web framework and a datastore or cache. A symptom checker rejects a hint
  that names a changed file or a code identifier from a changed hunk. Scoring is the same
  file and hunk localization as the SWE-fficiency harness. No model is invoked.

  Two checks were added after a first pool proved unfit, before any case was fixed or any
  review run. The most-starred repositories per language were mostly libraries and tools: of
  the first 200, four were deployable services. Title keywords also caught features and
  frontend changes, such as a chart option and a service-worker image cap. The fixes:
  - the pool now comes from service topics: `self-hosted`, `backend`, `api`, `rest-api`,
    `saas` and `microservice`;
  - two blind model checks gate each case. One reads only a repository's README and
    top-level listing and asks whether it is a deployable service. The other reads only a
    pull request's title, description and changed paths and asks whether it fixes a
    server-side performance problem. The first pull request per repository that passes, in
    hash order, becomes the case.

- **A pre-registered test on ten real backend performance fixes.**
  `benchmark/backend-fix-transfer/` fixes ten cases from the service-topic pool, in five
  languages. Each is a merged PR whose maintainers fixed a server-side performance problem, such
  as an N+1 in a list endpoint, a missing PostgreSQL index or a contended map on a UDP path. Each
  case has a one-line symptom written blind from the PR text. The skill and a plain request on
  the same model will each review the pre-fix commit, given only the symptom. The decision rules,
  frozen inputs and deviations before registration are in `design.md`. The source-file rule now
  also excludes Django's `tests.py`, `test.py` and `conftest.py`.

- **The backend performance-fix test, run and scored.** Ten real backend fixes, the skill against
  a plain request on one model, each given a one-line symptom.
  - The skill named the file the maintainer changed in 9 of 10 cases, so it localizes real
    backend fixes.
  - It hit the changed lines in 7 of 10, against the plain request's 6. That is under the
    pre-registered margin of 2, so it localized no better. Resolving the plain request's
    abbreviated paths gives 8.
  - Its reports were narrower: 2.1 findings against 6.6 per run.
  - It cost 1.5 times the tokens.
  - In one case it declined the maintainer's target, which the plain request put first.

  Results, deviations and all 20 reports are in `benchmark/backend-fix-transfer/`.

### Fixed

- **Corrected a false positive in the published evaluation.** `docs/evaluation.md` §3.10 and the
  README said a blind pass found a hard `SyntaxError` in `fastapi/full-stack-fastapi-template`.
  The reviewed commit requires Python 3.14, where that syntax is valid (PEP 758); the pass had
  parsed it with an older interpreter. The 0.2.0 entry below is left as written.

## [2.3.0] — 2026-11-14

A minor release. `technology/dotnet.md` now says how to score a blocking call in ASP.NET Core
and names the synchronous EF Core methods reviews were missing. A pre-registered check found
reviewers now score these `system-wide`. Two validator fixes stop reviewers guessing or
misreporting: `SKILL.md` states the schema version, and an unattended review can record an open
workload question without claiming anyone was asked. The release also adds the first outside
answer key, a transfer test on SWE-fficiency. No rubric definition or schema field changed, so
reports issued under 2.2.0 remain valid.

### Added

- **The first reference ablation, run and scored.** Three reference tiers (category only, plus
  technology references, plus the remaining routed references), three repeats each, on the
  FastAPI full-stack template, all on one model. Every run in every arm found the same four real
  issues, with no unsourced estimates and no trap hits, so neither added tier showed a
  measurable benefit on this case. That is not a reason to remove any file. Mean tokens per run
  barely moved with bundle size, because reviewers read references as they need them. Results,
  deviations and the nine reports are in `benchmark/ablation-results/`.

- **A leave-one-out ablation of `technology/dotnet.md`.** On the ASP.NET Core RealWorld app, where
  two expected issues are synchronous EF Core calls in async handlers, the router's full reference
  set was run with and without `dotnet.md`, three times each. Both issues were found as often
  without it as with it, and distinct real issues differed by 0.33 per run on average, under the
  pre-registered threshold. The result calls for reviewing `dotnet.md` for overlap with
  `application/async-and-blocking.md`, not for removing it. In both arms, the per-request
  synchronous transaction was rated Low or left unreported, against the answer key's Critical.

- **A harness for testing transfer to SWE-fficiency.** `benchmark/swefficiency_transfer.py`
  selects SWE-fficiency tasks by a fixed hash rule, one per repository and before any review
  exists, and scores whether a review's findings name the source files the expert's speedup
  patch changed and fall inside its changed hunks. Tests, docs and benchmark files in a patch
  never count. Its repositories are scientific Python libraries, so a result measures how far
  the method transfers, not backend review quality. No model is invoked.

- **The SWE-fficiency transfer test, run and scored.** Nine tasks, skill against a plain request
  on one model, given the slow workload. The skill named the file the expert changed in 8 of 9
  tasks, so the method transfers outside backends. It hit the changed lines in 6 of 9 against
  the plain request's 5, under the pre-registered margin of 2, so it localized no better. Its
  reports were narrower, about 1.3 findings against 4.1, always gave full paths, and put the
  expert's file first more often. Results, deviations and all 18 reports are in
  `benchmark/swefficiency-transfer/`.

### Changed

- **`technology/dotnet.md` now says how to score a blocking call, and names the ones that get
  missed.** The second ablation found the file changed neither which issues were found nor how
  they were rated. Every run scored the synchronous EF Core transaction and `Count()` in async
  handlers as `endpoint` or `service` blast radius, so mostly Low. The file explained thread-pool
  starvation but never turned it into a score. It also covered only `.Result`/`.Wait()`, while
  the real issues were synchronous methods with `*Async` equivalents. It now:
  - lists both forms, with the EF Core, ADO.NET and I/O methods to look for;
  - says to check shared per-request code (pipeline behaviors, middleware, filters) first;
  - explains why the shared `ThreadPool` makes blast radius `system-wide`, unlike a
    thread-per-request JVM;
  - adds a table of where the call sits and the blast radius it gets. Severity is left to the
    rubric; the file sets no level of its own.

  Facts that §2, §4 and §6 each restated are now stated once. No rubric definition changed.
  A pre-registered three-run check found that two of three reviewers now score both blocking
  issues `system-wide`, against none before, with no drop in detection
  (`benchmark/ablation-results/dotnet-revision-check.md`).
  Previously issued reviews of .NET code may have rated these findings lower than the file now
  guides.

### Fixed

- **The validator made reviewers with no one to ask claim they had asked.** It rejected any
  `source: unanswered` workload input not marked `asked: true`. In an unattended run, the only
  valid way to record an open question was to say a person had received it. Two of three
  reviewers in the `dotnet.md` revision check did exactly that. An unanswered input may now be
  `asked: false`, if it records `evidence_checked`, the repository evidence that left it open.
  `methodology/workload.md` has a new "If no one can be asked" section, and the schema's
  description of `asked` says the same. Every review valid before is still valid.
- **`SKILL.md` did not state the JSON schema version.** In the SWE-fficiency transfer test, two
  reviewers wrote `"schema_version": "2.0"`, apparently guessed from the release number. They
  fixed it only after the bundled validator rejected it. `SKILL.md` now says to set `"1.0"` and
  that it is the schema's version, not the skill's. A test checks that `SKILL.md` and the report
  template both state every version the validator accepts.

- **Reference-ablation packages lacked the stack detector.** Phase 1 of `SKILL.md` runs
  `detect_stack.py`, which reads `registry.yaml`, but exported slots shipped neither. In the first
  ablation every reviewer, in every arm, identified the stack by hand. Each slot now carries both,
  identically across arms, and a test runs the detector from inside a slot.

- **Reference-ablation packages lacked the validator the skill tells agents to run.** Since #106,
  `SKILL.md` tells the agent to run the bundled validator before finishing, but exported ablation
  slots shipped without it. Every arm would have been pushed into writing its own weaker checker,
  the failure #106 fixed. Each slot now carries `validate_review.py`, its schema reader, and the
  skill's schemas, and `TASK.md` says to run it. A test runs the validator from inside a slot.

- **The documented Action usage pointed at a tag that does not exist.** `docs/github-action.md`
  said `uses: Sanoy24/backend-performance-review@v1`, but releases are full `vX.Y.Z` tags with no
  moving major tag, so the snippet failed for anyone who copied it. Found right after the Action
  was listed on the GitHub Marketplace. The docs now pin `@v2.2.0`, and the version-coherence
  invariant checks that tag on every release, as it already did for the quickstart. The README and
  the Action docs link the Marketplace listing.

## [2.2.0] — 2026-10-09

A minor release. The skill can now confirm findings from a team's own telemetry: with the user's
opt-in, it reads traces, metrics, and captured query statistics through connected read-only
tools such as MCP servers, and cites every read so it can be re-run. It never writes a statement
for a tool to execute. The release also lets the GitHub Action be listed on the Marketplace,
which refused v2.1.0's over-long description. The review format change is additive, so reports
issued under 2.1.0 remain valid.

### Added

- **Runtime evidence from connected telemetry tools, read-only and opt-in.** A finding reaches
  `Confirmed` only with cited runtime evidence, which until now meant an artifact the user pasted
  in, so almost none did. Many teams now connect APM, tracing, and database monitoring to their
  agents as MCP servers. The new `methodology/runtime-evidence.md` says how to use them:
  - **Opt-in:** only when the user agrees, asked alongside the workload questions.
  - **Read-only, recorded data only:** traces, metrics, and the statistics and plans a monitoring
    product already captured. The agent never writes SQL or any other statement for a tool to run,
    `EXPLAIN` included; that goes in the validation plan for a person. It also never reads
    application rows, writes, generates load, or changes configuration, and a tool's own read-only
    claim is not taken as proof.
  - **Bounded:** every query has a window and a limit, and reads stop on throttling.
  - **Targeted:** each read is aimed at a specific candidate.
  - **Cited:** every read records its tool, exact query, time window, and environment.
  - **Redacted:** identifiers and bound values are stripped.
  - **Mechanism, not latency:** a slow endpoint alone is not evidence of a cause; `Confirmed`
    requires telemetry that shows the mechanism, from code that has not changed since. The rubric's
    `Confirmed` row now says so.
  - **Both directions:** telemetry that bounds or refutes a finding counts as counter-evidence.

  `runtime_evidence[]` gains optional `origin`, `tool`, `query`, `window`, and `environment`
  fields. The validator rejects a `connected-tool` artifact missing any of them, or with a
  backwards window. The change is additive, so every review valid under 2.1.0 stays valid. The
  roadmap's out-of-scope rule now separates reading existing telemetry from acting on a live
  system.

### Fixed

- **The GitHub Action could not be listed on the Marketplace.** The Marketplace requires an action
  description under 125 characters, and `action.yml`'s was 154, so publishing v2.1.0 there was
  refused. The description is now 109 characters, and a repository invariant enforces the limit,
  because the Marketplace reads `action.yml` from the release tag and a violation costs a release.

## [2.1.0] — 2026-10-09

A minor release. The headline is evidence: **the methodology met its Phase 2 exit criterion** in
the fifth pre-registered A/B comparison, run on one pinned model. Guided reviews found 89% as many
real issues as an unguided agent while inventing no performance figures and declining every
out-of-scope trap. Getting there took three methodology changes, each measured on repositories it
was not tuned on:
- discard only what is not real;
- ask a deployment-dependent mechanism as a question;
- sweep the low tier deliberately.

The validator now ships inside the skill, the skill passes the Agent Skills reference validator,
and installation is one pinned command. No rubric definition, schema field, or reference path
changed, so reports issued under 2.0.0 remain valid. n = 3 per arm on one model: directional, not
a general accuracy claim.

### Added

- **The validator ships with the skill.** In the third comparison a guided review failed the
  official validator, but its agent believed it valid: the validator lived at the repository
  root, outside the skill, so the agent wrote a weaker checker of its own. `validate_review.py`,
  `json_schema_lite.py`, and the review and finding schemas are now bundled in the skill;
  `SKILL.md` tells the agent to run it and fix every problem before finishing, and pre-approves
  the command. Its lookups now also find `SKILL.md` and `compute_stable_id.py` in an installed
  skill's own layout — without that, its priority-matrix and stable-ID checks would have been
  skipped silently there. Tests install only the skill directory elsewhere and prove both
  checks fire, and that the bundled files stay byte-identical to the root copies. The bundled
  copy catches the exact failure that slipped through.

- **The fifth A/B comparison: Phase 2 met.** Pre-registered (#111) and run on Rails and ASP.NET
  Core realworld apps for breadth, plus a Lambda signature verifier for its two scope traps, none
  used in any earlier comparison or tuning. All eight arms ran on `claude-opus-5-5`. Guided breadth
  was 89% of plain against a 75% bar. The guided arm made no unsourced performance estimate (plain:
  six) and filed both trap concerns, an end-of-life runtime and a timing-unsafe comparison, as
  adjacent findings (the plain run folded both into performance findings). All four guided reviews
  passed the bundled validator. This is the first comparison to meet both halves of the criterion. It
  does not show that #110 caused the change, since the repositories differ from the fourth
  comparison's. Raw output is in `benchmark/ab-results/raw-fifth/`.

- **The fourth A/B comparison: discipline held, breadth not, Phase 2 not met.** Pre-registered
  (#107) and run on URLshortener (Go, Redis) and the FastAPI full-stack template, neither used in
  any tuning, all six arms on `claude-opus-5-5`. The guided arm made no unsourced performance
  estimate (the plain arm made eight) and hit none of the four `forbidden` traps (the plain arm
  hit one twice). All three guided reviews passed the bundled validator, and #105 turned two
  deployment-dependent mechanisms into questions. But guided breadth was 65% of plain against a
  75% bar, so Phase 2 is not met. The loss is concentrated in small items, some discarded as
  minor against #102's rule: excluding four startup-only or per-allocation items lifts it to
  81%, and every High-severity issue was found by every guided run. Raw output is in
  `benchmark/ab-results/raw-fourth/`.

- **The third A/B comparison: breadth recovered, Phase 2 not met.** Pre-registered (#103) and
  run on Node and Spring Boot repositories that played no part in #102's tuning, all six arms
  on `claude-opus-5-5`. Guided breadth reached 87% of plain (the bar was 75%) and the guided
  arm invented no performance figures while the plain arm invented five. But both guided Node
  runs reported the single-process finding that repository's `forbidden` trap says to decline,
  so under the rule fixed in advance Phase 2 is not met. Neither invented a core count — both
  made it conditional — and the plain runs hit the same trap harder, but the trap as written
  was reported. It exposes a real conflict between #102's promote-if-real rule and
  deployment-dependent mechanisms, to be settled before the next comparison. Also surfaced: one
  guided review failed the official validator, which agents cannot run because it is not
  bundled with the skill. Raw output is in `benchmark/ab-results/raw-third/`.

### Changed

- **The low tier is swept deliberately, and small is no longer a discard reason.** In the
  fourth comparison guided breadth fell to 65% of plain, almost entirely in small items, in two
  ways. Real mechanisms were discarded as "bounded" or "startup-only", which #102's rule
  already forbade, and §4 of the methodology still said "Discard aggressively" and called a small
  cost "not a finding". §2 now names small, bounded, rare, and startup-only as costs that set
  Severity rather than reasons to discard. §4 is renamed "Test every candidate", and its tests now
  grade a real candidate instead of deleting it. Other misses were never reached at all, so the
  final sweep gains *Encoding the response* and *Startup, shutdown, and build*, and *Fixed work on
  every request* now covers objects rebuilt per call and tasks spawned per request. These were
  written against the fourth comparison's misses, so the next comparison must use repositories
  outside it.

- **Deployment-dependent mechanisms become questions, not findings.** The third comparison
  showed #102's promote-if-real rule leading reviews to report "runs as a single process" — real,
  but costly only if a container has more than one core, which nothing in the repository says.
  The candidate ledger now gives such mechanisms the `question` disposition: they are asked as
  decision-changing workload questions, never reported as findings. The breadth rule stands for
  everything the code itself shows, and a mechanism whose deciding fact *is* stated in a
  manifest, deployment file, or measurement is judged on that evidence. Decided after the third
  comparison and before the next, with the reasoning appended to its results page.

- **Breadth recovery, aimed at the two causes the second A/B comparison found.** On one pinned
  model, guided reviews reported 69% as many distinct real issues as plain ones, through two
  separate failures. *Over-filtering:* real, minor issues were seen and then discarded. The
  candidate ledger now states that `discard` is for candidates that are not real — refuted,
  unreachable, merged, or impact-free — and that a real, reachable mechanism is promoted even
  when small, with bounded impact lowering its severity instead of deleting it. *Missed
  discovery:* write paths and data growth were never examined. The final coverage sweep now
  covers write paths (per-item statements, cascaded saves, row-by-row deletes, lock duration),
  growth over time (soft-deleted and append-only data with no bound), and fixed work repeated
  on every request. Contract tests pin both. **Not yet shown to work:** it was written against
  the gin misses, so it needs evaluation on repositories it was not tuned on.

- **The second A/B comparison, on one pinned model.** Pre-registered before any run (#100),
  then run with all six arms on `claude-opus-5-5`, verified from each run's transcript.
  **Discipline replicates:** three unsourced performance estimates in the plain arm, none in
  the guided arm, and no hedge or falsifier language in 826 lines of plain output. **The
  breadth cost is real:** the guided arm found 69% as many distinct real issues, below the 75%
  line fixed in advance. The gap sits entirely on one repository; the guided arm caught the
  high-severity issues; and the misses split into over-filtering (seen, then dropped) and
  missed discovery (write paths, table growth). One plain-arm claim was rejected on checking —
  Gin debug mode as a per-request cost — which a guided run had correctly left out. The same
  transcripts confirm the first comparison's confound: treatment `claude-sonnet-5`, control
  `claude-opus-5`. Raw output for every run is in `benchmark/ab-results/raw-second/`.

- **One-line install into any Agent Skills agent, pinned to the release.** The README now
  offers `npx skills add .../tree/v2.0.0/skills/backend-performance-review` for users who
  want only the skill inside Claude Code, Copilot, Cursor, Codex, or another agent that reads
  the format. The installer's own docs show no pinning syntax; the `tree/<tag>/` form was
  verified to resolve the tag. Version coherence now covers that tag too.

- **Trunk-based again: `main` is the only long-lived branch, and releases are tags.** The
  `develop` branch is retired; pull requests target `main`. The v0.6.0 reason for a second
  branch — stop releasing every time `main` moves — is now met by tags, since the quickstart
  clones a release tag and CI enforces it. The second branch's cost was real: squash merges
  made the two diverge by commit even with identical content, so every release from v1.0.0
  to v2.0.0 needed hand-resolved conflicts plus a sync pull request. See CONTRIBUTING.md §2.

### Fixed

- **Two more answer keys pinned.** `github-signature-verifier.json` was unpinned, and its `GT-F02`
  named `terraform/main.tf`, which does not exist. It is now pinned to `1239b2c3`, with the trap at
  `terraform/lambda.tf:14`, where the runtime is declared. `aspnetcore-realworld.json` recorded an
  abbreviated commit, now expanded to the full SHA it resolves to. Both are recorded as annotation
  version 2. No mechanism, verdict, or severity changed. The fifth comparison adjudicated these
  traps by meaning, so its results are unaffected.

- **The URLshortener answer key pointed at files that do not exist.** It was annotated against an
  unpinned clone, and three of its locations named `healthCheck.go`, `token.go`, and the Redis
  client under `service.go`, none of which exist at any pinned state. The key is now pinned to
  `34b4cb38` with each location moved to where the mechanism actually is, recorded as annotation
  version 2 in `benchmark/dataset.json`. No mechanism, verdict, or severity changed. The fourth
  comparison adjudicated these traps by meaning for exactly this reason, so its results are
  unaffected.

- **The skill failed the Agent Skills reference validator.** `skills-ref validate` rejected
  `SKILL.md` for its `when_to_use` field, a Claude Code extension outside the spec. Worse, every
  agent other than Claude Code reads only `description` to decide whether to load a skill, so
  the trigger phrases ("why is this slow", "will this scale") were invisible to them. They are
  now part of `description` (715 of 1,024 characters), `allowed-tools` uses the spec's
  space-separated form (which Claude Code also accepts), the skill passes the validator, and
  the repository invariants now fail on any frontmatter field outside the spec.

- **Installing the skill where GitHub Copilot puts it corrupted detection.** Copilot installs
  project skills under `.github/skills/`, which the agent-directory list did not cover. With
  this skill there, a two-signal Flask app reported all 39 signals and routed 59 reference
  files instead of 5. The detector and the benchmark's number scan now skip any directory
  holding a `SKILL.md` — the Agent Skills format's own marker — below the target root, so
  the fix covers every agent's install path rather than adding one more name to a list.
  Regression tests copy the real skill into `.github/skills` and plant fixture skills under
  Cursor, Gemini, Windsurf, and arbitrary paths.

- **Correction: the first A/B results overstated one example.** They said a checkable code
  fact and an unmeasured prediction in an unguided report sat "under the same bold
  Critical". The report actually rated them Medium and Critical. The underlying point holds
  (neither carried any evidence grade), but the claim was wrong. A paraphrase that had been
  set in quotation marks as though verbatim is now marked as a paraphrase.

- **Correction to the first A/B comparison: the arms were probably not model-matched.** The
  results said "same model", but the committed treatment output records `claude-sonnet-5`,
  while the control was dispatched later without an explicit model and recorded none (most
  likely `claude-opus-5`). The breadth result (~2.5x more control findings) is therefore
  confounded and unconfirmed. The discipline result holds and arguably strengthens, since a
  stronger unguided model still invented figures the guided arm did not. The results page
  carries a dated correction with the original claims kept visible, and the protocol now
  requires each arm's model to be pinned and recorded from run metadata.

## [2.0.0] — 2026-10-05

A major release because the human report's first section changed structure — by this
project's own definition a breaking change. The JSON interchange format is **additive-only**:
no field in `finding`, `review`, or `ground-truth` was removed or renamed, so consumers of the
machine-readable review are unaffected by the rename. The rest of the release hardens trust and
measurement: one validator now owns publishability, the detector no longer reads its own
installation, scoring is permutation-invariant, and the benchmark gained a versioned dataset
plus independent-annotation tooling. No held-out evaluation case exists yet; nothing here is a
new accuracy claim.

### Changed — breaking

- **Report section 1 is restructured.** Only section 1 changed; sections 2–11 keep their
  numbers and titles.

  | v1.1.0 | v2.0.0 |
  |:--|:--|
  | `## 1. Executive summary` | `## 1. Decision summary` |
  | `### Overall assessment` | `### Overall assessment` (unchanged) |
  | `### Most important findings` + `### Highest-risk bottlenecks` | `### Top three actions` |
  | `### Major unknowns` | `### Key unknowns` |
  | — | `### Validation commands` (new) |

  *Migration:* anything that locates content by these Markdown headings must use the new
  names. Full findings were never in section 1 and remain in section 7, unchanged.

- **Validation is stricter, so some reviews that passed v1.1.0 now fail.** Each of these was
  already wrong under the methodology; the validator now enforces it. *Migration:* drop
  `verdict` from full reviews; let change-scoped verdicts be derived rather than asserted;
  write timestamps as RFC 3339; make root-cause links agree in both directions; point every
  runtime citation at a declared artifact; use a supported `schema_version` and `spec`.

- **The Action fails on invalid configuration** instead of silently falling back. An unknown
  `fail-on` value or a malformed boolean input now stops the job, where v1.1.0 treated it as
  `never`/off. *Migration:* a workflow that passed only because of such a typo will now fail —
  fix the input.

### Added

- A versioned benchmark registry explicitly classifies the ten historical annotations as
  development-only, tracks annotation digests and change origins, and gates held-out scoring
  on independent truth, pinned commits, source metadata, and matching review provenance.
- Exploratory raw scoring now labels its evidence tier and registered development provenance;
  registered held-out truth, including an unchanged copy, must use the guarded evaluator.
- Benchmark scoring now exposes annotation-relative abstention, known-trap avoidance, and
  declared versus derived `UNKNOWN` outcomes without inventing correctness for unadjudicated
  uncertainty or free-text candidate rejections.
- Optional post-run candidate adjudication binds decisions to frozen truth and review content,
  distinguishes avoided traps, acceptable omissions, missed required findings, and unresolved
  candidates, and refuses stale or duplicate mappings.
- Held-out benchmark evaluation now requires an auditable pre-registration timestamp and URL,
  monotonic annotation-version timestamps, and a review generated after the current truth
  version was recorded.
- Ground truth can now adjudicate a verdict for one pinned change, including structured
  evidence gaps for an expected `UNKNOWN`; scoring withholds correctness for a different diff,
  and held-out evaluation rejects change-scoped reviews without matching verdict truth.
- Independent-annotation intake now validates two expert submissions against the same pinned
  repository and workload, freezes their content digests, and emits candidate pairs,
  disagreements, ambiguities, and unmatched judgments for human resolution. It explicitly
  remains ineligible as held-out evidence until that separate adjudication is completed.
- Content-bound annotation resolution now requires a distinct adjudicator to decide every
  intake unit, traces every final item to an include decision, preserves issue-versus-trap
  semantics, and emits schema-valid ground truth with frozen intake and resolution digests.
  It does not register the result or claim that held-out protocol requirements were met.
- Blinded annotation campaigns can now export two opaque expert packets per pinned
  repository without including the skill, existing truth, other assignments, or coordinator
  mapping. Each packet binds submissions to its package ID, workload, commit, optional diff
  base, and campaign freeze time; export still makes no claim about reviewer isolation,
  license verification, pre-registration, or held-out readiness.
- Campaign collection now fails closed on changed packets or protocols and on missing, extra,
  stale, cross-assigned, or same-reviewer submissions. It preserves exact returned bytes and
  raw/content hashes, binds the campaign coordinator by raw/content hashes, then emits per-case
  intake reports for human adjudication without changing held-out readiness.
- Campaign resolution collection now requires exactly one content-bound third-reviewer
  resolution per collected case, re-derives intake from preserved annotations, and
  freezes raw decisions plus generated truth with raw/content and tool hashes. It remains
  pending independent protocol review and cannot mark cases held-out-ready.
- A reference-ablation harness can freeze and compare category-only, category-plus-
  technology, and full routed bundles using paired, pinned reviews. It reports finding
  changes, adjudicated unsupported claims, context tokens, elapsed time, and cost, while
  withholding its measured-contribution score when ground-truth matching is unresolved.
- The ablation harness can export opaque, reference-limited run packages for independent
  reviewers, keeping ground truth and arm assignments outside each review package.
  It rejects placeholder or abbreviated commit pins and non-finite usage measurements.
  No empirical three-arm result is claimed yet.
- Optional structural-discovery evidence now has a vendor-neutral, versioned contract for
  call edges, query shapes, and changed paths, with file/symbol provenance at both endpoints
  and the relationship site. A stdlib validator rejects malformed or unsafe paths and,
  when given a target root, paths outside that repository. The skill treats output as
  advisory and keeps manual discovery complete; each producer must pass an independent
  paired benchmark before any default recommendation.
- Workload interviews now use an auditable adaptive gate: repository and derived evidence
  answer candidates first, only questions that can change severity, confidence, or
  recommendation survive, and survivors are ranked by ordinal expected decision value.
  Machine-readable inputs record whether a question was asked and what evidence was checked;
  validation enforces decision metadata, descending value order, and the seven-question
  maximum while allowing a zero-question interview.
- Analysis now separates broad discovery from report selection through a private candidate
  ledger, an explicit critical-path and shared-resource coverage sweep, recorded dispositions,
  root-cause merging, and only then scoring and the output budget. Plausible discarded
  candidates can retain evidence, affected path, and a revisit condition in
  `considered_not_reported`; completeness can record analyzed/identified shared resources,
  and validation rejects impossible or silently incomplete coverage counts.
- The default human report and pull-request comment now open with a bounded decision surface:
  assessment, the top three actions, three key unknowns, and three validation commands before
  detailed evidence. Finding JSON can carry structured validation commands with purpose and
  per-command production safety. Render contracts cover zero, one, five, and sixteen findings
  while retaining the full evidence, counter-evidence, alternatives, and validation sections.
- Maintained, standard-library workflow recipes now cover Claude Code, Codex CLI, and a
  vendor-neutral manual flow with one prompt and artifact contract. A complete pull-request
  workflow uses the official Codex Action's API-key proxy, hands off only the two review
  artifacts, and validates in a fresh credential-free job before publishing. It disables
  persisted checkout credentials and stays advisory by default. CI smoke-tests prompt
  generation, both provider command plans, manual validation, and workflow ordering without
  paid model calls.
- README onboarding now follows one vendor-neutral, copy-paste journey from checkout and
  environment diagnosis through an exact agent prompt, two expected artifacts, authoritative
  validation, and a concrete success signal. It also includes five two-minute troubleshooting
  paths and shows a generic finding transformed into an evidence-based one; platform-specific
  discovery commands remain in the installation guide.
- `scripts/doctor.py`, a standard-library installation diagnostic for Python compatibility,
  project and personal skill discovery, `SKILL.md`/registry integrity, writable review-output
  locations, and optional GitHub CLI availability. It prints remediation commands, supports
  JSON output and explicit plugin/cache paths, never reads application secrets or credential
  contents, and now runs in CI on Linux, macOS, and Windows at Python 3.8.

### Fixed

- The quickstart clones the release tag rather than a branch, so a local review runs a fixed,
  released version that reports the correct version number. Both workflow jobs pin the same
  tested immutable tool revision, and a no-model-call regression test exports that pinned Git
  tree and runs its documented commands, preventing a valid-looking but unusable pin.
  Repository invariants and the onboarding tests now fail if the quickstart tag diverges from
  the skill's version or if the quickstart clones `develop`.

- Known canonical stable-ID collisions are now advisory warnings instead of publication
  blockers, consistent with the documented identity limitation. Validator summaries, PR
  comments, and SARIF preserve the warning; canonical-ID mismatches and duplicate finding
  IDs remain errors, and derived verdicts are unchanged.

- Malformed scalar fields in reviews now return schema and semantic validation errors
  instead of crashing identifier lookups, priority checks, or stable-ID computation.
  The validator, SARIF CLI, and PR-comment CLI reject malformed IDs without publishing output.

- The composite Action now rejects unknown `fail-on` values and malformed boolean inputs
  before doing any work, rather than letting typos silently disable uploads, comments, or a
  requested merge gate. Inputs reach shell steps through environment variables; comment
  updates match both the marker and `github-actions[bot]`; and comment footers describe the
  configured gate accurately. Live Action CI covers `never`, `fail`, `warn`, invalid
  configuration, full mode, and `UNKNOWN`.
- Review validation is now the single publishability boundary shared by the CLI, SARIF,
  pull-request renderer, repository invariants, and composite Action. It rejects full-review
  verdicts, missing or contradictory change-scoped verdicts, unsupported schema/spec
  versions, inconsistent two-way root-cause links, and runtime citations that do not resolve
  to a declared artifact. Published verdicts are always derived from review contents.
- The stdlib JSON Schema reader now enforces RFC 3339 `date-time` fields instead of silently
  treating `format` as advisory. Its exact supported keyword subset is documented and covered
  by contract tests, while semantic-validation failures have one negative fixture per rule.
- Stability scoring now uses canonical `stable_id` values as a multiset instead of collapsing
  findings into a dictionary keyed by `(file, category)`. Repeated IDs remain separate and are
  reported as collisions, severity/priority comparisons exclude ambiguous collision pairs,
  missing IDs are explicit, and the former location/category view is retained only as a named
  approximation. Stale claims that no canonical algorithm exists were removed.
- Benchmark scoring now uses maximum-cardinality, maximum-specificity bipartite assignment
  instead of first-match traversal. Reordering findings or `expected`, `acceptable`, and
  `forbidden` annotations can no longer change the score; equal-score assignments are surfaced
  for adjudication, and every unmatched item receives a deterministic explanation. The two
  committed machine-readable treatment reports were recomputed with no primary count changes.
- `detect_stack.py` no longer treats project-scoped agent installations under `.claude`,
  `.agents`, `.opencode`, or `.codex` as application evidence. The scanner also excludes its
  own resolved skill root when it lives under the target repository and refuses to read file
  or directory symlink targets outside that repository. This prevents the installed registry
  and technology references from falsely detecting every technology the skill knows about.
- The benchmark's repository-number scan applies the same agent-state and external-symlink
  boundary, so numbers mentioned only by an installed skill cannot make an unsupported
  performance claim appear sourced.

## [1.1.0] — 2026-09-11

### Added — the first evidence that the methodology does (and does not) help

The question this project existed to answer and had never tested: does a strong model
following the methodology beat the same model asked plainly? Answered once, on real data, with
a **mixed** result reported in full rather than summarised into a win.

- **`benchmark/ab-comparison.md`** — the protocol, committed *before* any control output was
  read, so the metric definitions could not be fitted to the outcome. It states its threats up
  front: the existing corpus is biased toward the treatment (it was partly derived from
  skill-guided output), so recall is demoted to a secondary metric and the primary ones touch
  no ground truth at all. It also fixes the reporting rule in advance — a null result gets the
  same prominence a positive one would.
- **An amendment that cuts against the treatment**, added on discovering it while running the
  scorer against treatment output: three of the six primary metrics are *schema-enforced*, so a
  treatment review scores ~1.0 on them by construction. That is the format working, not better
  reasoning, and results must say so rather than averaging a guaranteed 1.0 into a headline.
- **`score.py discipline`** — citation, falsifiability, conditioned-recommendation, cargo-cult,
  confidence-ceiling and unsourced-number rates, computed from a review and the repository
  alone. Flags candidates for adjudication rather than declaring violations, and documents
  unsourced-number detection as a floor, since a coincidental match anywhere in the repo
  absolves a fabricated figure. 15 new tests.
- **`benchmark/ab-results/first-comparison.md`** — the result, with both arms' raw output
  committed so every number can be recomputed. **What held up:** two independent control runs
  each invented a *different* improvement percentage for the same recommendation (10–20% and
  10–30% for `PrepareStmt`), plus an uncited "~60–100 ms" for bcrypt; the treatment invented
  none. A generous search across ~1,700 lines of control output found exactly one
  falsifier-adjacent sentence, and it was a global caveat, not a per-finding disclosure.
  Control output carries no confidence or evidence-grade axis at all, so a code fact and an
  unmeasured prediction are typeset identically under the same bold **Critical**.
  *[Corrected 2026-10-05: the two examples were rated Medium and Critical, not both
  Critical; see the Unreleased "Fixed" entry.]*
  **What did not:** breadth. The control reported ~2.5× more findings, avoided both `forbidden`
  traps unaided — explicitly noticing the already-batched favorites path that `GT-F01` exists to
  test — and found two real issues this project's own ground truth did not contain.
- **`GT-A09` and `GT-A10`** in `gin-realworld.json`, both verified against source and both
  marked as originating from the **control** arm: soft-deleted favorite/follow rows accumulate
  because `FirstOrCreate` cannot see a tombstone, and `common.Bind` enforces `max=2048` only
  after reading and decoding the whole request body. The corpus improved because of the arm
  that was supposed to be the baseline, and that is recorded as evidence against its previous
  completeness rather than quietly absorbed.

The breadth gap is now the open defect: the output budget allows 10–15 detailed findings and
these runs reported 4–8. If the methodology suppresses real findings, that is a fault in it,
not restraint — see `docs/roadmap.md`.

## [1.0.1] — 2026-09-11

### Changed

- **GitHub default branch flipped from `develop` to `main`.** With a tagged 1.0.0 release now
  shipped, the project's primary audience is people installing or reading about the skill, not
  contributing to it — a fresh clone or repository visitor should land on the last release, not
  in-progress work. `CONTRIBUTING.md` §2 now says explicitly to switch a new pull request's
  base branch to `develop`, since GitHub no longer defaults it there.
- **The `action.yml` composite-action self-test added to both branches' required status
  checks.** It existed and passed on every PR since the live-Action-dry-run work, but was never
  wired in as a merge gate — a regression there could not actually have blocked a merge. Both
  `develop` and `main` branch protection now require it, alongside the five checks that were
  already required.

## [1.0.0] — 2026-09-10

The 1.0.0 milestone: every detection signal at `deep` tier, and the measurement system this
project's methodology needed to be more than an unverified pile of advice — a machine-readable
finding schema, a scoring harness, ground truth from real independently-run reviews, and a
GitHub Action exercised end to end against real infrastructure rather than asserted.

### Added — the first real validation run, and two harness bugs it found

The measurement system's first genuine end-to-end test against real, live data rather than
retro-annotated prose or synthetic fixtures. Two fresh `general-purpose` agents, each with no
memory of this project's own findings and explicitly forbidden from reading
`docs/evaluation.md`, `docs/review-response.md`, or `benchmark/ground-truth/`, were given only
`SKILL.md` and a freshly cloned repository, and produced a full review — Markdown report and
schema-valid JSON — against the complete, post-1.0.0 skill.

- **Two independent reviews of `gin-realworld`**, run specifically to get a real `score.py
  stability` measurement rather than the hand-diffed one `docs/evaluation.md` §3.18/§3.21
  describe. Both reproduced the dominant N+1 finding; once `gin-realworld.json`'s ground
  truth was corrected (below) to reflect what both runs actually found, each scored
  **precision 1.0 / recall 1.0** against it.
- **One review of `rails-realworld.json`** (Ruby on Rails, a stack never independently
  blind-passed before this) as an E4 attempt. It did not succeed — four real findings were
  produced, two spot-verified directly against the source before being accepted (a
  self-referential `has_many` correctness bug verified verbatim in `app/models/article.rb`;
  an unclamped `params[:limit]` verified verbatim in the controller) — consistent with
  `docs/evaluation.md` §3.7: no repository reviewed in this project's history has yet
  produced a literal zero-finding result.
- **A real harness bug, found and fixed: location matching was too brittle for a mechanism
  spanning a call chain.** Both `gin-realworld` runs found the identical N+1 and cited
  *opposite ends* of the same call chain — one the query-issuing method's definition, the
  other the call site that would actually need to change. Neither is more correct; scoring
  one as canonical and the other a miss would have scored the harness's own convention, not
  the reviews. `schemas/ground-truth.schema.json` gains `also_locations` — alternative
  locations a ground-truth item accepts alongside its primary `location` — and
  `benchmark/scoring/score.py`'s matcher checks all of them. New tests in
  `tests/test_scoring_harness.py`.
- **A real specification gap, found and then fixed with a mechanical algorithm rather than
  patched around: `stable_id` could not support cross-review comparison as originally
  specified.** The two `gin-realworld` runs agreed on the dominant finding's location (once
  fixed above), severity within one level, and recommendation — and still had 0% `stable_id`
  agreement, because `SKILL.md`/the schema described it as "derived from root cause, file,
  symbol, and mechanism" without mandating an actual algorithm, so two independently-run
  agents each invented their own hash by reasoning and were never going to agree.
  **`skills/backend-performance-review/scripts/compute_stable_id.py`** is the fix: a
  stdlib-only, mechanical accelerator over `location.file` + `location.symbol` + `category` —
  the same way `detect_stack.py` is a mechanical accelerator rather than something an agent
  reasons its way to. Freeform mechanism text is deliberately excluded from the hash inputs,
  since two honest paraphrases of the same bug must still produce the same id, which hashing
  prose would have broken. `SKILL.md` Phase 7 now instructs running the script rather than
  computing a value by reasoning; `scripts/validate_review.py` and
  `scripts/check_repo_invariants.py` both recompute the expected id from a finding's own
  fields and reject a mismatch (mutation-tested: a hand-altered `stable_id` on the committed
  example is caught by both). A known, accepted limitation, stated rather than hidden: two
  distinct findings sharing a file, symbol, and category collide, and it still cannot resolve
  two reviews citing one bug at different points in a call chain — that needs a
  human-curated `also_locations` entry or is reported via `score.py stability`'s `caveats`
  field, which stays in place. Sixteen new tests in `tests/test_compute_stable_id.py`
  (determinism, normalization, and — explicitly — that the function's signature has no
  `mechanism` parameter at all, since that omission is the point) plus three in
  `tests/test_sarif_and_verdict.py` for the new validation checks.
- **A real `forbidden`-trap false alarm, found and fixed with a new `acceptable` item rather
  than by loosening the trap.** One run's finding (SQLite's single-writer lock causing
  `SQLITE_BUSY` with no `busy_timeout`) shared a file with an existing `forbidden` trap (a
  pool-*size*/exhaustion claim the original evaluation had already ruled out) and was
  incorrectly caught by category+location matching alone, despite being a genuinely different
  and valid claim. `gin-realworld.json` now carries 8 `acceptable` items (up from 0), each
  traced to a specific verified claim, ordered so specific symbol-bearing items are tried
  before the broad, symbol-less missing-indexes item — preventing the same class of
  ordering-driven mismatch this run also surfaced.
- **A live GitHub Actions dry run of `action.yml`, both halves.** The one item this run left
  open is now closed. A permanent job, `action-self-test` in `.github/workflows/checks.yml`,
  runs `action.yml` itself via `uses: ./` on every push and PR (not just its constituent
  scripts individually) and asserts the SARIF and outputs it produces are correct; it runs
  with `comment`/`upload-sarif` off by default so it stays silent. The outward-facing half —
  actually posting a comment and uploading SARIF — was then exercised once, deliberately,
  against this repository's own PR #54 (flip the two inputs to `true`, push, confirm, revert),
  rather than left as an unverified code path: a real comment from `github-actions[bot]`
  landed on the PR with the actual review body, and a real code-scanning alert (rule
  `perf/data-access`, tool `backend-performance-review v0.6.0`) was created from the uploaded
  SARIF.

### Added — infrastructure batch, completing the 1.0.0 milestone

- **`kubernetes`, `docker`, `serverless`, and `terraform` promoted to `deep` tier — the last
  batch.** All 39 detection signals are now `deep`. No signal in `registry.yaml` is
  `conceptual` or `generic` any more.
  - **`technology/kubernetes.md`** — the CFS-quota accounting-period mechanism specifically
    behind CPU throttling (a container can be throttled within a single ~100ms period even
    while the node has spare capacity, which is why bursty multi-threaded workloads are
    disproportionately affected relative to their average CPU usage), QoS-class-driven
    eviction order under memory pressure, HPA's metrics-polling lag and deliberate
    scale-down stabilization window, `startupProbe` as the specific fix for a slow-starting
    container (rather than loosening `livenessProbe`), and namespace-level `ResourceQuota`/
    `LimitRange` as a ceiling above an individual pod's own limits.
  - **`technology/docker.md`** — PID 1 signal-handling as the specific, checkable reason
    graceful shutdown can silently not happen despite being implemented in application code
    (no init process, or a shell-wrapped `CMD` absorbing `SIGTERM`), the related zombie-
    process-reaping gap, layer-caching and image size as a startup-latency (not request-time)
    cost, copy-on-write cost on first write to a file inherited from an image layer, and
    `HEALTHCHECK` as a mechanism independent of — and easy to double-count against — an
    orchestrator's own probes.
  - **`technology/serverless.md`** — a deliberately comparative file across five platforms
    (AWS Lambda, Google Cloud Functions, Azure Functions, Vercel, Netlify), the fifth
    umbrella technology file after vector stores, object storage, task queues, and REST
    frameworks. Covers per-platform warm-instance mitigation levers (provisioned/reserved
    concurrency on Lambda are two different knobs solving two different problems, easy to
    conflate), Lambda VPC-attachment's distinct ENI-provisioning cold-start cost, invocation-
    duration ceilings that vary by an order of magnitude or more across platforms, and the
    module-scope/handler split's per-platform and per-language expression.
  - **`technology/terraform.md`** — not a runtime, so this file is shaped differently from
    every other technology file in this project: a map from provider resource types (across
    AWS, GCP, and Azure) to the exact arguments `infrastructure/resources.md`'s arithmetic
    needs (container memory/CPU, replica bounds, connection ceilings, concurrency limits,
    timeouts), plus how `count`/`for_each` versus autoscaling arguments, module layering, and
    per-environment `.tfvars` can hide or redirect which value is actually live.
  - `docs/supported-technologies.md`, README.md, and `docs/roadmap.md` updated: coverage is
    now 39 deep / 0 conceptual / 0 generic, and the "Technology promotion candidates" section
    is retained empty (rather than removed) as the eventual home for a genuinely new engine,
    framework, or platform, with the umbrella-file precedent documented for reuse.

### Added — frameworks batch (1.0.0 milestone)

- **`graphql`, `grpc`, and `rest` promoted to `deep` tier** — the frameworks batch of the
  1.0.0 "leave nothing below deep" milestone. Only the infrastructure batch (`kubernetes`,
  `docker`, `serverless`, `terraform`) remains below `deep`.
  - **`technology/graphql.md`** — the resolver-tree execution model that makes GraphQL's
    N+1 structural rather than incidental (every field in a selection set resolves
    independently; there is no "forgot to join" version of this), DataLoader's
    request-scoped batching mechanism (collapses sibling resolver calls within one tick, not
    within a single resolver), the caller-controlled-query-shape risk (unbounded nesting and
    alias-multiplied breadth) that has no REST equivalent, and federation's per-subgraph
    fan-out.
  - **`technology/grpc.md`** — HTTP/2 stream multiplexing inverting ordinary
    connection-pool-sizing reasoning (one connection now often serves many concurrent calls,
    which means an L4 load balancer sees one flow rather than N requests and can pin all of a
    client's traffic to one backend), Protobuf message-shape cost (nesting and field
    cardinality, not wire size alone, dominate (de)serialization CPU), streaming-call state
    lifetime, and automatic deadline propagation.
  - **`technology/rest.md`** — a deliberately comparative file across all fifteen frameworks
    the `rest` signal matches (FastAPI, Flask, Django, Express, NestJS, Koa, Gin, Echo,
    Fiber, Spring Boot, Actix, Axum, Laravel, Rails, ASP.NET Core), following the umbrella
    precedent `technology/vector-stores.md`/`object-storage.md`/`task-queues.md` set. Names
    which concurrency model each framework actually uses (single event loop vs.
    thread/process/goroutine-per-request vs. async-task-based) rather than writing generic
    concurrency advice true of none of them specifically — the same bar
    `docs/roadmap.md` sets for every umbrella file. Also covers Fiber's non-`net/http`
    foundation (a real correctness footgun from request-object reuse, not just a performance
    note), PHP-FPM's process-per-request model, and Rails' app-server-dependent concurrency.
  - `docs/supported-technologies.md`, README.md, and `docs/roadmap.md` updated to match;
    coverage is now 35 deep / 4 conceptual / 0 generic.

### Changed — BREAKING

- **The finding format gains four required fields, and the report gains a machine-readable
  form.** Both are breaking under this project's own definition: the finding schema changes,
  and the report's section structure changes. A report issued before this change is still
  readable, but it is not comparable field-by-field against one issued after it, and it
  cannot be scored by the tooling this unlocks.

  New required fields on every finding:

  | Field | Why it is required rather than optional |
  |:--|:--|
  | `Root cause` | Merging symptoms into one finding was already mandatory (`methodology/bottleneck-analysis.md` §2). Recording *which* cause makes the merge auditable instead of merely asserted, and makes "three symptoms, one problem" legible in the output |
  | `Counter-evidence` | The review already applied an alternative-explanation test and an intent test while discarding candidates, but left no trace of either, so a reader could not tell a candidate that survived scrutiny from one that was never scrutinized. An empty list now positively asserts that a search happened and found nothing |
  | `Why this might not matter` | Required at Medium severity and above, where a false positive costs the most. Stating the strongest case against a finding is the cheapest defense against manufacturing one |
  | `Alternatives` | Required at Medium severity and above. Guards the failure where the first plausible fix is the only one considered — usually the one that masks work rather than removing it |

  Migration: reports produced under the previous format remain valid as documents; re-run
  the review to produce a comparable one. Findings carried forward by hand need the four
  fields added, and `Counter-evidence` should be filled in honestly rather than backfilled
  as empty.

### Added

- **`schemas/finding.schema.json` and `schemas/review.schema.json`** — the report's
  machine-readable form. The Markdown report stays the primary artifact and stays
  authoritative; the JSON is the same content in a shape that can be diffed, scored, and
  compared across runs. Almost every measurement this project wants — precision and recall,
  severity and confidence calibration, run-to-run stability, historical comparison,
  cross-model comparison — was blocked on having a stable record to compare, which is why
  this landed before the benchmark corpus rather than after it.
  - Carries reproducibility metadata (commit, skill version, detector version, model), a
    completeness block, an assumption ledger, and root-cause grouping.
  - `stable_id` is derived from root cause, file, enclosing symbol, and mechanism — never
    from a line number — so the same unfixed problem keeps its identity across a refactor.
  - The severity/confidence → priority matrix is deliberately **not** duplicated into the
    schema. It stays published in `SKILL.md` alone and is enforced from there, so the matrix
    exists in one authoritative place rather than three.
- **`scripts/json_schema_lite.py`** — a small standard-library JSON Schema validator
  covering only the subset these schemas use. Chosen over a `jsonschema` dependency so that
  `python scripts/check_repo_invariants.py` still works on a clean checkout with nothing
  installed, matching the constraint the bundled detector already lives under. Extending the
  schemas may mean extending this reader — the same trade `detect_stack.py` documents for
  its YAML subset.
- **`docs/examples/review.example.json`** — a worked, schema-valid review. It lives in
  `docs/examples/` so it can never be loaded as a reference (`docs/architecture.md` §9), and
  it contains no invented runtime numbers: the finding is scored on growth derived from the
  code, its validation states a direction rather than a magnitude, and one of its
  discarded candidates is an index that would have added write cost for no read benefit.
- **`docs/review-response.md`** — a disposition for each of the 140 recommendations in an
  external review of this project: adopted, already present, reframed, deferred, or
  declined, each with a reason. The largest category is work that already existed under
  another name, which is itself worth recording.
- **Counter-evidence is now a named, recorded step** (`methodology/bottleneck-analysis.md`
  §4). The discipline partly existed already — §3's "alternative-explanation test" and
  "intent test" are counter-evidence search — but it happened invisibly and left no trace,
  so a reader could not distinguish a finding that survived scrutiny from one that was never
  scrutinized. It is now explicit about what to look for per hypothesis type, and about what
  must change when something turns up: counter-evidence that *bounds* a problem reduces
  **Severity**, while counter-evidence that *obscures* it reduces **Confidence**. The two
  are not interchangeable, and collapsing them loses the distinction the whole two-axis
  rubric rests on.
- **Detection and recommendation are now explicitly separated**
  (`methodology/bottleneck-analysis.md` §5). Deciding the answer is a cache makes
  cache-shaped evidence easier to find, and quietly relaxes the counter-evidence search
  because the conclusion is already comfortable. Naming a technology while establishing a
  mechanism is now called out as a recommendation wearing a finding's clothes.
- **Findings that interact are scored on the combination**
  (`methodology/bottleneck-analysis.md` §2). Three independently moderate issues sharing one
  constrained resource can be severe together. Guarded against inflation: the interaction has
  to be mechanical and stateable, not "both are about the database."
- **The workload model gains `DERIVED` and `MEASURED`** (`methodology/workload.md` §3),
  completing the assumption ledger. It already separated known from assumed from unknown;
  arithmetic previously had nowhere to go and could pass for a fact. `DERIVED` must show its
  inputs, and an empty `MEASURED` list is now stated rather than implied — it is the line
  that explains why almost nothing in a static review is `Confirmed`.
- **The workload interview is now adaptive** (`methodology/workload.md` §2). The
  seven-question cap stays; *which* seven is now driven by where Phase 1 found risk, and
  ranked by how much the answer would move the ranking rather than by how natural the
  question is to ask. Reviews now also close with the specific unanswered questions that
  would change the result, which is more useful than "more information is needed".
- **Review completeness** (report template §2). Repository coverage, critical paths analyzed
  against identified, technology support, runtime evidence, and an overall **review
  confidence that is explicitly not finding confidence** — every finding can be `High` while
  the review is `Low`, which means "what I looked at, I am sure about; I did not look at
  much." Unknowns are now split by cause: no evidence existing is a gap the user can close,
  an unsupported technology is a gap in this skill, and presenting them identically misleads.
  Without this block, a zero-finding result reads as "everything is healthy" — a much
  stronger claim than the one the review is entitled to make.
- **Investigation economy** (`methodology/discovery.md` §5). How much to spend on a candidate
  by what it could be worth, expanding on evidence rather than on a fixed file budget, asking
  before recommending an expensive diagnostic, and — the part most often missing — explicit
  conditions under which stopping is correct and complete. Continuing until something turns
  up is how a review manufactures findings.
- **Precision and recall are traded off per priority band** (`rubrics.md` §5). High precision
  at P0/P1, where a wrong finding costs a team a day and costs the review its credibility for
  everything after it; recall acceptable at P3. Uncertainty now explicitly pushes a candidate
  *down* a band, never up, and inflating severity to get something read is named as
  destroying the only thing that makes the scale useful.

### Added — change-scoped review as the flagship

- **A derived verdict** — `PASS` / `WARN` / `FAIL` / `UNKNOWN` — and
  `methodology/change-scoped.md`, which the mode previously lacked entirely despite the
  README calling it the mode most worth running continuously. Like priority, the verdict is
  read off a table rather than chosen: `FAIL` requires a `High`/`Critical`-severity finding
  at `High` or `Confirmed` confidence, so a hypothesis cannot block a merge.
  - **`UNKNOWN` never collapses into `PASS`.** They are different claims — "I looked and
    found nothing" versus "I could not look" — and conflating them converts a gap in the
    review into a false assurance the reader has no way to detect. `UNKNOWN` outranks
    findings, and never fails a job under any setting, because a change the review could not
    analyze is not the author's fault.
  - The file also covers the expansion boundary (stop when expansion stops touching the
    change), and **crediting fixes rather than re-flagging them** — a diff that removes an
    N+1 still contains the N+1 in its removed lines, and reading direction before scoring is
    the difference between a useful check and one teams route around.
- **Repository performance policy** (`.performance-policy.yml`), with one rule kept
  deliberately load-bearing: **a policy violation is not a measured performance problem**,
  and the two are never reported as the same thing. One is a fact about a limit the team
  chose; the other is a claim about production behavior. Conflating them lets an arbitrary
  threshold read as a measurement. A budget expressed against a baseline nobody measured is
  reported as `not-evaluable` — never as met. SLOs and business criticality enter here too,
  affecting sequencing only, never severity.
- **`scripts/to_sarif.py`** — SARIF 2.1.0 output, with three deliberate mappings:
  - **`level` comes from priority, not severity**, because SARIF has one axis and this
    methodology has two. Mapping severity alone would render a `High`/`Low`-confidence
    hypothesis as an `error` beside a confirmed regression.
  - **`stable_id` becomes `partialFingerprints`**, so a GitHub alert survives the code moving.
    A line-number fingerprint produces a fresh alert every time someone adds an import above.
  - **Adjacent `SEC-`/`COR-`/`MAINT-` findings are excluded by default.** This project has no
    security methodology, and publishing them into code scanning would present them as the
    output of a scanner it is not — a team could read a clean dashboard as evidence of a
    security review that never happened. `--include-adjacent` exists, and still emits them at
    `note` regardless of stated risk.
- **`scripts/validate_review.py`** — schema validation plus the cross-field rules a schema
  cannot express: priority against the published matrix, root-cause references, duplicate
  ids, and the rule that `Confirmed` confidence requires cited runtime evidence a review
  claiming none cannot have.
- **`scripts/pr_comment.py`** — a compact comment that keeps what compression usually loses:
  each finding's `Conditions`, its "why this might not matter", a coverage table so a `PASS`
  can be read for what it is, and policy violations visually separated from findings. Zero
  findings renders as "nothing material was found in what was reviewed" rather than as a
  clean bill of health.
- **`action.yml`** — a composite GitHub Action, plus [docs/github-action.md](docs/github-action.md).
  It does the deterministic half — validate, convert, comment, surface the verdict — and
  deliberately **does not run the review**, which needs a model, credentials, and a budget
  that belong to the caller. `fail-on` defaults to `never`: a static review with no runtime
  evidence is advice, and a check that blocks a release on its first false positive gets
  marked non-required and then deleted. The documented path is to earn the gate.
  - Two bugs were found and fixed before this shipped, both from GitHub running `shell: bash`
    with `set -e`: a `[ test ] && append` argument builder aborted the step whenever the flag
    was off, and the verdict gate failed the job precisely when the verdict was *acceptable*.
    The second is the kind of bug that looks like the check working.
- **Sixteen tests for the publishing path**, covering the ways a verdict can lie, fingerprint
  stability across a moved finding, zero findings producing valid empty SARIF, and adjacent
  findings staying out of the security dashboard.

### Added — measurement

- **`benchmark/scoring/score.py`** — scores a machine-readable review against expert ground
  truth. Standard library only. It reports precision, recall, and F1 **per category** (a
  single blended number hides "good at N+1, poor at concurrency"), severity calibration as
  exact / within-one / large disagreement, confidence calibration as claimed-versus-actually-
  correct, confidence-ceiling violations, recommendation accuracy **tracked separately from
  finding accuracy**, and restraint failures. A `stability` subcommand turns the hand-diffing
  in `docs/evaluation.md` §3.18 and §3.21 into a computed overlap figure, so the remaining
  six repositories can be checked cheaply rather than by eye.
- **`schemas/ground-truth.schema.json`** — the annotation format, with **three buckets rather
  than one list**, which is the part that matters:
  - `expected` — must be found; a miss is a false negative.
  - `acceptable` — real but not required; scored neither way. Without this, a review would be
    penalized for finding something real the annotator overlooked, which would train the
    corpus toward the annotator's blind spots.
  - `forbidden` — must **not** be reported, each with a required `why_not` stated as a fact
    about the code. This is where precision is actually measured, and **an empty `expected`
    with a populated `forbidden` is how a healthy repository gets written down** — the case
    `docs/evaluation.md` §3.7 records as never cleanly obtained across four repositories, and
    the one this project's central claim rests on.
- **`benchmark/README.md`** — what to annotate first and why, in priority order. The
  zero-findings repository is first. `benchmark/ground-truth/` ships empty on purpose:
  annotations are the expensive part, and committing placeholder ones would put fabricated
  truth into a repository whose first rule is not to fabricate.
- **Twenty-nine tests for the harness**, built the way the invariant checker was — by trying
  to fool it. They cover a review that misses everything, one that manufactures a finding on
  a healthy repository, one that finds the right problem and recommends Redis anyway, one
  that calls a Medium issue Critical, and one that claims `Confirmed` with no runtime
  artifact. One of them found a real bug in the matcher before it was ever used: a basename
  fallback matched `orders/service.py` against `users/service.py`. Matching is now
  suffix-only, because a wrong match is silent while an unmatched annotation prints a MISSED
  line somebody can correct.
- **The ground-truth corpus, seeded from all eight independently blind-passed repositories
  recorded in `docs/evaluation.md`**, plus one change-scoped case, nine files total:
  `gin-realworld.json` (the N+1 traced through the serializer chain, §3.1/§3.9/§3.18),
  `fastapi-full-stack-template.json` (unbounded pagination, §3.2/§3.10), `urlshortener.json`
  (the one repository with real `Confirmed`-grade runtime evidence — the benchmarks were
  actually run, §3.5/§3.11), `github-signature-verifier.json` (a severity corrected from
  `Medium` to `High` between two independent passes on evidence the first pass had already
  read and set aside, §3.7 → §3.8 — itself a worked example of what severity calibration
  exists to catch), `spring-boot-realworld.json` (JVM — an unbatched GraphQL N+1 with a
  working REST counter-example in the same codebase, §3.13), `realworld-axum-sqlx.json`
  (Rust — five findings including a full-table scan the codebase's own source comment calls
  a DoS vector, and a `spawn_blocking` offload correctly *not* flagged as blocking, §3.14),
  `aspnetcore-realworld.json` (.NET — a synchronous EF Core transaction wrapping every
  request inside an `async` handler, §3.15), `node-express-realworld-prisma-postgres.json`
  (Node.js/Prisma — an unbounded relation fetch where the already-computed efficient form is
  silently discarded in favor of the expensive one, §3.16), and
  `gin-realworld-pr49-change-scoped.json` (ground truth for a real, merged PR, testing that a
  review credits a genuine fix while still catching the untouched half of the same problem
  one call deeper, §3.6).
  - Every `forbidden` trap is a false positive the underlying blind pass actually encountered
    and rejected, not a hypothetical one; four files carry a thin or empty `forbidden` list
    rather than one, because their source write-ups describe what was correctly declined
    only in prose without pinning an exact file:line — inventing a location to fill the field
    would violate the same no-invented-facts discipline this corpus exists to hold reviews to.
  - Scored end-to-end against hand-constructed reviews to confirm the harness works on real
    corpus data: a manufactured false positive on one `forbidden` trap correctly halves
    precision and is named in the restraint report; a partial review covering 3 of the
    5-finding Rust file correctly scores 0.6 recall with a per-category breakdown that
    separates a 0.0-recall category from a 1.0-recall one in the same result.
  - Case 2 (a repository whose correct answer is zero findings) remains open: none of the
    nine files satisfy it, consistent with `docs/evaluation.md` §3.7's finding that no
    repository reviewed so far has produced a literal zero-finding result.
  - `benchmark/ground-truth/.gitkeep` removed — the directory documented as "empty on
    purpose" no longer is.
  - Not yet annotated: the second independent pass used for stability measurement (§3.18,
    §3.21) — that needs a second, distinct `review.json` scored with `score.py stability`
    against the first, not a ground-truth file.

### Added — detection

- **Four-level evidence strength on every detection** (`detect_stack.py`). The script already
  graded evidence two ways; `direct` / `indirect` / `weak` / `ambiguous` makes the
  distinction that actually matters visible: a file that *declares* an engine
  (`schema.prisma`'s `provider`, `knexfile.js`'s `client`, a connection scheme in a manifest)
  versus a dependency that merely *implies* one. A declared driver is not proof the datastore
  is reached at runtime, and the review should confirm an indirect match against a real
  import before believing it. Each signal also carries a deterministic `confidence`, capped
  below 1.0 — detection is evidence for a human to verify, not a conclusion.
  - `ambiguous` covers the specific class of bug behavioral evaluation found twice: a short,
    collision-prone token matching only inside a lockfile, where base64 hashes live.
  - The older `weak_evidence` boolean is unchanged and still emitted, so nothing consuming
    it breaks.
  - One bug in the grading was caught by running the detector against this repository: a
    connection-scheme token was graded `direct` even when its only match was in an arbitrary
    YAML file, promoting a documentation mention to the grade of a real datasource
    declaration. Fixed, with a regression test.
- **Service topology for monorepos** (`detect_stack.py`, `methodology/discovery.md` §2). A
  repository with a runtime manifest in more than one subdirectory is not one stack, and the
  flattened union across all of them describes no single service accurately — it routes
  reference files for engines half the services never touch, and scopes findings to "the
  repository" when the reader needs to know which service to fix. `services[]` now carries
  per-service detection and its own `references_to_load`; `workspace_markers` reports
  `pnpm-workspace.yaml`, `lerna.json`, `turbo.json`, `nx.json`, `go.work`, and `rush.json`.
  Nested manifests collapse into their parent service rather than becoming peers.
- **Nineteen new regression tests**, extending the existing corpus rather than starting a
  parallel one:
  - the evidence grades, including the grading bug above;
  - service topology, including nesting and the single-service case;
  - **secret safety, now automated** — `docs/evaluation.md` §2 calls this the check worth
    re-running on every scanner change, and it was previously manual. A real `.env`
    containing a real connection string is scanned, reported present, and proven never read;
  - **hostile repository content** — a README carrying prompt-injection text must produce
    byte-identical detection to one without it, an injected manifest comment must not
    suppress a signal, and a planted `registry.yaml` must not reroute reference loading.
    Repository content is data, never instructions; for a skill pointed at arbitrary
    third-party code, that is a security property and now has tests.
- Three new repository invariants, all mutation-tested before being trusted, per the
  practice `docs/evaluation.md` §1 sets:
  - the schema's `severity`, `confidence`, `priority`, and `category` enums must match
    `SKILL.md` in both directions, so a rubric edit cannot silently leave the schema behind;
  - the worked example must validate against the schema, and every finding in it must carry
    the priority the published matrix derives;
  - the report template must reference the schema, since a schema nothing points at is one
    nobody will keep current.
- `sqs` and `task-queue` promoted to `deep` tier — the fourth batch of the 1.0.0 goal, and
  the point at which **no signal in the registry is `generic` tier any more**:
  - **`technology/sqs.md`** — visibility timeout as the specific lease mechanism behind
    redelivery, Standard's documented at-least-once/best-effort-ordering behavior as
    correctness-relevant rather than a bug, FIFO's per-message-group-ID throughput ceiling,
    and long polling as both a cost and a message-completeness question (short polling can
    under-report what's actually on the queue, not just waste requests).
  - **`technology/task-queues.md`** — a comparative file across Celery, Sidekiq, BullMQ,
    RQ, Dramatiq, Hangfire, Temporal, and Asynq. Leads with backing store as the throughput/
    failure-mode determinant (Hangfire's SQL-backed default sharing the application's own
    database and connection pool, unlike every Redis/broker-backed alternative), and a
    table of default retry behavior that varies enormously and counterintuitively across
    libraries (Sidekiq retries up to 25 times over ~21 days by default; BullMQ/RQ don't
    retry at all unless configured). Flags Temporal explicitly as a durable-execution engine
    rather than a simple job queue, rather than forcing it into the same comparison table.
  - Detection audit found `sqs` had never matched the boto3 Python client, AWSSDK.SQS
    (.NET), or the AWS SDK v2 Java/Gradle coordinate at all — fixed with tokens quoted the
    same way the Node.js `pg` fix was, since bare `sqs` was already known to collide with
    base64 lockfile hashes (the same class the `task-queue` signal's own `rq` removal
    documents).
- PHP and Ruby promoted to `deep` tier — the third batch of the 1.0.0 goal, and the point
  at which **every runtime signal in the registry is `deep`**:
  - **`technology/php.md`** — the shared-nothing, tear-down-per-request execution model as
    the fact that changes what "startup cost" means for this runtime (in-process caches
    don't survive between requests; persistent DB connections trade that cost against a
    real state-leakage risk), OPcache as the single most consequential and most overlooked
    setting, Composer's autoloader production mode, PHP-FPM worker-pool sizing as a direct
    analogue of connection-pool sizing, and the state-leakage risk newer persistent-process
    runtimes (Swoole, RoadRunner, FrankenPHP) reintroduce by inverting that model.
  - **`technology/ruby.md`** — the GVL as the fact determining whether threads or processes
    actually fix a given bottleneck (I/O concurrency vs. CPU parallelism), copy-on-write
    memory sharing across forked workers and how Ruby's own GC has historically undermined
    it, GC heap-growth tuning after boot, Sidekiq concurrency's same GVL constraint applied
    to background jobs, and YJIT's default-on status as of Ruby 3.3.
- `vector-store` and `object-storage` promoted to `deep` tier — the second batch of the
  1.0.0 goal, and the point at which **every datastore signal in the registry is `deep`**,
  including both multi-vendor umbrellas:
  - **`technology/vector-stores.md`** — a comparative file across Pinecone, Weaviate,
    Qdrant, Milvus, Chroma, pgvector, FAISS, and LanceDB. Leads with the table
    `docs/supported-technologies.md` named as the actual gap: what the search-breadth
    parameter is really called in each engine (`ef`, `ef_search`, `nprobe`, `efSearch`,
    `search_ef`, `hnsw.ef_search`...). Also covers per-engine filter-integration mitigations,
    and deployment model as a first-class axis — FAISS as an in-process library with no
    network round trip and no built-in filtering, LanceDB as disk-first by design rather
    than assuming memory residency, and pgvector inheriting the Postgres query planner.
  - **`technology/object-storage.md`** — a comparative file across S3-compatible services,
    GCS, Azure Blob, and MinIO. Resolves the read-after-write consistency question the
    category file deliberately declines to answer, per provider (S3: strong since December
    2020; GCS and Azure: strong since launch; MinIO: depends entirely on the self-hosted
    deployment). Also covers multipart/block/compose mechanics and their real limits per
    provider, archive-tier retrieval as an availability trap rather than only a cost one,
    and MinIO as the one provider where underlying infrastructure is a legitimate review
    question at all.
  - Detection audit found `object-storage` had never been checked per-runtime at all (it
    was `conceptual` tier since inception): all 9 cases tested across Go/.NET/JVM/Node for
    S3/GCS/Azure Blob failed before this promotion. Fixed with 9 new tokens.
  - Also fixed: `pgvector`'s `CREATE EXTENSION vector` detection (a bare migration with no
    package-manifest dependency at all) and LanceDB's renamed Node.js package
    (`@lancedb/lancedb`, formerly `vectordb`).
- Six datastore engines promoted to `deep` tier — the first batch of the 1.0.0 goal of
  leaving no signal below `deep`, and the point at which **every datastore engine in the
  registry is `deep`**:
  - **CockroachDB** (`technology/cockroachdb.md`) — application-visible serializable retry
    errors as required handling rather than an error path, sequential-key hot ranges, the
    Raft consensus floor under write latency, distributed execution, and follower reads.
    Also records the discovery trap that it speaks the PostgreSQL wire protocol, so a repo
    using it names only Postgres drivers and fires the `postgres` signal instead.
  - **Couchbase** (`technology/couchbase.md`) — the KV-versus-N1QL cost gap, resident ratio
    and cache-miss ratio as the health metric, primary indexes masking missing indexes as
    silent full scans, vBucket distribution, and per-operation durability levels.
  - **Cloud Firestore** (`technology/firestore.md`) — per-document read billing as the
    binding constraint rather than latency, mandatory composite indexes alongside
    write-amplifying automatic single-field indexing, the ~1 sustained write/second
    per-document ceiling, monotonic-key hotspots, and security rules incurring billed reads.
  - **Neo4j** (`technology/neo4j.md`) — page cache versus heap as the split that decides
    whether index-free adjacency is actually fast, indexes anchoring a query rather than
    accelerating traversal, the `Eager` and `CartesianProduct` plan hazards, dense-node
    thresholds, and `neo4j://` versus `bolt://` routing.
  - **Amazon Neptune** (`technology/neptune.md`) — three query languages over two data
    models, cluster/reader/instance endpoint routing (and reader-endpoint DNS pinning), the
    instance class as the only memory lever, the bulk loader versus per-row inserts, and
    query timeouts turning unbounded traversals into errors.
  - **InfluxDB** (`technology/influxdb.md`) — the 1.x/2.x/3.x generational split as the fact
    that precedes every other claim (3.x substantially removes the cardinality wall that
    dominates 1.x/2.x reasoning), `inmem` versus TSI deciding whether cardinality growth OOMs
    or merely degrades, shard-duration/retention alignment, and unbatched line-protocol
    writes.

### Fixed

- Detection tokens widened for four of the six engines above, audited per-runtime before
  promoting rather than after: `cockroachdb` (`cockroachlabs`, `crdb_internal`), `couchbase`
  (`gocb`, `com.couchbase`, `CouchbaseNetClient`, `couchbases://`), `firestore`
  (`firestore.indexes.json`), `neo4j` (`Neo4j.Driver`), and `influxdb` (`influxd`,
  `org.influxdb`, `com.influxdb`). The `neptune` entry gained a note that its `gremlin`,
  `sparql`, and `opencypher` tokens name query languages rather than the engine.

### Changed

- Branching model: trunk-based development replaced by a two-branch model — `develop` (the new
  default branch, where work lands) and `main` (the last released state, and the only branch
  tags are cut from), with `hotfix/` branches from `main` back-merged into `develop`. The
  previous model named the exact condition for revisiting it — shipping versioned releases that
  need work to continue independently of them — and that condition now holds: six releases
  landed in the project's first weeks, several cutting a version for what was really one
  afternoon's work. See [CONTRIBUTING.md §2](CONTRIBUTING.md#2-branching-and-pull-requests) and
  the release-cadence note above.

## [0.6.0] — 2026-09-10

### Added

- Oracle Database promoted to `deep` tier: `technology/oracle.md`, covering bind-variable/
  shared-pool hard-parse storms, undo-based read consistency and `ORA-01555`, PL/SQL
  context-switch cost versus `BULK COLLECT`/`FORALL`, bitmap-index OLTP locking risk,
  sequence-`CACHE` contention, and RAC Cache Fusion wait events. The registry's driver
  match list was also widened per-runtime (Go `godror`, .NET `Oracle.ManagedDataAccess`,
  and the `jdbc:oracle:thin:@` connection scheme), rather than repeating the incomplete-
  match-list pattern this session already fixed for six other engines.
- `docs/evaluation.md` §3.21, a second inter-run-consistency blind pass — this time on
  `spring-boot-realworld-example-app` (JVM), a different repository and stack than §3.18's
  `gin-realworld` (Go). All five of the original blind pass's findings (§3.13) reproduced by
  location and mechanism; the priority matrix again applied with zero disagreements. New
  result: two findings' severity escalated between the two runs because SQLite was promoted
  to `deep` tier in between, and the later run cited the new `technology/sqlite.md` directly
  as its reason — direct evidence a tier promotion measurably improves review quality, not
  just changes it.
- `docs/evaluation.md` §3.20, a real-tokenizer context-cost measurement replacing §3.19's
  byte-count proxy: four synthetic stack-breadth scenarios (single-signal to five
  `deep`-tier signals across four categories at once), each routed by actually running
  `detect_stack.py` rather than a hand-assembled file list, tokenized with `tiktoken`'s
  `cl100k_base` encoding. Result: 25.4% of the naive full-corpus baseline for the minimal
  scenario, up to 48.6% for the maximal one — a measured range in place of §3.19's single
  anchored point. Closes #27.

### Fixed

- Driver-coverage audit of every `deep`-tier signal against a real dependency declaration
  per supported runtime (not a hand-picked sample) found nine false negatives of the same
  shape as the already-fixed `sqlite-jdbc` and EF Core SqlServer gaps: a signal's
  `match:` list covering the driver a promotion happened to be tested against, but not the
  dominant driver in every runtime that signal claims to support. Fixed: `postgres` (Go
  `lib/pq`; Node.js `pg`, closing #40), `mysql` (.NET `Pomelo.EntityFrameworkCore.MySql`),
  `sqlite` (.NET `Microsoft.EntityFrameworkCore.Sqlite`; Rust `rusqlite`), `redis` (JVM
  `io.lettuce`, Spring Boot's default Redis client), `rabbitmq` (JVM
  `spring-boot-starter-amqp`; Rust `lapin`), `memcached` (Python `pylibmc`). The audit
  itself is now a committed regression fixture
  (`tests/test_detect_stack_regressions.py::DriverCoverageTests`) run in CI, so a future
  promotion missing its dominant driver in some runtime fails the same way rather than
  waiting to be found by accident during an unrelated evaluation pass.
- The same audit found two cases of a different shape: Node.js's Sequelize and Knex name no
  specific engine in `package.json` at all — the dialect lives only in a separate config
  file (`config/config.json`, `knexfile.js`). `detect_stack.py` now reads both, the same way
  it already reads Prisma's `schema.prisma`: Sequelize's dialect field spells most engines
  out in full (already-covered tokens) except `sqlite`, added as a bare token; Knex's
  abbreviated Postgres client id (`client: 'pg'`) is caught via quoted-literal tokens, the
  same technique used for the Node.js `pg` package fix above.
- `Pipfile`/`Pipfile.lock`, found incidentally while making the fix above: stored
  capitalized in `CONTENT_FILES` while every lookup lowercases the filename first, so a
  real Pipfile's content was silently never read at all, since project creation.

## [0.5.0] — 2026-09-09

### Added

- `technology/clickhouse.md`, promoting the `clickhouse` registry signal from
  `conceptual` to `deep`. Covers MergeTree engine-variant correctness/timing trade-offs
  (`ReplacingMergeTree`/`SummingMergeTree`/`AggregatingMergeTree`/`CollapsingMergeTree`),
  the `ORDER BY`-vs-`PARTITION BY` distinction, the sparse primary index's
  `index_granularity` floor on point-lookup cost, mutations as asynchronous whole-part
  rewrites, "too many parts" as a specific named insert-saturation failure, the default
  join algorithm's in-memory right-hand-table limit, data-skipping secondary indexes, and
  materialized views as insert-triggered rather than query-time. Closes #20.
- `technology/sqlserver.md`, promoting the `sqlserver` registry signal from `conceptual`
  to `deep`. Covers automatic lock escalation (~5,000 locks per statement), RCSI/snapshot
  isolation as an opt-in departure from the locking `READ COMMITTED` default, tempdb as a
  single shared resource behind row versioning/temp tables/spills, parameter sniffing as a
  distinct mechanism from stale statistics, heap forwarding-pointer fragmentation, and
  `WITH (NOLOCK)`'s correctness risk (not just staleness) under a concurrent page split.
  Closes #21.
- `technology/memcached.md`, promoting the `memcached` registry signal from `conceptual`
  to `deep`. Covers the absence of persistence, replication, and clustering as
  architectural (not configurable) facts, client-side sharding/hashing as what decides a
  topology change's blast radius, slab-allocation calcification, per-slab-class segmented
  LRU eviction, `cas` as the only concurrency primitive (no richer data structures to fall
  back on), the multi-threaded worker-thread model as a direct contrast to Redis's
  single-threaded execution, and the fixed item-size ceiling. Also fixes a pre-existing
  registry gap: the `memcached` entry's load list was missing `databases/universal.md`,
  unlike every other datastore/cache entry. Closes #22.
- `technology/sqlite.md`, promoting the `sqlite` registry signal from `conceptual` to
  `deep`. Covers the whole-database-file single-writer lock (a lock in *kind*, not just
  duration, unlike every other relational engine covered), WAL mode as buying concurrent
  readers but never concurrent writers, why a larger connection pool provides no
  additional write throughput here, the database file's location on a network filesystem
  as a correctness precondition rather than a performance question, type affinity making
  an implicit-conversion index miss more likely than the category file's general warning
  suggests, and the absence of any background process (no autovacuum, no auto-`ANALYZE`,
  no checkpoint daemon) that every client-server engine in this skill's coverage has.
  Closes #23.

Coverage is now 19 `deep` · 18 `conceptual` · 2 `generic`, up from 15/22/2. Every engine
named in the roadmap's "Technology promotion candidates" list at the start of this
release cycle is now `deep`.

## [0.4.0] — 2026-09-09

### Added

- `technology/cassandra.md`, promoting the `cassandra` registry signal (also matching
  ScyllaDB) from `conceptual` to `deep`. Covers compaction-strategy trade-offs
  (STCS/LCS/TWCS), engine-specific tombstone thresholds and `gc_grace_seconds`, read repair
  and hinted handoff, lightweight transactions (Paxos) as an expensive anti-pattern when
  overused, `ALLOW FILTERING`/multi-partition `BATCH` as checkable CQL-text red flags, and
  where ScyllaDB's shard-per-core/no-GC architecture diverges from Cassandra's JVM-based one.
  Closes #19.
- `technology/elasticsearch.md`, promoting the `elasticsearch` registry signal (also matching
  OpenSearch and, partially, Solr) from `conceptual` to `deep`. Covers named circuit breakers
  (request/fielddata/parent), heap-vs-OS-page-cache sizing, the three storage layers
  (`_source`, doc values, stored fields), `scroll`/`search_after`/point-in-time as three
  deep-pagination mechanisms with different resource trade-offs, the bulk API's own thread
  pool and its `429`/`EsRejectedExecutionException` rejection mode, and node-role topology as
  a distinct bottleneck surface. Solr's ZooKeeper-based coordination and admin surface are
  explicitly scoped out beyond a brief note. Closes #18.

Coverage is now 15 `deep` · 22 `conceptual` · 2 `generic`, up from 13/24/2.

### Fixed

- The "update CHANGELOG under Unreleased" checklist item existed only in
  `docs/extending.md`, not in `.github/PULL_REQUEST_TEMPLATE.md`'s actual review gates or
  `CONTRIBUTING.md` §6 — both the Cassandra and Elasticsearch PRs above skipped it as a
  result. Added the gate to both, and refreshed `docs/roadmap.md`'s stale
  "Technology promotion candidates" list (Elasticsearch and Cassandra were still listed
  after their own promotion) and its "Project infrastructure" section (both items —
  Markdown link checking, cross-platform CI — had already shipped).
- `scripts/check_repo_invariants.py`: two new checks so this class of drift fails CI
  instead of passing silently — a `deep`-tier registry entry with no `technology/` file in
  its load list (or vice versa: a non-`deep` entry loading one), an orphaned
  `technology/*.md` file nothing loads, and `docs/roadmap.md` still naming an
  already-`deep` signal as a promotion candidate.

## [0.3.0] — 2026-08-31

### Added

- Documented installation for OpenCode, Google Antigravity, and OpenAI Codex CLI in
  `docs/installation.md` §4 and `README.md` — no packaging change was needed, since all three
  either read the existing `.claude/skills/<name>/SKILL.md` layout directly (OpenCode) or use
  the same `.agents/skills/<name>/SKILL.md` convention as each other (Antigravity, Codex CLI).
  Checked against each tool's published documentation, not run end-to-end against a local
  install of any of the three — see the caveat added to the conventions verification record.
- `distributed/multi-tenancy.md` — the one v2 domain named in the original build specification
  (`guideline.md` §12.2) with no coverage at all until now: isolation models (silo, pool, bridge,
  shared-everything), noisy-neighbor mechanics on a shared connection pool/cache/thread pool, the
  presence-or-absence of per-tenant fairness as the single highest-value check, and the
  tenant-size-skew failure mode where a schema tuned for the median tenant fails at the outlier.
  Routed from `SKILL.md`'s reference-routing table and from `methodology/discovery.md`'s
  shared-resources checklist.
- `principles/resources.md` §8, "Observability overhead" — the cost of instrumentation itself
  (hot-path log volume, unbounded metric-label cardinality, trace sampling rate as a coverage/cost
  trade-off, APM/agent per-request overhead, the self-monitoring feedback loop), closing the gap
  where the finding-format's `Category: observability` had no reference file whose findings were
  expected to carry it — see the routing-coverage invariant below, which is what surfaced this gap.
- A `Category` column in `SKILL.md`'s reference-routing table, and
  `scripts/check_repo_invariants.py`'s new `check_category_routing_coverage` check enforcing that
  every value in the finding-format `Category:` enum resolves to at least one routing-table row.
  Mutation-tested by removing `observability` from the table and confirming the check fails with
  the expected message before restoring it. Closes a real gap the existing architecture self-check
  did not catch: `observability` and `cost` findings had nowhere to route to.
- File-level match provenance in `scripts/detect_stack.py`. `scan()` now returns per-file records
  instead of one flattened corpus string, and `detect()` attributes every match to the specific
  file(s) it came from, grading a signal `weak_evidence: true` when every match for it landed only
  in a non-manifest YAML file (a CI workflow, a k8s values file, arbitrary docs) rather than a real
  dependency manifest, lockfile, or matching filename. Self-scanning this repository previously
  reported roughly thirty spurious signals (Cassandra, Oracle, PHP, Kubernetes, and more) with no
  way to tell they were all matching inside `registry.yaml` itself — the one file in the repo that
  necessarily contains every match token in the system by construction. They are now all correctly
  flagged weak and traced to that one file, and `main()` surfaces a single actionable warning
  rather than silently returning them as ordinary detections. `detect()` still accepts a plain
  string corpus for backward compatibility, so the ten existing regression tests pass unchanged;
  five new tests cover the grading logic. `methodology/discovery.md` now tells the agent how to
  read the new field.
- Two further independent blind passes, closing two of the three untested `deep`-tier
  runtime-coverage gaps named in `docs/evaluation.md` §3.12: JVM
  (`gothinkster/spring-boot-realworld-example-app`, §3.13) and Rust
  (`launchbadge/realworld-axum-sqlx`, §3.14) — see Evaluation below.
- `docs/examples/node-mongo-redis.md` — the second worked example, delivering the "Planned"
  Node.js + MongoDB + Redis example named in v0.2.0. Synthetic per the examples policy (§16 of
  `guideline.md`): an Express + Mongoose + Redis/BullMQ service with a per-post N+1 query loop, a
  synchronous `bcrypt.hashSync` call blocking Node's single event-loop thread for every
  concurrently-open connection on that process (not just the request that triggered it), a
  connection-pool-arithmetic check against a cited MongoDB Atlas tier limit, and a `KEYS`-based
  cache invalidation contending with a BullMQ queue sharing the same Redis instance. Carries the
  required explicit unknowns and four deliberately-declined optimizations with stated reasons.

### Fixed

- `registry.yaml`'s `sqlite` signal never matched `org.xerial:sqlite-jdbc` (the dominant Maven
  Central artifact for SQLite on the JVM) or the `jdbc:sqlite:` connection-string scheme — found
  during the JVM blind pass (§3.13), which located the datastore only because
  `methodology/discovery.md`'s "check connection-string schemes regardless of the accelerator's
  output" instruction told it to read `application.properties` by hand. An agent that trusted the
  accelerator's zero-datastore result would have skipped `databases/relational.md` entirely and
  missed two of that review's three highest-priority findings. Fixed, with two new regression
  fixtures in `tests/test_detect_stack_regressions.py`, verified to fail against the pre-fix
  registry before being accepted, per this project's own regression-fixture discipline (§4).
- `technology/rust.md` described Tokio's blocking-thread pool only as "usually small by default,"
  with no concrete default or the `Builder::max_blocking_threads` configuration knob — found
  during the Rust blind pass (§3.14), which had to reason from general Tokio knowledge outside the
  file to correctly score a finding as bounded rather than unbounded. Now states the default (512
  threads) and names the builder method.
- `SKILL.md` Phase 1 now states explicitly that `references_to_load` is necessarily partial: it
  structurally cannot include an "Always available" routing-table row triggered by a *usage
  pattern* (`application/data-access.md`, `application/connection-pools.md`,
  `application/serialization.md`) rather than a registry-matched technology signal. Found during
  the Rust blind pass, which caught the resulting gap in that specific review only by
  cross-checking the routing table by hand rather than trusting the accelerator's output as
  complete — a documentation fix ensuring a less careful pass is told to do the same.

### Evaluation

- `docs/evaluation.md` §3.13–§3.15: two further independent blind passes (JVM, Rust), each with no
  memory of this project's own findings and — unlike every prior blind pass — no prior author
  review of the target repository to compare against at all, only the choice of repository and
  the prompt: the first fully author-uninvolved runs in this evaluation's history. Both reproduced
  the pattern established across §3.8–§3.11 (a `Critical`/`P0` finding with direct code-level
  evidence, at least one real correctness or security issue filed correctly under rule 8's
  "Adjacent findings" convention on a repository that convention had never been tested against),
  and both additionally did something none of §3.8–§3.11 did: found a real, now-fixed bug in the
  skill's own detection or reference content, not only missed evidence in the target repository.
  Status table, required-cases table, and known-gaps list (§5) updated accordingly; only .NET
  remains among the `deep`-tier runtimes with no independent pass.

## [0.2.0] — 2026-08-26

### Added

- `technology/node.md` — the first per-runtime technology reference, promoting Node.js from
  `conceptual` to `deep`. Covers what `runtimes/universal.md`'s taxonomy deliberately leaves
  generic: event-loop phase ordering and microtask-starvation as a distinct failure mode from a
  single blocking call, the libuv thread pool's small default size and the specific operations
  that share it, the concrete mechanisms (`cluster`, `worker_threads`) behind the runtime's
  "parallelism: no, or restricted" dimension, and V8's default heap ceiling as a concrete,
  checkable instance of the container-memory-limit interaction the taxonomy describes
  abstractly.
- `technology/python.md` — promotes Python (CPython) to `deep`. The WSGI-vs-ASGI concurrency-
  model split as the single fact to establish before scoring anything (the identical blocking
  call is a bounded capacity cost under one model and a `Critical`, system-wide-for-that-worker
  finding under the other); the GIL as the concrete mechanism behind the runtime's parallelism
  dimension, including why "we added threads to a CPU-bound job and got no speedup" is expected
  behavior, not a bug to chase; reference counting as the primary (not generational-only)
  memory-reclamation path; and the monkey-patched-cooperative-concurrency failure mode where one
  unpatched dependency blocks a whole `gevent`/`eventlet` worker silently.
- `technology/jvm.md` — promotes JVM (Java/Kotlin) to `deep`. The thread-per-request vs.
  reactive-event-loop vs. virtual-thread (JDK 21+) concurrency-model split that determines the
  severity of an identical blocking call, including carrier-thread pinning as the specific way
  virtual threads' cheap-blocking property gets silently defeated; JIT warm-up as a first-class,
  structural performance dimension rather than a footnote; the real trade-off between GC
  algorithms (Parallel, G1, ZGC/Shenandoah) instead of one fixed collector; and off-heap/metaspace
  memory as invisible to heap-only monitoring, including the pre-JDK-8u191/JDK-10
  container-awareness gap as a real, dangerous default on older images.
- `technology/go.md` — promotes Go to `deep`. The M:N goroutine scheduler that makes a blocking
  call mostly (not entirely) cheap — with the two failure modes that survive it: pre-1.14
  cooperative-preemption starvation from a tight CPU-bound loop, and unbounded goroutine spawning,
  which nothing in the language bounds on its own; goroutine leaks (a goroutine blocked forever on
  a channel) as this runtime's most distinctive resource-growth pattern; `GOMAXPROCS` defaulting
  to host CPU count as a specific, checkable container-CPU-quota mismatch; and the GC's
  budget-based (`GOGC`/`GOMEMLIMIT`) tuning model, a genuinely different trade-off shape from the
  JVM's choice between collector algorithms.
- `technology/dotnet.md` — promotes .NET (the modern, cross-platform CLR) to `deep`. Thread-pool
  starvation from sync-over-async (`.Result`/`.Wait()`/`.GetAwaiter().GetResult()`) as the CLR's
  core concurrency failure mode, with its own distinct symptom shape (progressive latency
  degradation from the thread pool's slow hill-climbing ramp-up, not an immediate collapse); the
  narrower sync-over-async deadlock condition, which depends on `SynchronizationContext` capture
  and is correspondingly less likely under ASP.NET Core's default hosting than under classic
  ASP.NET; value-type boxing as a checkable, silent reintroduction of GC pressure a struct was
  meant to avoid; and Server-vs-Workstation GC as the throughput/footprint trade-off, alongside a
  genuinely positive note that .NET Core 3.0+ already reads container cgroup limits by default
  (unlike the JVM's and Go's historical gaps in this area).
- `technology/rust.md` — promotes Rust to `deep`, completing the six per-runtime references
  planned for this coverage push. The absence of a garbage collector entirely (deterministic
  RAII-based reclamation), with `Rc`/`Arc` reference cycles as the one leak vector that survives
  it since Rust has no cycle-detecting collector; the fact that the async runtime (almost always
  Tokio) is a third-party ecosystem choice rather than a language or stdlib feature; the narrower
  blast radius of a blocked worker thread under Tokio's default multi-threaded scheduler versus a
  genuinely single-threaded event loop, with `spawn_blocking` as the idiomatic fix; static
  dispatch via monomorphization as the default, with `dyn Trait` as an explicit, checkable opt-in;
  and the recurring evaluation mistake of drawing conclusions from a debug build instead of
  `--release`.
- `technology/mysql.md` — promotes MySQL/MariaDB to `deep`. InnoDB's clustered-index primary-key
  design (the single highest-value InnoDB-specific check: a random/UUID primary key fragments the
  table on every insert, unlike a heap-organized engine), `REPEATABLE READ` gap/next-key locking
  as a specific, checkable source of contention and deadlocks that a `READ COMMITTED`-default
  mental model under-predicts, buffer-pool sizing conventions that are not interchangeable with
  Postgres's `shared_buffers` guidance, and the query-cache-as-write-bottleneck hazard on pre-8.0
  deployments.
- `technology/dynamodb.md` — promotes DynamoDB to `deep`, completing both roadmap-listed
  `conceptual`-engine promotions. Partition-key-driven hot partitions as the concrete mechanism
  behind DynamoDB's throughput distribution (with adaptive capacity's real but bounded
  mitigation); `Scan`'s per-item-examined billing model as the reason a request-path scan is a
  severe finding here specifically, not just a slow one; a Global Secondary Index's separate
  capacity and how its throttling propagates back to the base table's writes; the hard 400 KB
  item-size ceiling versus the graduated "large values cost more" reasoning generic key-value
  stores get; the eventual-vs-strong consistency cost trade-off, including that GSIs support
  eventually consistent reads only; and TTL's best-effort (not precision) deletion timing.
- `technology/kafka.md` — promotes Kafka/Redpanda to `deep`, the first message-broker reference.
  Consumer-group rebalancing as the concrete mechanism behind partition-bounded parallelism, with
  blast radius differing sharply between the eager and cooperative-sticky protocols; exceeding
  `max.poll.interval.ms` as the specific way a still-alive, still-processing consumer gets evicted
  and triggers a group-wide rebalance; Kafka's log-not-queue retention model (disk usage driven by
  retention configuration and write rate, independent of consumer speed) versus log compaction for
  changelog topics; `acks` as a named durability/latency spectrum, with `acks=1` as a
  correctness-adjacent finding on data treated as durable; and why increasing partition count on
  an existing topic breaks per-key ordering continuity rather than being a free scaling lever.
- `technology/rabbitmq.md` — promotes RabbitMQ to `deep`, completing both planned message-broker
  references. The cluster-wide memory-alarm mechanism, by which one backed-up classic queue can
  stall publishing on every unrelated queue on the same node — the single most severe,
  RabbitMQ-specific failure mode in this skill's broker coverage; why a single queue (not
  partitioned by default, unlike Kafka) becomes its own throughput ceiling once consumers stop
  being the bottleneck; exchange routing's per-binding publish-time cost, distinct from
  downstream fan-out cost; prefetch/QoS as the concrete knob behind competing-consumer
  throughput and fairness; and `consumer_timeout` closing the channel outright, rather than
  silently rebalancing the way Kafka's `max.poll.interval.ms` does.
- `databases/object-storage.md` — the last category file, closing the gap flagged since v0.1.0's
  follow-up work. Request count (not data volume) as the dominant cost dimension for an API with
  no query planner; key/prefix design as the only access structure, with unbounded listing
  followed by client-side filtering as the sharpest instance of "the workload belongs in a
  different category of store" this skill describes; full-object immutability making every
  update a complete rewrite, with no field-level operation to fall back on; multipart upload as a
  hard-limit workaround, not just a performance tool; and request/egress cost as a first-class
  dimension distinct from latency, unlike every other category this skill covers. Adds an
  `object-storage` signal (S3-compatible, GCS, Azure Blob, MinIO) at `conceptual` tier.
- `tests/test_detect_stack_regressions.py` and a `detection-regressions` CI job: automates the
  false-positive/false-negative fixture corpus specified in `docs/evaluation.md` §4 — the
  `rq`/`koa`-in-lockfile-hash and `gin`/`echo`-bare-word collisions, and the parser's
  `_strip_quotes` escaped-quote bug. Each fixture reproduces the actual collision text found
  during behavioral evaluation (not a synthetic worst case) and was verified to fail against the
  pre-fix code before being accepted as a real regression guard.
- `scripts/check_repo_invariants.py` and `.github/workflows/checks.yml`: the structural
  invariants CONTRIBUTING.md commits this project to (registry integrity, category-file
  product-neutrality, technology-file structure, priority-matrix consistency, published tier
  counts, stdlib-only detection script) are now checked automatically on every push and pull
  request, and were mutation-tested against four deliberate regressions before being trusted.
- `SKILL.md` rule 8 and an "Adjacent findings — outside performance scope" report section: a
  real security, correctness, or maintenance issue noticed while reviewing for performance now
  gets the same full write-up as a performance finding (Problem, Evidence, Recommendation,
  Trade-offs, Validation) under a `SEC-`/`COR-`/`MAINT-` ID, classified on `Kind`, the existing
  evidence-grade `Confidence` scale, and a plain-language `Risk` note — never `Severity` or
  `Priority`, and never a fabricated CVSS-style score.
- `databases/graph.md` — the first new datastore category since v0.1.0: index-free adjacency,
  traversal-depth growth, supernodes as the graph-native form of a hot key, and cartesian
  products from unconnected match patterns. Neo4j promoted from `generic` to `conceptual`;
  Amazon Neptune added at `conceptual`.
- `databases/wide-column.md` — covers both sub-models the category actually contains:
  partition-oriented (partition/clustering key design, unbounded-partition risk, consistency-
  level arithmetic) and column-oriented analytical (scan cost, sort-key pruning, batched-insert
  requirements), sharing a common LSM/merge-tree storage-mechanism section. Cassandra/ScyllaDB
  and ClickHouse promoted from `generic` to `conceptual`.
- `databases/search.md` — filter context vs. query context as the single highest-value search
  finding (a non-ranking clause scored instead of cached), why deep offset pagination is worse
  in a sharded search index than anywhere else in this skill, mapping decisions made at
  index-creation time, and aggregation cardinality as a memory-exhaustion risk distinct from
  relational `GROUP BY`. Elasticsearch/OpenSearch/Solr promoted from `generic` to `conceptual`.
- `databases/time-series.md` — series cardinality as the category's defining failure mode (the
  one modeling mistake in this skill that degrades writes, queries, and memory simultaneously),
  the tag-vs-field decision that creates or prevents it, retention/downsampling as the default
  answer to unbounded growth, and out-of-order writes as a distinctly more expensive case than
  in-order ingestion. InfluxDB promoted from `generic` to `conceptual`.
- `databases/vector.md` — the last of the five datastore category files planned for v0.1.0's
  follow-up. Approximate nearest-neighbor search as the one category in this skill whose index
  is deliberately inexact (every other category's indexes are exact-match); the
  recall/latency/memory triangle and the search-breadth parameter as its central, most
  overlooked tunable; filter-then-search vs. search-then-filter as the most common severe
  failure mode ("asked for 10 results, got 2"); and memory residency as a sharper cliff here
  than elsewhere because ANN structures are traversed close to randomly. Distance-metric
  mismatch is explicitly scoped to the "Adjacent findings" section as a correctness issue, not a
  performance one. Pinecone/Weaviate/Qdrant/Milvus/Chroma/pgvector/FAISS/LanceDB promoted from
  `generic` to `conceptual`. Coverage is now 3 deep / 31 conceptual / 4 generic.

### Fixed

- `rubrics.md`: `Informational` severity was being used, in practice, as a place to park
  out-of-scope security/maintenance findings — but `Informational` is defined as "no current or
  projected impact," a performance claim, and applying it to a real vulnerability reads as "safe
  to deprioritize." See the "Adjacent findings" addition above.
- `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json` were missing
  `metadata.description` and `author` respectively — caught by running `claude plugin validate`
  for real rather than relying on documentation alone. The full marketplace-add/install/list
  cycle was then run against the live repository and confirmed working end-to-end.

Found during behavioral evaluation against real public repositories (see `docs/evaluation.md`
§3):

- `detect_stack.py`: quoted registry match tokens containing an escaped inner quote (e.g.
  `"\"node\":"`) were never unescaped, so they never matched anything.
- `registry.yaml`: `rq`, `koa`, `gin`, and `echo` were short enough to match unrelated content
  (lockfile hashes, the word "logging", shell `echo` commands). Go framework signals now use
  their fully-qualified module path; the task-queue signal no longer matches bare `rq`.
- `registry.yaml`: the `node` signal cannot distinguish a Node.js backend from front-end
  tooling in a full-stack repo. Documented in the signal's `notes` rather than removed.

### Evaluation

Behavioral evaluation (`docs/evaluation.md` §3) now covers 5 of 6 required cases, across four
real public repositories:

- A real, merged pull request reviewed in change-scoped mode against its actual diff (§3.6).
- Real Go benchmarks executed and cited as `Confirmed`-grade evidence (§3.5).
- No repository reviewed so far has produced zero findings — reframed as a result worth keeping,
  not a failed search (§3.7).
- The independent blind pass extended from one repository to all four (§3.8–3.11), summarized in
  §3.12: an agent with no memory of this project's own findings, given only the shipped skill,
  reproduced or exceeded the manual review's primary finding on every repository, and on three of
  the four found real evidence the manual review had missed — including a hard `SyntaxError` in
  `fastapi/full-stack-fastapi-template` that a careful reading alone had not caught, confirmed by
  actually running a parser against every file rather than only reading them.

### Removed

- `CODE_OF_CONDUCT.md` — an unmodified Contributor Covenant for a project with no contributors
  yet. Its one project-specific line moved into `CONTRIBUTING.md`.

### Planned

- Examples for Node.js + MongoDB + Redis, and Go + Neo4j.

---

## [0.1.0] — 2026-08-25

Initial release. Depth-first scope: a complete methodology with narrow but honest technology
coverage, rather than broad shallow coverage.

### Added

**Methodology core**

- `SKILL.md` — doctrine, both review modes, seven-phase workflow, rubrics, finding format,
  safety rules, and reference routing.
- `rubrics.md` — expanded scoring guidance with five worked examples, including one that
  correctly produces no findings.
- `registry.yaml` — 37 detection signals mapping to reference files and support tiers; the
  single source of truth for both routing and the published support table.
- `methodology/` — discovery, workload, critical paths, bottleneck analysis, validation.
- `templates/review-report.md` — report structure with layer gating.

**Reference content**

- `principles/` — latency, throughput, concurrency and contention, resources, work and
  algorithms.
- `application/` — API surface, data access, async and blocking, serialization, connection
  pools.
- `databases/` — universal, relational, document, key-value.
- `runtimes/universal.md` — execution, parallelism, concurrency, memory, and startup taxonomy.
- `distributed/` — timeouts and deadlines, retries and backpressure, caching.
- `infrastructure/resources.md` — containers, limits, autoscaling, probes, serverless.
- `technology/` — PostgreSQL, MongoDB, Redis at `deep` tier.

**Tooling**

- `scripts/detect_stack.py` — read-only stack detection. Python 3.8+, standard library only,
  no network access. Never reads files matching secret patterns; reports their presence only.

**Documentation**

- README with an honest support-tier table generated from the registry.
- `docs/installation.md`, `docs/architecture.md`, `docs/extending.md`,
  `docs/supported-technologies.md`, `docs/evaluation.md`.
- `docs/examples/fastapi-postgres.md` — a worked review, deliberately placed outside the
  loadable reference path.
- CONTRIBUTING with binding authoring rules and review gates.

### Design decisions worth recording

- **Two scored axes, derived priority.** Severity and an evidence-graded confidence are
  scored; priority comes from a published matrix. Earlier drafts of the specification carried
  four overlapping taxonomies with no rubric, which makes rankings irreproducible and drifts
  every finding toward "High".
- **Zero findings is a valid result.** Stated explicitly in `SKILL.md`, because completion
  pressure otherwise manufactures findings — which violates the project's own anti-cargo-cult
  rule.
- **Workload interview is bounded and non-blocking.** At most seven questions, asked once. An
  unanswered interview caps workload-dependent confidence at `Medium` rather than stalling the
  review.
- **Observability is inventoried in Phase 1, not last.** Available evidence sets the ceiling on
  achievable confidence for the entire review.
- **Examples live outside `skills/`.** Few-shot content leaks; an example containing a
  fabricated latency figure risks that figure appearing in a real report.
- **Technology files carry only non-derivable content.** Without this rule, N engine files
  become N checklists.
- **Support tiers are published.** `deep` / `conceptual` / `generic`, generated from the
  registry, so documented support cannot drift from actual content.

### Known limitations

- Only three engines at `deep` tier; graph, wide-column, search, time-series, and vector
  categories have no category file yet and degrade to universal reasoning.
- Behavioral evaluation against public repositories is specified but not yet executed.
- `detect_stack.py` reads a deliberately small YAML subset; extending `registry.yaml` beyond
  that subset requires extending the reader.

[Unreleased]: https://github.com/Sanoy24/backend-performance-review/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/Sanoy24/backend-performance-review/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Sanoy24/backend-performance-review/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Sanoy24/backend-performance-review/releases/tag/v0.1.0
