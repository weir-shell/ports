# FINDINGS — porting dbt (F#) to weir, Stage 1: the read-only plan spine

Scope: dbt's Plan/Range/Profile/Selector/ProjectMetadata model
(types.fsx); git-diff change detection (diff between refs → changed dirs
`Map<dir, files>`; `allDirs`; commit-message change-key scraping via
`ParseCommitMessage`); the discovery pipeline (`findParentProjectPath`
ancestor walk-up + `findRequiredProjects` leaf-expand/exclude/ignore/
required filters + `ProjectMetadata` construction + sort); the `DbtEnv`
config (DBT_MODE Diff|All, DBT_PROFILE, base/current commit); and ONE
concrete selector — the dotnet `*.*sproj` generic. Stubbed-with-teach:
bicep/kustomize/node selectors, the dotnet dependency-graph leaf
expansion, CI last-success-sha, deploy-spec/output, and snapshot.
Replaced (not ported): the `plan {}`/`profile {}`/`selector {}`
computation-expression DSL.

Everything `weir check`s clean (zero warnings) on `weir
0.0.0-dev+27eba9d` (post-v0.0.47). The harness runs 14 filesystem/
exit-code asserts over a self-built fixture git repo in Diff, All, and
empty-diff modes, all green. **Oracle status: the REAL dbt RAN** — `fsy
run` restores paket in-process (sidestepping the read-only `~/.fsharp`
that blocks `fsy install-fsx-extensions`), so `test/oracle.weir` drives
the actual `Plan.evaluate` and the weir port over the SAME fixture and
diffs their reports: **byte-identical MATCH in both modes.**

Verdict up front: **go**. The model, the change-detection, the ancestor
walk-up, and the discovery pipeline all port cleanly and read at least as
well as the F#. The one real architectural collision — dbt's `plan`
value vs weir's `plan` keyword — is a naming problem, not a semantic
one, and disambiguates cleanly. The genuine loss is the CE-DSL sugar,
which becomes plain records (net: more honest, less terse). The concrete
gaps are small and named below (headline: no glob-exclude combinator; no
`[<Default>]` on `Env.load` enum fields).

---

## (a) What ported cleanly and read at least as WELL as the F#

### 1. The model is a straight record/union transcription

types.fsx's `Plan`/`Range`/`Profile`/`ProjectMetadata`/`Selector`/
`PlanOutput`/`ChangeSetRange`/`DiffResult` map 1:1 to weir records, and
the two behaviour-carrying unions (`BaseCommitStrategy`, `Mode`) to weir
unions. The F#'s `static member Default` values are gone — weir has no
static members, and the defaults live at the one construction site
(bin/dbt.weir) as an ordinary record literal, which is where a reader
looks anyway.

### 2. Records with FUNCTION FIELDS port verbatim — the pleasant surprise

`Selector` carries four function fields —
`isRequired: string -> bool`, `isIgnored: string -> bool`,
`projectId: ProjectMetadata -> string`,
`expandLeafs: LeafContext -> seq<string>` (types.fsx:60-63). weir's
function-type-in-a-field law ([D:function-types]) accepts every one, and
`Dotnet.generic` constructs them as plain lambdas
(`isIgnored = isTest`, `expandLeafs = fun ctx -> [ctx.projectPath]`). The
only consequence weir's laws impose: a function-bearing record cannot be
`show`n/`to json`'d/compared — so the port keeps **data** (`ProjectMetadata`,
serialisable, sortable) and **behaviour** (`Selector`) as separate types,
which dbt already does. No friction; the split was already right.

### 3. The ancestor walk-up IS `Graph.reach` (the third port to find this)

dbt's `findParentProjectPath` (plan.fsx:31-55) is a hand-written
`let rec findParentProj` climbing `Directory.GetParent` until a dir
holds a matching project file or it hits `rootDir`. In weir the parent
chain is `Graph.reach (fun d -> d) parentOf startDir` (a linear chain,
breadth-first = nearest-first), then `Seq.tryPick` the first ancestor
with matches (discover.weir `ancestors`/`findParentProjects`). No
recursion, cycle-safe by construction — the same "a graph builtin keeps
eating hand-rolled walkers" the asdf and ring ports reported. The
harness's deep-change case (a file under `a/deep/sub` with no project of
its own resolving to `a/x.csproj`) exercises exactly this and matches the
oracle.

### 4. The discovery pipeline is one Seq pipeline

`findRequiredProjects` (plan.fsx:57-140) — a 6-stage F# pipeline
(walk-up → distinct → expand leafs → exclude filter → ignore filter →
warn-and-drop not-required → metadata map → sort) — is a single weir
`|>` chain (discover.weir:findRequiredProjects). `Seq.collect`,
`Seq.distinct`, `Seq.where`, `Seq.map`, `Seq.sortBy` line up with dbt's
`Seq.collect`/`Seq.distinct`/`Seq.filter`/`Seq.map`/`Seq.sortBy`
one-for-one. The warn-on-not-required side effect (plan.fsx:108-116) is a
`Seq.iter` over the complement, unchanged in intent.

### 5. `from xml` beats XPath for the dotnet selector

dbt's `DotnetProject.hasProperty` (project.fsx:11-16) builds an
`XPathDocument` and runs `/Project/PropertyGroup[*]/{prop}[text()='true']`.
The weir port declares `type Project = { [<Elem "PropertyGroup">] groups:
seq<PropertyGroup> }` and reads `File.read p |> from xml Project`, then
`Seq.exists (fun g -> g.IsTestProject == Some "true")`. Verified against
the fixture's real `b/y.csproj` — `isTest` returns true, `a/x.csproj`
false. The csproj IS the typed boundary; no XPath string, no navigator.

### 6. `Env.load` for `DbtEnv`

dbt's `DbtEnv` (plan.fsx:146-155) is a `readEnv<DbtEnv>` record with
`[<Env.Default>]` attributes. weir's `Env.load DbtEnv` fills the same
record; `[<Default "default">]` on `DBT_PROFILE` and Option fields
reading absent-as-None both work. (The enum-default wrinkle is (c)#2.)

### 7. Honest line count

Ported surface — dbt F#: types.fsx 119 + plan.fsx 277 + git-diff.fsx 103
+ dotnet/project.fsx 59 = 558 lines of MODEL+PIPELINE, **plus** the
411-line CE-DSL builder that the port does not reproduce at all. weir
port: types 105 + gitdiff 112 + discover 124 + dotnet 73 + plan 124 =
538 lines, with NO builder equivalent needed. So the port is ~40% of the
F# by dropping the DSL machinery outright — the config is just a value.

---

## (b) What FORCED a redesign, and the weir answer

### 1. The `plan` NAME COLLISION — dbt's value vs weir's keyword

dbt's headline is a `Plan` *value* evaluated by `Plan.evaluate`:

```fsharp
plan { range { ... }; profile { selector { pattern "*.fsx" } } }
    |> Plan.evaluate
```

weir has a `plan` *keyword* — the dry-run mutation-capture head
([D:plan-apply]): `plan` + a block yields a `Plan` value whose FS/HTTP
mutations were captured instead of performed. **These are unrelated
concepts sharing a name.** They disambiguate cleanly because they never
occupy the same slot: weir's `plan` is a statement head (lowercase
keyword), dbt's is a data type. The port names the config value
`BuildPlan` (types.weir) and keeps the evaluator as `Plan.evaluate` —
but `Plan` there is a MODULE name (lib/plan.weir), not weir's keyword,
so the two never clash at the source level. One real consequence: a
script importing the module cannot alias it `as Plan` (weir refuses —
"the name 'Plan' is already a module in scope"; the module self-declares
`Plan`), so bin/dbt.weir imports it `as Dbt`. That is the whole cost.

**Could weir's own `plan` MODEL dbt's evaluate?** No, and the reason is
instructive. weir's `plan` captures *weir-native mutations* of a block
into an inspectable, diffable, applyable value — it is dry-run-a-write.
dbt's `evaluate` READS git and the filesystem and RETURNS a report
(required projects, change keys); it performs no mutation to capture. If
anything, dbt's evaluate is closer to a `readonly` block (ambient reads,
no external mutation) than to `plan`. So the collision is purely lexical:
same four letters, opposite verbs (capture-a-write vs compute-from-reads).
This is the most interesting finding in the port and it cost nothing to
resolve — but a reader coming from weir's `plan` keyword will absolutely
be surprised, which is worth the paragraph.

### 2. The CE-DSL → plain records — the biggest STRUCTURAL redesign

dbt's `plan {}`/`profile {}`/`selector {}` builders (plan.builder.fsx,
411 lines) are F# computation expressions with `[<CustomOperation>]`
members (`pattern`, `exclude`, `required_when`, `extend`, …), facet
lists, reverse-order accumulation, and an `extend`/merge protocol
(`flattenSelector`, `makeSelector`, `makeProfile`). **weir has NO
computation expressions**, so none of this ports. The same config is a
plain nested record literal:

```weir
let profile = T.Profile {
    id = "default"
    includeRootDir = false
    changeKeyRegex = Some @"(CHANGE-KEY-[a-z0-9]+)"
    selector = Dotnet.generic
}
let buildPlan = T.BuildPlan { profiles = Map.ofPairs [("default", profile)]; range = None }
```

**What was lost:** (i) the `extend`/merge sugar — a selector inheriting a
base and appending patterns/excludes (test-plan.fsx's
`extend baseSelector` + extra `pattern`). In weir that is ordinary
record copy-and-update: `{ Dotnet.generic with patterns = Seq.append
Dotnet.generic.patterns ["*.toml"] }` — MORE explicit, and the
"excludes merge in reverse order" quirk (a CE accumulation artifact, per
test-plan.fsx) simply doesn't arise. (ii) The `from_ref`/`to_ref`
overloads taking string-or-Option — collapsed to one `Range { fromRef =
Some "..."; toRef = None }`. (iii) The multi-`pattern` repetition — now
one `patterns = ["*.a"; "*.b"]` list.

**Reads better or worse?** Better for a reader, slightly worse for the
author of a large config. The CE hid the fact that a plan is *just a
value*; the record makes it obvious, composes with `{ with }`, and needs
no builder to learn. The 411-line builder becoming zero lines is the
headline. The one genuine ergonomic loss is `extend`'s implicit
id-inheritance and list-append — in weir you spell the append yourself.
For a Stage-2 with many selectors, a small `Selector.extend base
overrides` helper function (plain, not a CE) would restore the terseness
with none of the facet-list machinery.

### 3. `Env.load` enum fields reject `[<Default>]`

dbt writes `[<Env.Default("diff")>] DBT_MODE: Mode` (plan.fsx:147-148).
weir refuses `[<Default>]` on an enum-typed `Env.load` field ("attribute
literals are string/int/bool") — the enum resting point spells
`Option<Mode>` + `Option.defaultValue`. So `DbtEnv.DBT_MODE` is
`Option<Mode>` and a one-line `modeOf env = env.DBT_MODE |>
Option.defaultValue T.Diff` supplies the "diff" default. Minor, teachable,
one helper — but a real divergence from dbt's attribute (and see (c)#2).

---

## (c) MISSING or AWKWARD — the concrete gap list

> Closed since: 3 and 4 (an imported type is `T.Mode` in any type position,
> and a pattern takes the qualified case too), 5 (`Path.relativeTo`), 7 for
> the Some case (`Seq.equal`). 1 stands in part: include patterns that are
> data go through `Path.globPattern`, but there is still no exclude or match
> primitive. 2 and 6 stand.

1. **No glob-EXCLUDE combinator.** dbt uses
   `Microsoft.Extensions.FileSystemGlobbing.Matcher` with
   `AddInclude`/`AddExcludePatterns` and a `**/*.*` + excludes matcher
   (plan.fsx:70-73, 104). weir has `Path.glob` (include-only:
   within-segment `*`, cross-segment `**`, `?`, `[abc]`) but **no exclude
   side and no matcher object that combines include+exclude**. Hand-rolled
   in discover.weir as `isExcluded excludes path = excludes |> Seq.exists
   (fun e -> path |> Str.contains e)` — a substring containment, which
   matches dbt's relative-path-fragment excludes in practice but is NOT
   glob-accurate (a `*.g.cs` exclude pattern would not work). Wanted:
   `Path.glob` with an exclude arg, or a `Glob.match`/`Glob.matcher`
   primitive taking include+exclude pattern sets. This is the headline
   gap for this domain — dbt's whole selection story is glob include/
   exclude.

2. **`[<Default>]` refused on `Env.load` enum fields** (see (b)#3).
   dbt's `[<Env.Default("diff")>] DBT_MODE: Mode` (plan.fsx:147) has no
   weir spelling; the field must be `Option<Mode>` + a code default.

3. **Imported union CONSTRUCTORS need the `T.` qualifier; PATTERNS
   don't.** In lib/plan.weir, constructing `T.MergeBase`/`T.Override`/
   `T.Parent`/`T.Diff` needs the import qualifier (a bare `Diff` errors
   "'Diff' is module-qualified; use 'T.Diff'"), but MATCHING them
   (`match mode with | Diff -> …`) resolves bare against the scrutinee
   type. Correct per [D:ambiguous-ctor]/the pattern rules, but the
   asymmetry is a small papercut when a union straddles a module
   boundary — you write `T.Diff` to build and `Diff` to match, in
   adjacent lines.

4. **Signatures and record-field types name imported types BARE, not
   qualified.** `let resolveBaseRefs : string -> BaseStrategy -> …` and
   `DBT_MODE: Mode` — writing `T.BaseStrategy`/`T.Mode` in a signature or
   field-type position is a parse error ("a signature names types bare").
   Fine once learned, but it sits oddly beside (c)#3: the SAME imported
   name is bare in a type position and qualified in a value position.
   (This is the module-signature face of asdf/ring's typed-scrutinee
   law.)

5. **No `Path.GetRelativePath`.** dbt computes `relativePath`/
   `relativeDir` via `Path.GetRelativePath(cwd, ...)` (plan.fsx:121-130).
   The port sidesteps it: git already yields repo-root-relative paths and
   the evaluator runs at repo root, so `relativePath == path` and every
   field derives lexically from `Path.dir`/`Path.fileName`/`Path.stem`.
   Worked here, but a discovery root ≠ cwd (dbt's `discoveryRoot`
   selector option) would need real relative-path arithmetic weir does
   not offer. Wanted: `Path.relativeTo base path`.

6. **`Str`-split on a CHAR SET is `Str.rsplit` + a regex class.** dbt's
   projectId default does `relativeDir.Split(['.';'_'])` (plan.fsx:136).
   weir has no `Str.split`-on-many-chars; the port uses `Str.rsplit
   @"[._]"` + `Str.join "-"`, which is fine (and arguably clearer) — noting
   it only because the F# `.Split(charArray)` is a one-liner with no
   direct weir twin.

7. **`==` still undefined for `Option<seq<_>>`** (the recurring seq-eq
   gap, now inside Option). Asserting `changeKeys == None` failed
   ("'==' is not defined for Option<seq<string>>"); the harness matches
   `| None -> true | Some _ -> false` instead. `Seq.equal` covers the
   Some case; there is no `Option.equalBy`. Fourth sighting of the
   seq-equality family across these ports.

Fidelity notes for the dbt author (F# behaviours the typed port
surfaced, not weir gaps): (i) the change-key scrape yields only the
FIRST regex match PER LINE — `ParseCommitMessage` (git.fsx:130-136) maps
`ParseRegex` over `--pretty=%B` lines and `ParseRegex` returns one
match's groups, so a commit body `[CHANGE-KEY-feat1] and
[CHANGE-KEY-feat2]` on one line contributes only `feat1` (confirmed
against the real dbt: the oracle emitted exactly `CHANGE-KEY-feat1`).
That is easy to read as "all keys in the message" and is not. (ii) The
base commit is EXCLUSIVE in the `base..current` log range, so a key in
the base commit itself is never scraped — also confirmed against the
oracle.

---

## (d) Stage-2 estimate

- **Glob include/exclude** — the (c)#1 gap is the real Stage-2 gate for
  the other selectors: bicep/node are pure glob (`*.bicep`,
  `package.json`) and would work TODAY with `Path.glob`, but any selector
  needing excludes (dbt's `exclude "subdir"`) wants the real matcher.
  Either land a weir `Glob` primitive or accept substring-exclude with a
  stated non-claim. ~0.5 day to port bicep+node selectors on the current
  `Path.glob`; the exclude-accuracy gap is a weir change, not a port one.

- **dotnet dependency-graph leaf expansion** (solution.fsx,
  `makeDependencyTree`/`findLeafDependants`/`findAllLeafDependants`) —
  the `expandLeafs` Stage-1 stub is identity. Real expansion needs
  `.sln`/`.slnx` parsing (dbt uses Ionide.ProjInfo) + a `ProjectReference`
  graph walk. weir has NO sln parser (`.slnx` is XML — `from xml`
  reaches it; classic `.sln` is a bespoke text format — an owned parser,
  the yaml-subset playbook). The graph walk itself is `Graph.reach` over
  ProjectReferences (csproj via `from xml`, already proven). ~1.5–2 days,
  most of it the `.sln` parser; `.slnx`-only would be ~1 day.

- **CI last-success-sha** (github/tekton) — resolves a base commit from a
  provider API. `Http.fetch`/`Http.send` + `from json` is the exact
  shape; the Tekton path shells `kubectl`/CRD reads. ~1 day each given
  credentials.

- **snapshot write/validate** (snapshot.fsx) — PlanOutput is already
  `to json`-able (function-free by design), so write is `out |> to json
  |> File.write`, validate is read+`Seq.equal`/record compare. The one
  wrinkle is the seq-eq gap (c)#7 for the compare. ~0.5 day.

- **The `extend`/merge DSL ergonomics** — if a Stage-2 config grows many
  selectors, a plain `Selector.extend` helper (not a CE) restores dbt's
  terseness. ~0.25 day.

Total Stage 2: **~4–6 dev-days**, gated on the glob-exclude decision and
the `.sln` parser. Highest-leverage weir changes for this domain, in
order: (1) glob include/exclude (or a `Glob` matcher), (2) `[<Default>]`
on `Env.load` enum fields, (3) `Path.relativeTo`.

---

## Oracle status (stated plainly)

**The real dbt ran.** `fsy install-fsx-extensions` is blocked
(`~/.fsharp` is read-only in this container), but `fsy run <script.fsx>`
restores paket IN-PROCESS and executes — so the actual `Plan.evaluate`
runs. `fsx/oracle.fsx` (a driver dropped in the writable dbt-src tree)
evaluates the same dotnet plan the port ships; `test/oracle.weir` builds
one fixture repo, runs BOTH the real dbt and the weir port over it in
Diff and All modes, and `diff`s the reports. Result: **byte-identical in
both modes** (required projects `a` + `c/nested`, key `CHANGE-KEY-feat1`,
dirs `a` + `c/nested` in Diff; same projects and no keys/dirs in All;
test project `b` excluded in both). This is a true cross-check against
the F# implementation, not source-reasoning.

## Harness

`test/harness.weir` — a self-contained weir test: it builds a temp git
repo (`a/x.csproj`, `b/y.csproj` (test project), `c/nested/z.fsproj`, a
deep `a/deep/sub/n.cs` change with no project of its own), commits a
baseline and a feature change, then runs `Plan.evaluate` in Diff, All,
and empty-diff modes and asserts (14 asserts, `fail` → exit 1):
required-project ids, kinds, test-project exclusion, the walk-up
(deep change → project `a`), change keys (first-match-per-line),
changed dirs, the change-set range, and the None-shaped All/empty
outputs. All green.
[This is the exact text to append to /output/dbt-weir/FINDINGS.md once write access is restored.]

---

# STAGE 2 — the non-Glob slices (bicep, node, slnx, extend, snapshot, CI)

Scope delivered: the bicep selector (incl. its dependency-tree leaf walk),
the node selector, a weir-native slnx solution selector (the maintainer's
slnx-only choice, NOT dbt's .sln), the Selector.extend merge helper,
snapshot write/validate, and the github + tekton CI integrations
(last-success-sha pure logic + Http shaping, deploy-spec, output).
Deferred (post-Glob): the kustomize selector and any exclude-accurate
selector — they need the unshipped Glob include/exclude member. Everything
below weir checks clean on weir 0.0.0-dev+27eba9d.

## Per-slice: what ported, test + oracle status

### bicep (lib/bicep.weir) — ported FULLY, incl. the dependency graph
Include side is pure glob (*.bicep/*.bicepparam), so no Glob-exclude needed.
dbt's three compiled import Regexes become Str.rmatchAll over the same raw
patterns (deterministic, no hand-rolled parser). The makeDependencyTree/
findLeafDependants leaf walk — dbt's hand-written visited-Set recursion — is
Graph.reach over the reverse dependency graph (referenced-file -> referrers),
the same builtin-eats-the-walker win Stage-1 found for the ancestor chain.
required = is-.bicepparam (only param files are deployable leaves). Test:
harness2 asserts the param is a required leaf and the bare module is not,
that parseImports resolves the using ref, and a standalone probe proves the
reverse-graph walk reaches env/prod.bicepparam from a changed mod/net.bicep.
Oracle: structural (the real dbt bicep selector uses the CE-DSL and a
Directory.GetCurrentDirectory tree the oracle driver does not wire; the port
matches project.fsx line-for-line but was not run through fsy).

### node (lib/node.weir) — ported cleanly, trivially
dbt's simplest selector: one pattern package.json, all defaults. A plain
glob-discovery selector, include-only. Test: harness2 asserts package.json
is discovered with kind node. Oracle: structural.

### slnx (lib/slnx.weir) — weir-native, NO dbt equivalent
The maintainer's choice: read the NEW XML .slnx via from xml, not dbt's
bespoke .sln text parser (solution.fsx, skipped). <Solution> holds
<Project Path="..."/> elements, optionally nested in <Folder>s;
[<Attr "Path">] + [<Elem "Project">]/[<Elem "Folder">] map them, and the
default xmlns is stripped so field names stay plain. A changed .slnx expands
(leaf) to its member csprojs. Test: harness2 asserts projectsOf enumerates
both projects (top-level + folder-nested) and the selector expands a changed
.slnx to sln/A/A.csproj + sln/B/B.csproj. Oracle: STRUCTURAL ONLY, and this
is an honest gap — dbt is .sln, so there is no dbt output to diff against.
from xml on .slnx worked first-try, exactly as .csproj did in Stage 1.

### Selector.extend (lib/selector.weir) — the CE-extend replacement
A plain merge FUNCTION, not a computation expression (Stage-1 (d)):
extend base overrides where an OverrideSpec carries Option-of-each field;
patterns/excludes APPEND (base first, then added — dbt's list accumulation),
scalars/functions override when Some. The "excludes merge in reverse order"
CE artifact does not arise. Test: harness2 extends the node selector with an
id override + extra pattern and asserts append order + inherited function
fields survive. Oracle: n/a.

### snapshot (lib/snapshot.weir) — ported cleanly
PlanOutput is function-free -> to json-able. dbt's toRecord (sort base
commits, sort each dir's files, sort projects by relativePath) ports 1:1.
The comparison sidesteps the seq-equality gap (Stage-1 (c)#7) by
canonical-JSON string equality: both sides go through to json with
pre-sorted seqs and declaration-order fields, so equal snapshots are
byte-identical text — and the snapshot IS text on disk. validate returns
Match|Mismatch|Missing (a union, cleaner than dbt's mid-function exit 1);
apply keeps dbt's Write-logs / Validate-fails behaviour. Test: harness2 does
write -> validate-match -> mutate-a-snapshotted-field -> mismatch ->
missing-file. Fidelity find: changeKeys is NOT in dbt's SnapshotRecord, so
mutating it does NOT trip validate (the first test draft mutated it and
wrongly expected mismatch — corrected to mutate changedDirs). Oracle:
structural.

### CI github (lib/ci_github.weir) + tekton (lib/ci_tekton.weir)
The best language stress-test, as predicted. Three surfaces each:
- last-success-sha — the PURE selection logic (pickSuccessful: highest green
  run for github, most-recent successful result for tekton) is oracle'd
  STRUCTURALLY over in-memory fixtures, as dbt's internal logic is
  unit-testable. The LIVE path — typed Http.send requests, Bearer/token
  secretHeaders, from json responses, tekton's insecure toggle and
  Http.withQuery percent-encoding — is weir check-proven but NOT run (no
  token, no host, no network). Honest split: logic = structural-tested,
  API-shaping = check-proven.
- deploy-spec — pure PlanOutput -> UpdateSpec from a typed env with
  [<Default>]s; new_tag is the 7-char short SHA. Data-in/JSON-out; harness
  asserts fields + serialisation.
- output — github appends key=value to $GITHUB_OUTPUT (File.append, refusing
  a =-bearing key); tekton writes a result file ($RESULT_<name> or
  ./<name>.txt).
Tests: harness2 (github) + harness2-tekton (tekton), all green. Oracle:
structural for logic + deploy-spec; the env-driven entrypoints hit real
providers dbt also cannot reach offline.

## NEW gaps hit in Stage 2

> Closed since: 1 (two imports declaring one type name are `Gh.RunDiscovery`
> and `Tek.RunDiscovery`; the github and tekton harnesses are one file again),
> 2 (a bare lambda in a record field takes a statement body), 3 (the skill
> lists `Seq.freeze`). 4 and 5 stand.

1. Cross-module same-name TYPES cannot coexist in one import set. Importing
   BOTH ci_github and ci_tekton fails: each declares RunDiscovery, BuildEnv,
   Skipped/HeadSha... and weir reports "import 'Tek' declares a type
   'RunDiscovery' that is already declared here; rename one (cross-module
   same-name types are not yet distinguishable)". Real dbt use imports ONE
   provider, so the harness splits into harness2.weir (github) +
   harness2-tekton.weir (tekton) — faithful, not a workaround. But two
   ported modules with parallel shapes cannot be composed in one script. The
   collision is only at the bare TYPE name (values are already qualified
   Gh./Tek.). This is the headline new gap.

2. A multi-line lambda in a record-literal field does not close cleanly.
   expandLeafs = fun ctx -> <multi-line pipeline> inside a Selector {...}
   literal gives an assembly/offside error ("this line sits left of the
   lambda '(' opened at..."). Fix: name the lambda as a module-level let and
   reference it (bicep/slnx/snapshot all do this). Clean once learned.

3. Seq.force was RENAMED to Seq.freeze post-skill ("renamed 'Seq.freeze' —
   the result is a frozen snapshot"). Version drift, not a gap; noted because
   the skill file still lists force. Stage-1 already uses freeze.

4. A .slnx has NO dbt oracle (restated): dbt reads .sln, so the slnx selector
   is verified only structurally against a self-built .slnx fixture.

5. CI version is int, dbt's is int64. GITHUB_RUN_ID/DBT_RUN_VERSION are int64
   in dbt; the port types them int (no int64 in the skill surface). Covers
   the realistic range; >2^31 would overflow — a stated non-claim.

## How the port read vs the F#

The bicep dependency graph is the standout: dbt's let rec walk (visited: Set)
becomes one Graph.reach call — the fourth port to watch a graph builtin eat a
hand-rolled visited-set walker, and the reverse-graph framing (dep ->
referrers) reads more honestly than the forward recursion. from xml on .slnx
is the Stage-1 csproj win again, verbatim. The CI logic functions port
near-1:1 because they were already pure functions over data (dbt's internal
logic taking runs/jobs thunks) — weir just makes the purity the shape. The
genuine friction was structural, not semantic: the same-name-type collision
(gap 1) and the record-field lambda (gap 2), both mechanical. The CE-DSL is
still gone and still not missed; Selector.extend restores dbt's extend
terseness as a plain function, which reads better than the facet-list builder
it replaces.

## Deferred (post-Glob) — a second pass lands these once Glob ships

- kustomize selector (fsx/kustomize/project.fsx) — reads kustomization.yaml
  (resources/components/generators/transformers) via from yaml, builds a
  dependency tree, walks leaf dependants. The YAML read + Graph.reach walk
  are both available TODAY, BUT kustomize discovery leans on directory-tree
  globbing with the FileSystemGlobbing Matcher and its selector's real value
  is exclude-accurate discovery — held for the Glob include/exclude member
  per the DEFER instruction rather than shipped with a substring-exclude
  non-claim.
- any exclude-accurate selector — Stage-1 (c)#1 stands: excludes are still
  hand-rolled substring containment, not glob-accurate. bicep/node/slnx are
  include-only so don't need it; anything with a real exclude waits for Glob.

## Stage-2 oracle status (stated plainly)

Stage 1's byte-identical fsy-vs-weir cross-check covered the dotnet plan
spine. Stage 2 is structural: the ported logic matches the dbt .fsx source
function-for-function, and every slice is exercised by a green weir harness
over a self-built fixture — but the new slices were NOT re-run through fsy
against a dbt oracle. Two reasons: (a) the selectors live in dbt's CE-DSL,
which the Stage-1 oracle driver does not wire (it drives only the dotnet
plan), so a bicep/node oracle needs a new driver; (b) slnx has no dbt
equivalent, and the CI entrypoints hit providers unreachable offline. The
PURE cores (CI logic, snapshot toRecord, bicep graph, slnx enumeration) are
the parts a dbt oracle would test, and those are the parts the harness tests
structurally. Wiring a bicep/node/snapshot oracle driver is a ~0.5-day
Stage-2.5 follow-up.

## Stage-2 harness

test/harness2.weir — builds a temp git monorepo (bicep module+param, a
package.json, a .slnx naming two csprojs one folder-nested), runs the
bicep/node/slnx selectors through Discover.findRequiredProjects, tests
Selector.extend, and does the snapshot write/validate round-trip and the
github CI logic + deploy-spec. test/harness2-tekton.weir — the tekton CI
logic + filter + deploy-spec (separate file per gap 1). Both green; every
assert is exit-code (fail -> exit 1).
═══════════════════════════════════════════════════════════════════════════
STAGE 2.5 — .sln parsing, the solution dependency graph, and the
snapshot-validation harness against the real arquidevio/test-dbt fixture
═══════════════════════════════════════════════════════════════════════════

Scope delivered: a weir-native classic `.sln` parser (lib/sln.weir), the
solution ProjectReference dependency graph + reverse-reachability leaf walk
(Solution.makeDependencyTree / findLeafDependants / findAllLeafDependants),
the dotnet `default` selector wired to that graph (required_when
isPublishable + leaf-dependant expansion, mirroring test-dbt/plan.fsx), and a
full snapshot-validation harness that runs the PORT against ALL 121 of dbt's
golden snapshots in the fixture repo.

HEADLINE RESULT: **121/121 golden snapshots pass** — bicep 33/33, default
88/88. This is the first REAL cross-check of the port against dbt's own
recorded output (Stage-1 was an fsy oracle over a synthetic fixture; Stage-2
was structural). Every `.weir` checks clean, zero warnings, on weir
0.0.0-dev+27eba9d.

───────────────────────────────────────────────────────────────────────────
THE FOUR PIECES
───────────────────────────────────────────────────────────────────────────

1. lib/sln.weir — the `.sln` parser (STATUS: done, snapshot-validated)

   Modelled on dotnet/solution.fsx. dbt uses Ionide.ProjInfo's tryParseSln
   for the bespoke `.sln` text format; the port owns the parse with a
   deterministic regex over each line (the yaml-subset playbook — never
   hand-write a parser, read the format's own grammar):

     File.read sln
     |> Seq.collect (Str.rmatchAll @"Project\(""\{[^}]+\}""\) = ""([^""]+)"",
                                   ""([^""]+)"", ""\{([^}]+)\}""")
     -> (name, path, guid) per project row

   `\`→`/` normalised, joined against the .sln's dir, Path.normalize'd, and
   filtered to `.csproj`/`.fsproj` — which drops the 5 solution-FOLDER rows
   (their path is a bare folder name with no extension), keeping exactly the
   3 real projects. Verified against the fixture's Arquidev.Test.sln:
   prime, orange, stone, repo-relative. The Global/config tail never matches
   the Project(...) line pattern, so no explicit "stop at Global" is needed.

2. The solution dependency graph (STATUS: done, snapshot-validated)

   Solution.makeDependencyTree ports 1:1: for each project, read its
   `<ProjectReference Include="…"/>` targets via `from xml` (the Stage-1
   csproj win, verbatim — a typed XML boundary, no XPath string), emit
   (referenced -> referrer) pairs, group by referenced. So the graph is the
   REVERSE dependency graph, keyed by the depended-upon project.

   findLeafDependants IS `Graph.reach` over that reverse graph — the FIFTH
   port to watch a graph builtin eat a hand-rolled visited-Set recursion.
   dbt's recursion is:
       find proj: if tree.ContainsKey(proj) && not (isLeaf proj)
                  then recurse into referrers else yield proj
   The weir shape: Graph.reach where a LEAF node exposes NO neighbours (the
   walk halts there), then `Seq.where isLeaf`. A non-leaf dead-end is reached
   but filtered out — and it would be dropped downstream by isRequired
   regardless (required == isLeaf here), so the leaf-only filter is exactly
   faithful to dbt's `proj :: sofar` yield. findAllLeafDependants is the same
   with leaves keeping their neighbours (walk continues past every leaf) —
   the nuget selector's variant. Verified on the real graph:
       stone (not publishable, referenced by prime+orange)
         -> {prime, orange}   (2 leaf dependants)
       prime (publishable, a leaf)  -> {prime}   (itself only)
   Matches the golden snapshots' required-project sets bit for bit, incl. a
   9-required multi-hop bicep chain.

3. The dotnet `default` selector + isPublishable (STATUS: done, validated)

   isPublishable/isPackable/isTest were already ported in Stage 1 (from xml
   over PropertyGroup, present-or-absent Option<string> == "true"). Stage-2.5
   adds the leaf expansion and the `default` selector:

     Dotnet.expandWith walk isLeaf ctx =
       let tree = Sln.makeDependencyTree (Sln.findInDir ".")
       walk tree isLeaf ctx.projectPath

     Dotnet.default = { id="dotnet"; patterns=["*.*sproj"];
                        isRequired = isPublishable; isIgnored = isTest;
                        expandLeafs = expandWith findLeafDependants isPublishable }

   This mirrors test-dbt/plan.fsx's default profile (`required_when
   DotnetProject.isPublishable; extend selector.defaults.dotnet.generic`).
   `image` = `default` (same shape); `nuget` uses findAllLeafDependants +
   isPackable (ported for completeness; 0 snapshots to validate it).

   THE ONE NON-OBVIOUS SEMANTIC dbt encodes: the generic selector's
   expand_leafs uses `ctx.selector.isRequired` as the LEAF test, so an
   `extend`-ing selector's `required_when` reaches back into the expansion.
   weir's LeafContext carries no selector (unlike dbt's), so the port THREADS
   the leaf predicate explicitly — `expandWith walk isLeaf` — and pins it to
   isPublishable at the `default` selector. Cleaner and more honest than the
   implicit selector-in-context back-reference.

4. The snapshot-validation harness (STATUS: done — 121/121)

   test/snapshots.weir. For every
   `.dbt-<profile>-<base>-<cur>.snapshot.json` in the fixture's
   dbt-snapshots/:
     - profile from the FILENAME (default | bicep);
     - base/cur commit from the golden JSON (baseCommits[0] / currentCommit);
     - run bin/plan-eval.weir in Diff mode (DBT_MODE=diff + the three DBT_*
       vars via an Env.ofPairs overlay sigil, cwd = the fixture) capturing
       its one-line snapshot JSON;
     - canonicalise the golden through the SAME `from json SnapshotRecord |>
       to json` path (identical field order + key/seq sorting), so equal
       snapshots are byte-identical text — the comparison currency the
       snapshot module already uses on disk;
     - string-compare; tally per profile; fail on any divergence.

   bin/plan-eval.weir is the plan definition that mirrors test-dbt/plan.fsx's
   `default` + `bicep` profiles (nuget SKIPPED — 0 snapshots). It projects
   PlanOutput -> Snapshot.toRecord -> `to json`, which is byte-exact the
   on-disk snapshot shape dbt writes.

   Result:  bicep: 33/33   default: 88/88   TOTAL: 121/121   (deterministic
   across repeated runs; ~6.5s for the 121-subprocess sweep).

───────────────────────────────────────────────────────────────────────────
DIVERGENCES FOUND AND FIXED (each a real finding, none papered over)
───────────────────────────────────────────────────────────────────────────

D1. currentCommit is stored VERBATIM, base is rev-parsed. (fidelity, not a
    bug — informs the harness.) git-diff.fsx dirsFromDiff sets
    `currentCommit = toRef` UNCHANGED (rev-parse HEAD only when toRef=None),
    while the base goes through resolveBaseRefs -> `git rev-parse` -> full
    SHA. So the golden JSON stores the FULL current SHA it was fed and a
    rev-parsed full base SHA, even though the FILENAME carries 7-char hashes.
    The harness therefore feeds the golden's OWN full commits (from the JSON,
    not the filename) — currentCommit then matches verbatim and the base
    rev-parses back to the same full SHA. The port already matched dbt here;
    this only shaped how the harness sources its commits. First observed as a
    single-field mismatch (short `491b531` vs full `491b531ee9…`), root-caused
    to the filename-vs-JSON hash difference, resolved by sourcing commits from
    the JSON.

D2. Sln.findInDir returned an ABSOLUTE path -> graph keys didn't match
    discovery. (real port bug, fixed.) Dir.list yields absolute paths, so the
    first cut of findInDir produced `/tmp/test-dbt/Arquidev.Test.sln`, making
    every tree key absolute (`/tmp/test-dbt/stone/…`) while discovery
    addresses projects repo-relative (`stone/…`). Leaf expansion then found
    ZERO dependants (key mismatch) — the default profile returned empty
    requiredProjects for every stone-change case. FIX: findInDir returns the
    solution path JOINED against `dir` as given (`Path.combine dir
    (Path.fileName p)`), so findInDir "." yields `./Arquidev.Test.sln` and
    the whole graph stays repo-relative, matching discovery. dbt uses
    absolutes end-to-end and is internally consistent; the port is
    internally consistent the other way (relative), because discovery is
    relative and git yields relative paths (Stage-1 (c)#5 already established
    the port runs at repo root with relative paths).

    No OTHER divergences: bicep (already ported Stage-2) and the whole
    default-profile leaf-expansion story both hit 100% once D2 was fixed.

───────────────────────────────────────────────────────────────────────────
NEW weir gaps / notes hit in Stage 2.5
───────────────────────────────────────────────────────────────────────────

G1. `pwd` is `seq<string>`, not `string`. Capturing the invocation cwd for
    later path-absolutisation needs `pwd |> Seq.head`. Minor, but the type
    surprises (bash muscle memory expects a scalar). No functional gap.

G2. Imported types are BARE in the `from json`/adapter slot, QUALIFIED in
    value construction — the same Stage-1 (c)#3/#4 asymmetry, now hit at
    `from json SnapshotRecord` (NOT `Snapshot.SnapshotRecord`, which errors
    with an explicit teach: "the adapter slot takes a bare record name …
    imported types resolve by their plain name"). The error message is
    excellent; noting it because it's the recurring module-boundary papercut.

G3. `rec` is a reserved word — cannot bind `let rec = …` (tried it as a
    short name for a record; renamed to `record`). Consistent with the
    reserved-word law; just a naming trap.

G4. `xs |> Seq.length == N` needs parens: `(xs |> Seq.length) == N` (the
    operator-binds-tighter-than-pipe rule, already in the skill). Hit it in
    the sln unit harness asserts; the check error names the exact fix.

    NO new gaps in the load-bearing areas the task flagged as risk: the
    regex/text-parse of `.sln` (Str.rmatchAll — clean, deterministic, first
    try), reading csproj `<ProjectReference>` (from xml — first try, exactly
    like Stage-1's PropertyGroup), and the JSON-shape match (`to json` field
    order = declaration order, Map keys key-sorted, so the canonical-JSON
    string compare is byte-exact against dbt's pretty-printed golden once
    normalised through the same read+write). The snapshot module's Stage-2
    canonical-JSON comparison design (Stage-2 FINDINGS) paid off directly:
    it's the exact currency this harness needs.

───────────────────────────────────────────────────────────────────────────
HOW IT READ vs THE F#
───────────────────────────────────────────────────────────────────────────

The `.sln` parser is SHORTER and clearer than dbt's Ionide.ProjInfo
dependency: one regex + a filter vs a whole library + a SolutionItem match
tree (dbt recurses over MSBuildFormat/Folder/Unsupported/Unknown item kinds;
the port just filters paths by extension). The dependency graph is the
Stage-1/2 story again — Graph.reach over the reverse graph replaces dbt's two
hand-written visited-Set recursions (findLeafDependants /
findAllLeafDependants), and the "halt at leaves vs collect all leaves"
distinction that dbt encodes with two nearly-identical `let rec find`s
becomes a one-line difference in the neighbour function (a leaf exposes no
neighbours, or it does). from xml on the csproj `<ProjectReference>` is the
csproj win a third time. The genuinely new insight: dbt's implicit
selector-in-LeafContext back-reference (expand_leafs reading
ctx.selector.isRequired) is spelled explicitly in weir as a threaded
predicate — the port makes the data-flow visible instead of hiding it in the
context record.

Verdict: Stage 2.5 is the strongest evidence yet that the port is faithful —
121 independent golden snapshots, generated by the REAL dbt over a REAL
multi-project/multi-bicep monorepo with transitive dependencies, all match
the port's output exactly.
