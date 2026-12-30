## Interaction Modes

**1. Deliver from Spec**
Start with a use case, refine it into a requirements spec, assess the platform, design the solution, build it, test it against the approved acceptance criteria, and record what was delivered. Use this when you are delivering automation end-to-end with full traceability.

**2. FlowAgent to Spec**
Take an existing FlowAgent, read what it did across its missions, and produce a deterministic workflow spec that captures the same logic without an LLM in the execution path. Use this when an agent has proven a pattern and you want to productionize it as a structured workflow.

**3. Generate Spec from Project**
Take an existing project, analyze what was built, and extract the requirements spec and solution design that should exist alongside it. Use this when automation is already running but the formal documentation is missing.

**4. Explore**
Connect to a platform, see what is available, and build freely without following a delivery lifecycle. Use this when you want to investigate, experiment, or build something without committing to a spec.

---

```
Four interaction modes — pick the one you need.

 ┌──────────────────────────────────────────────────────────────────────────────────┐
 │  1. DELIVER FROM SPEC                                                            │
 │                                                                                  │
 │  /spec-agent              Pick a spec, fork, refine, engineer approves           │
 │                           → customer-spec.md locked                             │
 │                                                                                  │
 │  /solution-arch-agent     Auth + pull platform data          ← first API call   │
 │                           Assess capabilities, check adapters, find reuse       │
 │                           Engineer approves → feasibility.md locked             │
 │                           Component inventory, adapter mappings, build plan     │
 │                           Engineer approves → solution-design.md locked         │
 │                                                                                  │
 │  /builder-agent           Build all assets, test each component individually    │
 │                                                                                  │
 │  /qa-agent                Draft test-plan.md from acceptance criteria           │
 │                           Engineer approves → run static + acceptance tests     │
 │                           test-report.md → record delivered state, learnings   │
 │                           Engineer signs off → as-built.md                      │
 └──────────────────────────────────────────────────────────────────────────────────┘

 ┌──────────────────────────────────────────────────────────────────────────────────┐
 │  2. FLOWAGENT TO SPEC                                                            │
 │                                                                                  │
 │  /flowagent-to-spec       Read agent config + mission history                   │
 │                           Map tool call patterns to deterministic workflow       │
 │                           → customer-spec.md (deterministic equivalent)         │
 │                                                                                  │
 │  Then continue with Deliver from Spec → /solution-arch-agent → /builder-agent  │
 │  → /qa-agent                                                                    │
 └──────────────────────────────────────────────────────────────────────────────────┘

 ┌──────────────────────────────────────────────────────────────────────────────────┐
 │  3. GENERATE SPEC FROM PROJECT                                                   │
 │                                                                                  │
 │  /project-to-spec         Read all project components                           │
 │                           Analyze tasks, adapters, transitions, data flows      │
 │                           → customer-spec.md + solution-design.md              │
 └──────────────────────────────────────────────────────────────────────────────────┘

 ┌──────────────────────────────────────────────────────────────────────────────────┐
 │  4. EXPLORE                                                                      │
 │                                                                                  │
 │  /explore                 Auth, pull platform data, summarize environment       │
 │                           Use skills freely — no delivery lifecycle             │
 │                           /builder-agent  /qa-agent  /itential-devices  /iag    │
 │                           /flowagent  /itential-golden-config  /itential-lcm    │
 └──────────────────────────────────────────────────────────────────────────────────┘
```

---

## Design Principles

Requirements defines what is needed.
Feasibility confirms what the platform can support.
Design defines how the solution will be delivered.
Build implements the approved design.
Test proves the delivered solution actually does what was asked — building it doesn't prove it works; running it against real acceptance criteria does.
As-Built records what was actually delivered and what changed.

### Core Rules

1. **Each skill owns one stage.** `/explore` = freeform. `/spec-agent` = requirements. `/solution-arch-agent` = feasibility + design. `/builder-agent` = build. `/qa-agent` = test + as-built.

2. **Approvals gate each transition.** Engineer approves `customer-spec.md` before feasibility. Engineer approves `feasibility.md` before design. Engineer approves `solution-design.md` before build. Engineer approves `test-plan.md` before any live test execution.

3. **Pull late.** Platform data is pulled only after requirements are locked. Early pulls are wasted when scope changes.

4. **Handoffs are artifact-based.** Skills pass files, not verbal summaries.

5. **Builder does not reinterpret.** Once design is approved, `/builder-agent` executes the plan. If a file is missing, that's an upstream failure.

6. **QA does not build.** `/qa-agent` reports test failures with evidence and hands back to `/builder-agent` for a fix — it never edits a workflow, template, or task itself, even for a trivial-looking fix. The asset and its test evidence never come from the same hand.

---

## Artifact Progression

```
spec-files/spec-*.md              Generic library spec (never modified)
        │
        │  /spec-agent: fork + refine
        ▼
{use-case}/customer-spec.md       HLD — approved
        │
        │  /solution-arch-agent: assess platform
        ▼
{use-case}/feasibility.md         Feasibility assessment — approved
        │
        │  /solution-arch-agent: design
        ▼
{use-case}/solution-design.md     Solution Design / LLD — approved
        │                         (Section D: high-level flow + one flow per component)
        │
        │  /builder-agent: build
        ▼
{use-case}/assets/                Delivered assets
        │
        │  /qa-agent: draft test plan, engineer approves
        ▼
{use-case}/test-plan.md           Test plan — approved
        │
        │  /qa-agent: generate + run static and acceptance test cases
        ▼
{use-case}/test-cases.json        Executable test cases (static + acceptance)
{use-case}/test-report.md         Evidence per acceptance criterion
        │
        │  /qa-agent: record
        ▼
{use-case}/as-built.md            What is running: the design's flows corrected to what was built,
                                  how to run it, failures, deviations, test evidence
                                  + ## Amendments appended to customer-spec.md (if scope changed)
```

On rebuild: start from the amended spec and `as-built.md`. The as-built says what is running; the design says why.

---

## Data Classification

| File | Pulled by | When |
|------|-----------|------|
| `openapi.json` | `/explore` or `/solution-arch-agent` | Explore: immediately. Delivery: during Feasibility. |
| `tasks.json` | same | same |
| `apps.json` | same | same |
| `adapters.json` | same | same |
| `applications.json` | same | same |
| `devices.json` | `/solution-arch-agent` | During Feasibility (if spec involves devices) |
| `workflows.json` | `/solution-arch-agent` | During Feasibility (if reuse is possible) |

---

## Solution Flows — From Design to As-Built

A reader should understand the solution before seeing any task or JSON. Section D of `solution-design.md` explains it in two levels:

| Level | Shows |
|---|---|
| **High-level flow** | The whole solution in one diagram: what starts it, each phase, the systems it touches, every decision and every way it can end |
| **Component flows** | One section per workflow, agent or LCM action: purpose, inputs and outputs, its own diagram, what it does on failure |

The engineer approves these flows with the design, before anything is built. `/qa-agent` then copies them into `as-built.md` and corrects them to match what is running, so the design keeps what was planned and why, and the as-built says what was delivered.

Diagrams are Mermaid text inside the Markdown file, so they need no extra tool or image files. The rules and a worked example are in [`helpers/solution-flows.md`](../helpers/solution-flows.md).

### Artifact Placement

```
{use-case}/
  customer-spec.md
  feasibility.md
  solution-design.md        ← Section D: high-level flow + component flows (Mermaid)
  assets/
  test-plan.md
  test-cases.json
  test-report.md
  as-built.md
```

---

## Roles by Stage

| Stage | PM | Solution Architect | Infrastructure SME | Platform Engineer | QA | Product Owner |
|-------|----|--------------------|---------------------|-------------------|----|---------------|
| **Requirements** | Facilitates, manages timeline | Translates business need into spec | Validates technical feasibility | — | Reviews acceptance criteria | Defines business need |
| **Feasibility** | — | Guides discovery priorities | Provides environment context | Runs discovery, maps capabilities | — | — |
| **Design** | Reviews for timeline impact | Produces solution design | Validates device/protocol assumptions | Confirms platform capabilities | Plans test strategy, agrees the criteria-to-test mapping | — |
| **Build** | Tracks progress | Available for clarification | Available for infrastructure questions | Builds and tests each component | Available for clarification | — |
| **Test** | Tracks progress | Available for clarification | Confirms test devices/data are safe to use | Fixes issues `/qa-agent` reports | Approves `test-plan.md`, reviews `test-report.md`, supplies test data | — |
| **As-Built** | Reviews actuals | Reviews deviations for future patterns | Reviews infrastructure findings | Documents deviations | Signs off on `as-built.md` | Acknowledges scope amendments |
