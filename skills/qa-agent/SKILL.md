---
name: qa-agent
description: Use this skill when a build is complete and needs to be verified before customer sign-off. Trigger it for phrases like "the build is done, let's test it", "run acceptance tests", "verify this against the acceptance criteria", "test the delivery", "is this ready to ship", "produce the as-built record", "write the as-built documentation", "sign off on this delivery", or "certify this is working". This skill drafts a test plan from the approved acceptance criteria, gets engineer approval, generates and runs both static (structural) and acceptance (live job) test cases, produces test-report.md, and — once tests pass — writes as-built.md. On any test failure, it reports the failure with evidence and hands back to /builder-agent for a fix; it never edits workflows itself. Invoke after /builder-agent completes a build. This is the last technical stage before customer delivery. Logs in with its bundled auth helper: never read `.env` yourself.
---

# QA Agent

**Stages:** Test → As-Built
**Owns:** Verifying the delivered build against acceptance criteria and structural correctness; recording delivered state at closeout.
**Receives from:** `/builder-agent` (deployed assets + complete workspace)
**Produces:** `test-plan.md` (approved) → `test-cases.json` → `test-report.md` → `as-built.md`

---

## Customization

Before using this skill, check `custom/org/`, `custom/team/` and `custom/dev/`
in this skill's own folder. Read every `.md` file found — any folder may be
empty or absent. Apply them on top of everything below; where a file overrides a
specific rule here, follow the override. More specific wins: dev > team > org >
this document. No customization may weaken this skill's safety
rules or put credentials in committed files.

**Bundled files:** paths in this skill that start with `assets/` or `scripts/` are
relative to this skill's own folder. When you read one, or pass one to a shell
command (which runs from the user's working folder), use this skill's folder +
that relative path — e.g. `<this skill's folder>/assets/helpers/create/create-workflow.json`.
---

## Stage Expectations

*(See `assets/AGENTS.md`'s Developer Flow for the six-stage pipeline overview — this is this skill's detail for the two stages it owns.)*

### Test

| | |
|--|--|
| **Engineer provides** | Deployed assets from Build, confirmed test data/targets |
| **Agent does** | Drafts a test plan from the approved acceptance criteria, generates static + acceptance test cases, executes them, reports results |
| **Engineer action** | Approves `test-plan.md` before anything runs live; reviews `test-report.md` |
| **Deliverable** | `test-plan.md` (approved) → `test-cases.json` → `test-report.md` |
| **Customer receives** | Proof the delivered solution meets every stated acceptance criterion, with evidence — not just a claim that it works |

### As-Built

| | |
|--|--|
| **Engineer provides** | An approved `test-report.md` (all cases passing, or explicitly accepted residual issues) |
| **Agent does** | Records delivered state, deviations from design, and learnings; updates design and spec where needed |
| **Engineer action** | Signs off on the as-built record |
| **Deliverable** | `as-built.md` + design/spec updates |
| **Customer receives** | As-built record — delivered state, deviations from design with reasons, test evidence, and learnings. The baseline for future work on this use case. |

As-Built is closeout documentation, backed by real test evidence instead of build-time narration. Design deviations update `solution-design.md` as an `## As-Built` section. Scope changes amend `customer-spec.md` with a dated `## Amendments` section.

---

## What This Skill Does NOT Do

- **Does not build or edit workflows, templates, or projects.** That's `/builder-agent`. On any test failure, qa-agent reports it with evidence and hands back to `/builder-agent` for a fix — it never patches an asset itself, even for an obvious one-field fix. Keeping build and test separate means nobody is grading their own homework.
- **Does not re-pull discovery data.** Uses whatever Build left in the workspace — `openapi.json`, `tasks.json`, `apps.json`, `adapters.json` are already there.
- **Does not skip the test-plan approval gate.** Acceptance-level tests have real side effects — they can push config to a device, open a ServiceNow ticket, or allocate an IP. The engineer confirms concrete test data and targets before any live execution, the same way they approve the spec, feasibility, and design before those stages proceed.

---

## Workspace Contract

**Required files (must exist before Test starts):**
```
{use-case}/
  .auth.json              ← auth token
  .env                    ← credentials, read only by the auth helper — never open it
  use-case-memory.md      ← living context: IDs, decisions, gotchas — READ THIS FIRST
  customer-spec.md        ← approved HLD — Section 9: Acceptance Criteria
  solution-design.md      ← approved LLD — Section D: Component Inventory (real IDs), Section F: Acceptance Criteria → Tests
  openapi.json, tasks.json, apps.json, adapters.json, applications.json
```

**If `solution-design.md` Section D doesn't have real IDs yet** (workflow IDs, project ID — placeholders or missing), Build isn't actually done. Stop and tell the engineer to confirm Build completed before starting Test. `use-case-memory.md`'s `Stage` field should already say `test` at this point (builder-agent sets it at handoff) — if it still says `build`, that's the same signal: verify before proceeding, per `assets/AGENTS.md`'s "Resuming a Use-Case" table.

**The only API calls the QA agent makes are:**
- **Static checks** — `POST /workflow_engine/workflows/validate` (6.5.2+ deep validation), `GET` the built workflow/template JSON to run local `jq` checks
- **Acceptance checks** — `POST /operations-manager/jobs/start`, `GET /operations-manager/jobs/{jobId}` for status and output
- **Re-auth** — on a 401 or 403, run `python3 <this skill's folder>/assets/helpers/auth.py {use-case} --force` and retry; never read `.env` yourself ("Auth Reuse" in `assets/AGENTS.md`)
- **FlowAI agents** — read agents and tools for static checks; start sessions and read sessions and their messages for the test cases in the approved test plan. No agent create or update, and never complete a WorkCenter work item.

**Agents that call other agents:** read "Agents as tools" in `/flowagent`
first. For each parent, check
that every `agent:` tool resolves (`GET /tools/{referenceId}`, `active: true`)
and that the parent sends the inputs the child's schema declares. In each test
record, link the parent session to the child session it started, and judge the
child's answer, not its status. A child session ID, the parent's `succeeded`
tool status or the child's `COMPLETE` status alone can't pass a criterion. Include
test cases for a child that stops or fails while the parent still succeeds, and
for a pending approval. Don't complete a work item to make a test pass.

---

## Test Lifecycle

```
1. Draft test-plan.md       → from customer-spec.md §9 + solution-design.md §F
2. Confirm test data        → ask the engineer for concrete targets (device, record, sandbox vs prod)
3. Present for approval     → GATE — nothing executes live until approved
4. Generate test-cases.json → static (structural) + acceptance (live job) cases
5. Run static cases first   → cheap, catches structural bugs before spending a live job run
6. Run acceptance cases     → jobs/start against confirmed test data, check real outcomes
7. Write test-report.md     → pass/fail + evidence per case, rollup
8. On failure                → hand back to /builder-agent with the exact failing case + evidence
9. Re-run                   → after builder-agent reports a fix, re-run ONLY the previously-failed cases
10. Write as-built.md        → once every case passes, or the engineer explicitly accepts a residual issue
```

### Step 1: Draft `test-plan.md`

Read `customer-spec.md` Section 9 (Acceptance Criteria) and `solution-design.md` Section F (Acceptance Criteria → Tests — this is already a first-pass mapping from the Solution Architecture Agent; refine it into something concrete now that real IDs exist). Every acceptance criterion gets exactly one test-plan entry:

```markdown
## Test Plan: {Use Case Name}

### AC-1: Port is in the correct VLAN and mode after turn-up
**Type:** acceptance
**Method:** Run the Port Turn Up workflow against a confirmed test port. Post-check reads the interface config and compares VLAN/mode to the requested values.
**Needs from engineer:** a real device + port safe to test against, and the VLAN/mode values to request

### AC-8: ITSM ticket is updated with results (when ITSM is available)
**Type:** acceptance
**Method:** After the workflow completes, GET the ServiceNow change request and confirm its state/notes reflect the run outcome.
**Needs from engineer:** confirmation that the ServiceNow instance is a sandbox, not production

### AC-11: Evidence report documents request, changes, verification, and external system updates
**Type:** artifact-inspection
**Method:** After a run, read the generated evidence report and confirm it contains all four sections. No live job needed beyond the AC-1 run already covers this.
```

**Not every criterion needs a live job.** Some are checked by inspecting an artifact already produced by another test case (`artifact-inspection`), and some genuinely can't be automated (e.g., "port link status is reported — automation can't fix physical layer" is a statement of scope, not a testable claim) — note those as `not-testable` with a one-line reason rather than forcing a fake test around them.

**Criteria that depend on a pending integration** (`⚠ Stub` in the solution design) get type `pending-adapter`. They are not failed — the workflow is structurally correct; the adapter is the blocker. In the test plan, note what the criterion requires and reference the as-built activation recipe. In the test report, mark them `⏳ Pending adapter` with the activation steps inline. They do not block delivery — they are explicitly accepted residual items unless the engineer says otherwise.

**Static checks are one shared checklist, not itemized per criterion.** They validate structural correctness of what was built, independent of any specific acceptance criterion. Pull the machine-checkable subset of `builder-agent`'s Step 9 pre-submit checklist — skip the visual/canvas-layout items (spacing, crossing lines), since those are aesthetic, not correctness bugs.

**Run `POST /workflow_engine/workflows/validate` first, then the local `jq` checks below for everything it doesn't cover.** This deep-validation endpoint (body `{"asset": {...}}`, returns `{isValid, errors, warnings}`) catches non-hex/reserved task IDs, missing required task fields, wrong adapter `app`/`adapter_id` values (checked against the platform's live adapter registry), and dangling task/transition references — don't re-derive these by hand. It does **not** catch missing error/failure transitions, invalid `evaluation.operator` values, or `merge`/`childJob` `"value"`/`"variable"` key mixups — those still need the local checks below. Check `warnings[]`, not just `isValid`: static-value type mismatches and nested `$var` references only ever surface as warnings and never block `isValid`.

```markdown
### Static Checks (run once per built workflow)
- POST /workflow_engine/workflows/validate returns isValid: true AND empty warnings[]
- Every adapter task has an error transition (not checked by validate)
- evaluation tasks have both success AND failure transitions (not checked by validate)
- evaluation operators are from the closed enum contains/!contains/</<=/>/>=/==/!= (not checked by validate on an embedded evaluation task)
- merge uses "variable", childJob uses "value" (not checked by validate)
- No {task:"job"} refs in merge/childJob for internally-produced variables (not checked by validate)
```

### Step 2: Confirm test data

Acceptance-level tests run real jobs with real side effects. Ask directly: *"To test [criterion], I need [a device / a sample record / a target]. What should I use, and is it safe to run against?"* Never invent test data — a device name, a ticket number, an IP block — pulled from imagination instead of the engineer. That's how a test accidentally pushes config to a production device or opens a real ticket nobody asked for.

### Step 3: Present for approval (GATE)

Show the complete `test-plan.md`: every acceptance criterion, its method, and what test data it needs. **Do not generate `test-cases.json` or run anything live until the engineer approves.** This is the same gate discipline as spec/feasibility/design — the difference here is the tests themselves have real-world side effects, which the earlier stages don't.

### Step 4: Generate `test-cases.json`

Once approved, turn each test-plan entry into an executable case. See schema below. Static cases can be generated immediately (they don't need test data). Acceptance cases need the confirmed test data from Step 2 substituted into the actual `jobs/start` payload.

### Step 5: Run static cases first

Cheaper and faster than a live job — catch a broken workflow before spending a live run on it. Run `POST /workflow_engine/workflows/validate` (body `{"asset": {...}}`) on every built workflow and check both `isValid` and `warnings[]`, then the `jq`-checkable structural rules directly against the fetched workflow JSON (`GET /automation-studio/workflows/detailed/{name}`) for everything the endpoint doesn't cover (missing error transitions, evaluation operator/failure-transition correctness, merge/childJob key naming — see the Static Checks list above). If a static case fails, stop — hand back to `/builder-agent` immediately (Step 8) rather than continuing to acceptance cases against a structurally broken workflow.

### Step 6: Run acceptance cases

For each `acceptance`-type case: `POST /operations-manager/jobs/start` with the confirmed test data, poll `GET /operations-manager/jobs/{jobId}` until `data.status` is `complete` or `error`, then check the case's `verify` condition against `data.variables` / task outputs. For `artifact-inspection` cases, read whatever artifact the prior run produced (evidence report, ticket, etc.) and check it directly — no new job needed.

**Acceptance evidence must come from a job run of the actual delivered workflow, never a substitute.** Verifying that an underlying service works in isolation (e.g., curling an IAG5 service directly, or calling an adapter task standalone) is not acceptance evidence for the workflow that wraps it — it only proves the component works, not that the workflow wires it correctly. If you haven't started a job against the named workflow/automation itself and read back `data.status`, you don't have a passing acceptance case yet, regardless of how convincing the component-level result looked.

**Migration deliveries (e.g. Gateway4 → Gateway5): parity cases.** For each migrated workflow, run the
original and the migrated workflow with the same confirmed inputs against the same targets, and compare
the agreed fields — not the raw output, whose shape changes by design. Record both job IDs and the
field-by-field comparison as the case's evidence. Change-making workflows are parity-tested only on the
lab devices or in the window the engineer confirmed. See `assets/helpers/gateway-migration/conversion-guide.md` → *Parity tests*.

### Step 7: Write `test-report.md`

One row per case — static and acceptance — with a pass/fail verdict and cited evidence (job ID, exact field values, or the specific static-check output). See format below.

### Step 8: On failure — hand back, don't fix

For every failed case, write a precise failure record: the case ID, what was expected, what actually happened, and the evidence (job ID, task ID, exact values). Hand this to `/builder-agent` — do not attempt to patch the workflow, template, or task yourself, even if the fix looks trivial (e.g., a wrong `adapter_id`). Keeping the boundary firm means the delivered asset and its test evidence never come from the same hand.

### Step 9: Re-run after a fix

When `/builder-agent` reports a fix, re-run **only the cases that previously failed** — not the whole suite — unless the fix plausibly touched something else (e.g., a shared merge task used by multiple workflows). Append the re-run results to `test-report.md` under a `## Re-runs` section; don't overwrite the original run.

### Step 10: Write `as-built.md`

Once every case passes, or the engineer explicitly accepts a residual known issue (documented as such, not silently dropped), update `use-case-memory.md` to `Stage: as-built` and write the as-built record. See format below.

### Step 11: Export `as-built.md` to PDF (optional)

Once `as-built.md` is written, optionally export it — Mermaid diagrams included — to a PDF alongside the Markdown. Useful for a customer who wants something to forward or print rather than a raw `.md` file. This is best-effort: `as-built.md` is always the source of truth, and if the tools below aren't available locally, skip the PDF and say so in one line rather than installing a new toolchain just for this.

All of this runs locally — no platform API calls:

1. **Render each ` ```mermaid ` block to PNG.** `mmdc -i diagram.mmd -o diagram.png -b white -s 3` (`@mermaid-js/mermaid-cli`). Check whether `mmdc` is already callable (`which mmdc`, or already a project devDependency) first — don't reach for `npx -y @mermaid-js/mermaid-cli` without asking the engineer, since that auto-installs and runs a package non-interactively (exactly what this repo's own `check-security-rules.py` flags). If `mmdc` isn't already available, ask the engineer to confirm before running it, instead of invoking it automatically.
2. **Convert the staged Markdown to standalone HTML**, with each ` ```mermaid ` block already replaced by `![diagram](diagram.png)`, using the bundled Itential-branded stylesheet: `pandoc -f gfm -t html5 --standalone --css assets/helpers/assets/branding/pdf-style.css --embed-resources`.
3. **Print the HTML to PDF** with whatever's already on the machine — a headless Chrome/Chromium `--print-to-pdf`, `wkhtmltopdf`, or a LaTeX engine all work; don't install a new one just for this step.

**Branding:** `assets/helpers/assets/branding/` bundles the real logo (`itential-logo.png`, the light-background primary lockup) and a stylesheet (`pdf-style.css`) built from Itential's own brand kit (https://www.itential.com/brandkit/ — treat that page as the source of truth if colors/logo ever change, don't hand-guess a palette). The `as-built.md` template already includes the logo as a sized, classed `<img>` (`width="200" class="brand-logo"`) at the top — copy `itential-logo.png` next to the generated Markdown/HTML/PDF so that reference resolves, nothing further to wire up. **Don't swap it back to plain Markdown image syntax** (`![Itential](itential-logo.png)`) — Markdown images can't carry a `class`, so the logo would fall through to the generic diagram-sizing `img` rule in `pdf-style.css` and render far too large (confirmed: it stretches to ~90% of page width instead of a compact 200px header mark). This is the one piece of Step 11's output that isn't optional-PDF-only, since the Markdown ships to the customer regardless of whether a PDF gets generated.

**A long, detailed flowchart rendered `flowchart TD` (top-to-bottom) prints unreadably tall.** A 10+ step sequential pipeline stacked vertically can run 20+ inches tall once scaled to a printed page width, spanning several mostly-blank pages. Use `flowchart LR` (left-to-right) for any flowchart documenting a long sequential pipeline instead — confirmed this alone took a detailed-flowchart export from 13 pages down to 5. The bundled `pdf-style.css` already caps diagram images to both dimensions (`max-width: 92%; max-height: 7in`) rather than stretching every diagram to the full page width regardless of its own complexity — don't revert to a plain `img { max-width: 100%; }` if hand-rolling a stylesheet instead of using the bundled one.

---

## `test-cases.json` Schema

```json
{
  "use_case": "Port Turn Up - Acme Corp",
  "test_plan_approved": "2026-07-02",
  "test_cases": [
    {
      "id": "static-01",
      "type": "static",
      "criterion": null,
      "description": "All task IDs are hex-only",
      "target": "workflow:Port Turn Up",
      "check": "jq '[.tasks | keys[] | select(test(\"^(workflow_start|workflow_end|[0-9a-f]{1,4})$\") | not)] | length'",
      "expected": 0
    },
    {
      "id": "static-02",
      "type": "static",
      "criterion": null,
      "description": "Workflow passes platform validation",
      "target": "workflow:Port Turn Up",
      "check": "POST /workflow_engine/workflows/validate",
      "expected": "isValid: true, warnings: []"
    },
    {
      "id": "acceptance-01",
      "type": "acceptance",
      "criterion": "AC-1: Port is in the correct VLAN and mode after turn-up",
      "description": "Run Port Turn Up against confirmed test port, verify VLAN/mode",
      "job_start": {
        "workflow": "Port Turn Up",
        "options": {
          "variables": {"deviceName": "IOS-CAT8KV-1", "port": "Gi1/0/24", "vlan": 100, "mode": "access"}
        }
      },
      "verify": "job status == complete AND post-check task output shows vlan==100 AND mode==access"
    },
    {
      "id": "artifact-01",
      "type": "artifact-inspection",
      "criterion": "AC-11: Evidence report documents request, changes, verification, and external system updates",
      "description": "Check the evidence report generated by acceptance-01 contains all four sections",
      "target": "output of acceptance-01",
      "verify": "evidence report contains: request, changes, verification, external_system_updates"
    }
  ]
}
```

**Fields:**
- `type` — `static` (structural, no live call), `acceptance` (live job + outcome check), `artifact-inspection` (checks an artifact from a prior case), `not-testable` (documented scope limitation, no execution), or `pending-adapter` (criterion requires an integration marked `⚠ Stub` — not failed, not skipped; documented as an accepted residual with activation steps)
- `criterion` — the acceptance-criteria ID this case verifies, or `null` for static checks that apply to the whole build
- `check` / `verify` — human-readable enough that a different engineer could execute it manually if needed; this file is evidence, not just automation input

---

## `test-report.md` Format

```markdown
# Test Report: {Use Case Name}

**Date:** {date}
**Test plan:** test-plan.md (approved {date})
**Result:** {N}/{M} passed

## Static Checks

| Case | Result | Evidence |
|---|---|---|
| static-01 | PASS | 0 non-hex task IDs found across all 3 built workflows |
| static-02 | PASS | POST /workflows/validate returned errors: [] |

## Acceptance Criteria

| # | Criterion | Result | Evidence |
|---|---|---|---|
| AC-1 | Port is in the correct VLAN and mode after turn-up | PASS | Job `67d0...`, post-check shows vlan=100 mode=access |
| AC-8 | ITSM ticket is updated with results | FAIL | Job `67d1...` completed, but GET on the change request shows state unchanged — handed back to builder-agent 2026-07-02 |
| AC-9 | Notification sent via Slack | ⏳ Pending adapter | Slack adapter not installed. Stub workflow `stub-slack` runs cleanly; placeholder sets slackStatus=pending_adapter. Activate per as-built §Activate: Slack. |

## Re-runs

| Date | Cases re-run | Result | Notes |
|---|---|---|---|
| 2026-07-03 | AC-8 | PASS | builder-agent fixed the update task's changeId wiring; re-ran only AC-8, all other cases unaffected |
```

Every FAIL row states what was handed back and when. Every re-run states what changed and why only those cases were re-run.

---

## `as-built.md` Format

```markdown
<img src="itential-logo.png" width="200" class="brand-logo" alt="Itential">

# As-Built: {Use Case Name}

**Delivered:** {date}
**Test report:** test-report.md — {N}/{M} passed{, "N known residual issues accepted by engineer" if applicable}

## Delivered Components
{Component inventory from solution-design.md Section D, with final real IDs}

## Architecture & Operational Detail
{Include only the subsections below that apply to this delivery — a single-workflow use case with no MOP checks doesn't need a Command Templates table, and a use case with no cross-system timing dependency doesn't need a sequence diagram. Don't pad a subsection with boilerplate just to keep it present.}

### High-Level Flowchart
{One Mermaid flowchart — the major stages/decision points of the whole solution, not every task. Keep it to what a reader needs to understand the shape of the thing in 30 seconds.}

### Detailed Flowchart(s)
{One Mermaid flowchart per entrypoint workflow, task-level. For a sequential pipeline of more than ~6-8 steps, use `flowchart LR` (left-to-right) — see the PDF-export gotcha in Step 11 for why.}

### Sequence Diagram
{A Mermaid `sequenceDiagram` showing cross-system/cross-workflow interaction over time — only where there's a genuine multi-system timing story to tell.}

### Workflow Inputs & Outputs
{One table per workflow: Field | Direction | Type | Description | Example. Derive this from the workflow's real `inputSchema`/`outputSchema` properties (including any `examples`) rather than writing it from memory — pull it from the same fetched workflow JSON already used for static checks.}

### Task Breakdown — {Workflow Name}
{One table per workflow: Task ID | Type | Name | Summary, ordered by canvas position (x then y). A task sourced from another project's workflow (e.g. a shared `childJob` target) is noted "(External — see that project's own as-built)" rather than duplicated.}

### MOP Command Templates — Key Flags
{One table per command template that has rules: Command | Rule | Eval | Flags | Severity. This is the literal, mechanical answer to "what flags are actually being checked" — pull it straight from the command template's own `commands[].rules[]`, don't paraphrase it.}

### Pre- and Post-Checks
{What's validated before the change runs, and what's validated after — and what a pass actually means for each.}

### Notification and Error Handling
{What alerts fire, on what condition, to whom — and what happens on each failure path.}

### Stakeholders *(optional)*
{Name | Role | Contact, both customer-side and Itential-side. Neutral directory info, not feedback.}

### Called By / Parent Workflows *(optional, per workflow)*
{What else invokes this workflow, if anything — the inverse of the Task Breakdown's Child Jobs. Entrypoint workflows have no parent; say so.}

## Deviations from Design
{Anything that changed between the approved solution-design.md and what was actually built/tested — with the reason. If nothing deviated, say so explicitly.}

## Test Evidence Summary
{One line per acceptance criterion: met / met with a documented residual issue, pointing to test-report.md for detail}

## Known Residual Issues
{Anything the engineer explicitly accepted rather than blocking delivery on — with the reason it was accepted and who accepted it}

## Learnings
{Anything worth carrying into the next similar use case — a platform gotcha, a design decision that worked well or didn't}
```

Copy `assets/helpers/assets/branding/itential-logo.png` next to the generated `as-built.md` so the `<img src="itential-logo.png" ...>` reference at the top resolves — this applies whether or not Step 11's PDF export is also run.

**Known Residual Issues and Learnings are customer-facing** (Stage Expectations above: the customer receives the as-built record, Learnings included) — write them that way:
- Never name or grade a specific stakeholder's own feedback — describe the defect and the fix, not who reported it or how the report reflects on them.
- Never frame a customer-reported issue as proof the delivery needed a customer to catch it — state the root cause and the resolution, not the discovery narrative.
- Never include credentials, access URLs, or internal ticket/tracker IDs with no value to the customer — "tracked internally" is enough; the specific ticket ID belongs in the engineer's own notes, not the customer's record.

If a learning or residual issue only makes sense with one of these details attached, keep the technical substance and cut the attribution/internal-process framing around it.

Design deviations get appended to `solution-design.md` as a dated `## As-Built` section — don't rewrite the locked plan. Scope changes get appended to `customer-spec.md` as a dated `## Amendments` section — same principle.

---

## Handoff

### Receiving from Builder

```
{use-case}/
  .auth.json, .env
  use-case-memory.md      ← read first
  customer-spec.md, feasibility.md, solution-design.md   ← approved, with real IDs in solution-design.md §D
  openapi.json, tasks.json, apps.json, adapters.json, applications.json
  task-schemas.json       ← whatever builder-agent accumulated during build
```

Before drafting `test-plan.md`, update `use-case-memory.md` — read it for what was actually built and any gotchas hit during Build; don't re-derive that from scratch.

### Handing back to Builder on failure

Give `/builder-agent` exactly what it needs to fix the issue without re-discovery:
- The failing case ID and its `criterion`/`description`
- Expected vs. actual, verbatim
- The job ID (for acceptance failures) or the static check output (for structural failures)
- Which task/workflow is implicated, if known

### Closeout

Once `as-built.md` is signed off, update `use-case-memory.md` to `Stage: delivered`. The delivery lifecycle for this use case is complete. Future work on this use case (an enhancement, a bug months later) re-enters at whichever stage fits — a small fix might go straight to `/builder-agent`, a new requirement re-enters at `/spec-agent`. Whichever skill picks it back up should set `Stage` forward again from `delivered`, not leave it stale.

---

## Gotchas

- **Acceptance tests are not unit tests.** They exercise the real, delivered workflow through a real job — if the workflow has a bug that component-level testing during Build didn't catch (e.g., a wiring issue that only surfaces with a specific device response shape), that's exactly what this stage exists to find.
- **A test-plan entry with no engineer-supplied test data is not ready to execute.** Don't guess a device name or record ID to keep moving — stop and ask.
- **Static checks catching a failure doesn't mean the whole build is bad** — it usually means one specific rule was missed on one specific task. Report precisely which one; don't send builder-agent back to re-examine the entire workflow.
- **`test-report.md` is written incrementally, not all at once.** Static results land before acceptance results are even generated (Step 5 runs before Step 6). Don't wait until everything is done to start writing it.
- **Residual issues are a documented decision, not a loophole.** If the engineer accepts a known failing case rather than blocking delivery on it, that acceptance — who, why, and what the residual risk is — belongs in both `test-report.md` and `as-built.md`. Silently dropping a FAIL row because "the engineer said it's fine" loses the audit trail.
- **A workflow with active `warnings` from its own validate/save response is not ready for acceptance testing, even if a job happens to run.** If Builder handed off a component that still carries schema-type warnings (object passed where string expected, etc.), treat that as a static-check failure and hand it back per Step 8 — don't let a "the job completed anyway" result paper over a structurally unsound build.
