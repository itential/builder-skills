# WorkCenter `InteractiveHTML` — Custom Manual-Task UIs

A manual task that renders HTML/CSS you author directly, instead of a JSON-Forms-generated
layout. Reach for it when `RenderJsonSchema` (see `/itential-json-forms`) can't express the
layout you need — a side-by-side before/after comparison, a dashboard-style summary alongside
a small set of inputs, progressive disclosure over a long list, or anything where the visual
arrangement itself is part of what the operator needs to understand, not just a sequence of
form fields.

For the one-line version of "which manual task do I want," see the decision table in
`/builder-agent`. This doc is the field reference and the gotchas once you've picked
`InteractiveHTML`.

## Minimum platform version

**Platform 6.5.2** (released 2026-09-02) — this is when the task itself was added
(Work Center enhancements, ENG-26096): *"Added the Interactive HTML task, which renders a
custom HTML5 document with CSS in Work Center and returns the operator's form input as task
output to the calling workflow or agent."* [docs.itential.com/itential-platform/6/release-notes/changelog](https://docs.itential.com/itential-platform/6/release-notes/changelog)

It does not exist on anything earlier, including 6.5.0/6.5.1 (Work Center itself shipped in
6.5.0, but without this task type) — confirm the target platform's version before proposing
this task in a design. If the platform is older, fall back to `RenderJsonSchema` or `ViewData`.

## Task shape

`type: "manual"`, `app: "WorkCenter"`, `view: "/work-center/task/InteractiveHTML"`. Incoming
fields:

| Field | Required | Notes |
|---|---|---|
| `header` | yes | Plain string, shown above the rendered body |
| `body` | yes | A full HTML5 document — inline `<style>`, one `<form>` for input |
| `variables` | yes (can be `{}`) | Object; see placeholder substitution below |
| `btn_success` | yes | Button label for the primary/submit action |
| `btn_failure` | yes — pass `""` if unused, don't omit it | Pressing it finishes the task with the `failure` state; wire a `failure` transition if set |

Outgoing: `export`.

## Writing `body`

- **No JavaScript.** `<script>` tags are stripped before the page renders — confirmed via
  `document.scripts.length === 0` in a live render. There is no client-side logic beyond what
  plain HTML5 gives you.
- **Native HTML5 validation is the only validation you get.** `required` on an `<input>`,
  `<select>`, or a radio group blocks the operator's button press and shows the browser's own
  validation bubble. There is no native "check at least one checkbox" constraint — see below
  for the workaround.
- **`<details>`/`<summary>` works with no JavaScript** and is the only progressive-disclosure
  option available — confirmed toggling correctly in a real render. Useful for a long list or
  a "show more detail" section without needing script-driven show/hide.
- **`variables` substitution is literal text replacement, not templating.** A `<!name!>`
  placeholder anywhere in `body` is swapped for the matching key in `variables` as plain text
  — there's no conditional/loop syntax, no escaping done for you. Build any body that varies
  per run (a device list, a count, a conditional section) in an upstream Jinja-rendering task
  first, escaping data with `| e`, and pass the fully-rendered HTML straight into `body`.

## Reading the result

- **The export is nested under the form's own name**, not flat: `{"form0": {<input name>:
  <value>, ...}}`. A downstream mapping/extraction task must read `export.form0` (or iterate
  every top-level key, to be safe) — reading the export's top level directly gets nothing.
- **A `body` with more than one `<form>` gets one export key per form, numbered `form0`,
  `form1`, `form2`, ... in document order.** Confirmed with a real 3-form page submitted
  through a live Work Center job: `{"export": {"form0": {"f0": "v0"}, "form1": {"f1": "v1"},
  "form2": {"f2": "v2"}}}`.
- **Giving a `<form>` an explicit `id` attribute renames its export key to that id instead of
  `formN`.** Confirmed the same way: a two-form page where the second form had
  `<form id="custom_form_name">` resolved to `{"export": {"form0": {...}, "custom_form_name":
  {...}}}` — the first (un-id'd) form still got the default `form0`, and only the id'd form's
  key changed. Use this for a multi-section body whose forms are logically distinct (e.g. a
  "site" section and a "notes" section feeding different downstream tasks) so the mapping task
  reads a stable name instead of a positional index that shifts if a conditionally-rendered
  section changes which form ends up at which position. Not tested: what happens if two forms
  share the same `id`.
- **Checkboxes always export the literal boolean `true`/`false`, regardless of their `value`
  attribute** — unchecked is `false`, and a `disabled` checkbox is omitted from the export
  entirely. Map with `== true`, not by comparing against whatever string you put in `value`.
- **No native "pick at least one" rule exists.** If the use case genuinely requires at least
  one item selected, accept the (possibly empty) export and route back to the same page via an
  `evaluation` + `revert` transition when nothing was picked. Make sure a legitimately-empty
  state (e.g. "no eligible devices found") renders different content and buttons, so the
  operator always has a way out — don't let an empty-selection loop become a real infinite loop.

## Where operators open it

Operators work this from the **Work Center app**, not Operations Manager's generic "Work"
button — Operations Manager's Active Tasks list shows a "Work Center" button that opens a new
tab at `/work-center/#/<workItemId>`. That `workItemId` is a field on the task record (`GET
/operations-manager/tasks/{iterationId}`) — **not** the task's own `_id`, which 404s against
this route.

## Self-contained images — ask before adding a logo, don't default to one

The whole `body` is a standalone document, rendered in a sandboxed `srcdoc` iframe with no
guaranteed path to load an external image over the network reliably. If a form genuinely needs
an image (an icon, a reference diagram, a customer's own logo), the reliable way to include it
is a base64 data URI embedded directly in the `<img src="data:image/png;base64,...">` — not a
hosted URL.

**This works for animated GIFs too, and they actually animate** — not just load as a static
first frame. Confirmed with a real 3-frame looping GIF (`data:image/gif;base64,...`) rendered
in a live Work Center job: screenshots of the same task taken ~600ms apart showed different
frames, proving the animation genuinely played rather than freezing on load. (A canvas
`drawImage`-based sampling approach gave a false negative here — it only ever read back the
first frame — so verify animation with real screenshots over time, not a canvas pixel-read.)

**This is an engineer-facing decision per delivery, never a default.** Don't add a company logo
or any branding to a generated form unless the engineer building the use case asks for it — if
they do, ask them for the actual image file(s) to embed, rather than assuming whose branding
(if any) belongs on an internal operator-facing form. Don't bundle any specific company's logo
as a shipped asset in this repo; this library's job is the embedding *technique*, not a brand
asset.

```html
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..." alt="Example" width="120">
```

## Worked example

A minimal task that asks an operator to pick zero or more flagged interfaces to exclude from a
change, then submit or decline the whole change:

```json
{
  "name": "InteractiveHTML",
  "canvasName": "InteractiveHTML",
  "location": "Application",
  "locationType": null,
  "app": "WorkCenter",
  "displayName": "Work Center",
  "type": "manual",
  "view": "/work-center/task/InteractiveHTML",
  "actor": "Pronghorn",
  "variables": {
    "incoming": {
      "header": "Confirm Interfaces to Change",
      "body": "$var.a001.renderedTemplate",
      "variables": {},
      "btn_success": "Submit",
      "btn_failure": "Decline Change"
    },
    "outgoing": { "export": null },
    "error": "",
    "decorators": []
  }
}
```

`displayName`/`actor` above are the exact values seen on every real `InteractiveHTML` task
inspected (9, across two delivered projects) — don't copy ViewData/ViewHTML's field values for
this task type; see the correction in `/builder-agent`'s manual-tasks section. There's no
`taskVersion`/`hostApp` on any of them either.

`$var.a001.renderedTemplate` is the output of an upstream `renderJinja2ContextWithCast` task
that builds the real `<html>...</html>` document — the interface list, checkbox `name`
attributes, and any conditional sections are all resolved there, before this task ever sees
them (see the literal-substitution note above for why).

Reading the result downstream — **the `export.form0` nesting is the same whether this task is a
workflow manual task or a FlowAgent `view` tool.** Confirmed in both contexts: a real completed
job's resolved task output (`{"export": {"form0": {"site": "...", "deviceList": "..."}}}`), and
a real completed agent session's tool-execution output (`{"export": {"form0": {"reason": "...",
"confirm": true}}}`, read as `output.export.form0.<field>`). `/flowagent`'s own "Human approval"
section previously documented the agent case as flat (no `form0`) — that was wrong and has been
corrected there in the same change that added this note.

```
query: obj = "$var.<taskId>.export", query = "form0"
  -> merge / evaluation keyed on each checkbox's `== true`
```
