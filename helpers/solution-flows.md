# Describing a Solution as Flows

How to explain a solution so a reader understands it before looking at any task or JSON:
first the whole solution in one picture, then one section for each part.

`/solution-arch-agent` writes these flows in `solution-design.md` Section D: what will be built.
`/qa-agent` copies them into `as-built.md` and corrects them: what is running.

## Two levels

| Level | Covers | Reader learns |
|---|---|---|
| **High-level flow** | The whole solution, one box per phase | What starts it, what happens in order, where it can stop, how it ends |
| **Component flow** | One workflow, agent or LCM action | What it takes in, what it does, what it returns, what it does on failure |

Write the high-level flow first. Every child workflow in it gets its own component flow with the
**same name and number**, such as `Pre-Check (1)`, so a reader can go from a box to its section.

- **One workflow, no children:** write the high-level flow and one inputs/outputs table. Don't draw
  the same flow twice.
- **Reused component:** state what it does, its inputs and its outputs. Don't draw its inside.
- **Child used more than once:** give it one component flow and list where it is called.

## High-level flow

Start with two to four sentences in plain language: who starts it, what it changes, and what they
have at the end. No task names, IDs or adapter methods. Then the diagram:

- One box per phase. Keep it to about 10 steps and decisions, not counting the ends; if it needs more,
  group steps into a phase.
- Leave out record-keeping, such as adding a note to a ticket or writing a log. Mention it in the text.
- Name the system a step touches on the box's second line, such as `in ServiceNow`.
- Show every decision that changes the outcome, including approvals.
- Show every way it can end, and say whether anything was changed.

## Component flow

For each component, in the order it runs:

1. **Purpose:** one sentence.
2. **Inputs and outputs:** a table with name, type, required, description and an example. Use the
   names the workflow will really use. The builder creates `inputSchema` and `outputSchema` from it.
3. **Diagram:** one box per step an engineer would name out loud ("Render the config"), not one per
   task. Leave out tasks that only move data (`merge`, `query`, `newVariable`).
4. **On failure:** what it returns, and what state it leaves the target in.

By component type:

| Component | Draw | Also state |
|---|---|---|
| Workflow | Its steps and branches | Which loops run in parallel or one at a time |
| Agent | What it must do and where it must stop. The order inside is the agent's choice, so don't draw a fixed task order. | Its tools, which of them make changes, and the approval in front of each change |
| LCM resource | Its actions as states (created, updated, deleted) | The workflow behind each action and the instance fields |
| Gateway5 service | One box, in the flow that calls it | Its parameters and the cluster it runs on |

## Diagrams

Use Mermaid `flowchart TD` in a fenced `mermaid` block. It is text, so it needs no tool or image
file. Use the same shapes everywhere:

| Shape | Mermaid | Meaning |
|---|---|---|
| Rounded | `id(["..."])` | Start or end |
| Double-sided | `id[["..."]]` | Child workflow or agent with its own component flow |
| Box | `id["..."]` | Step |
| Slanted | `id[/"..."/]` | A person does something |
| Diamond | `id{"..."}` | Decision; label every branch |

- Put every label in double quotes, and break lines with `<br/>`. Unquoted brackets, slashes and
  `end` as an ID break the diagram.
- Don't start a label with `1.` or `-`. Mermaid reads it as a list and shows an error in the box. Put the
  number after the name: `Pre-Check (1)`.
- Give every decision at least two labelled branches, and lead every branch to an end.
- Don't rely on color, and don't add styling.
- Add a `sequenceDiagram` only when the order of messages between systems is the hard part, such as
  a callback or a long wait. It goes next to the flow, not in place of it.

## Failure handling

One table for the whole solution, because failures usually cross components:

| What fails | What happens | Target left in | Who is told | How to recover |
|---|---|---|---|---|

Cover at least: a check that fails before the change, the change itself failing, the check after the
change failing, the rollback failing, and each external system being unavailable. If the spec doesn't
say who is told or how to recover, ask the engineer. Don't fill it in with a guess.

---

## Example

A fictional port turn-up. Match its shape and level of detail, not its content.

### How it works

An engineer submits a form with a switch port and the VLAN it should be in. The solution checks the
port is safe to use, opens a change request, waits for approval, configures the port and proves it
matches the request. If the proof fails, it puts the old configuration back.

```mermaid
flowchart TD
    begin(["Engineer submits the form"]) --> pre[["Pre-Check (1)<br/>reads and saves the port config"]]
    pre --> ready{"Port unused and VLAN exists?"}
    ready -- "No" --> rejected(["Rejected: nothing changed"])
    ready -- "Yes" --> ticket["Open change request<br/>in ServiceNow"]
    ticket --> approve[/"Engineer reviews the config"/]
    approve --> approved{"Approved?"}
    approved -- "No" --> canceled(["Canceled: nothing changed"])
    approved -- "Yes" --> apply[["Apply Port Config (2)<br/>the new config"]]
    apply --> result{"Port matches the request?"}
    result -- "Yes" --> success(["Success: change request closed"])
    result -- "No" --> back[["Apply Port Config (2)<br/>the saved config"]]
    back --> restored{"Old config restored?"}
    restored -- "Yes" --> rolledback(["Rolled back: change request updated"])
    restored -- "No" --> manual(["Needs manual work: on-call engineer emailed"])
```

### Components

| # | Component | Type | Action | ID |
|---|---|---|---|---|
| 0 | Port Turn Up | Parent workflow | Build | |
| 1 | Pre-Check | Child workflow | Build | |
| 2 | Apply Port Config | Child workflow | Build | |
| 3 | Port Turn Up Request | JSON form | Build | |

### 2. Apply Port Config

Pushes configuration to one port, then reads it back to prove it took effect. Called twice: for the
change, and for the rollback.

| Direction | Name | Type | Required | Description | Example |
|---|---|---|---|---|---|
| In | `device` | string | Yes | Device name in Inventory Manager | `atl-sw-01` |
| In | `configLines` | array | Yes | Lines to push | `["interface Gi1/0/12", "switchport access vlan 120"]` |
| In | `expected` | object | Yes | What the port must look like afterwards | `{"vlan": 120, "mode": "access"}` |
| Out | `result` | object | | `passed`, plus each check with expected and actual | `{"passed": true, "checks": [...]}` |

```mermaid
flowchart TD
    begin(["Called by Port Turn Up"]) --> push["Push the config lines<br/>to the switch"]
    push --> pushed{"Push accepted?"}
    pushed -- "No" --> failed(["Returns passed: false, with the error"])
    pushed -- "Yes" --> read["Read the port back<br/>from the switch"]
    read --> compare{"Matches expected?"}
    compare -- "No" --> mismatch(["Returns passed: false, with the differences"])
    compare -- "Yes" --> ok(["Returns passed: true"])
```

**On failure:** returns `passed: false` and stops. It never retries or rolls back by itself; the
parent decides. The port may be partly configured.

### Failure handling

| What fails | What happens | Target left in | Who is told | How to recover |
|---|---|---|---|---|
| Pre-check | Stops before opening a change request | Unchanged | Requester, in the job result | Pick another port or create the VLAN |
| Config push or post-check | Pushes the saved config back | Original config | Requester, in the change request | Fix the cause and submit again |
| Rollback | Stops | Unknown, may be partly configured | On-call engineer, by email | Restore the port from the config saved in the change request |
| Change request can't be opened | Stops before any change | Unchanged | Requester, in the job result | Submit again when ServiceNow is back |
