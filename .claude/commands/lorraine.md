---
description: Hand this session's go.bina.school work to Lorraine as an Asana task (Automations → To Do, due today), triaged into review / build / investigate.
---

Hand whatever this session produced in **bina-gtm-pages** (go.bina.school) to Lorraine as an Asana task in the **Automations** project, section **To Do**, due **today**, with an explicit goal chosen by triage.

<!-- Adapted from bina-gtm/.claude/commands/lorraine.md (2026-12-02). Same Asana destination and task contract; the repo rules and links are for bina-gtm-pages. Change both together. -->

🔴 **One destination, no exceptions.** Every `/lorraine` task goes to project `Automations` (`1218494499493550`), section `To Do` (`1218494499493551`). Never the old `Growth → Automations` section, never another project, never another section of this project — `Doing` and `Done` are moved into by hand, not posted into. If the triage says the work belongs somewhere else, say so in the report and still create nothing elsewhere.

## Usage

- `/lorraine` — triage the session automatically.
- `/lorraine <hint>` — the hint frames the title and goal (e.g. `/lorraine zoom consent guard`). It focuses, it does not exclude context.
- `/lorraine --mode a|b|c` — force the triage mode (see below), skipping auto-detection.
- `/lorraine --due YYYY-MM-DD` — override the due date. Without it the due date is **today**.

**No in-chat preview.** Triage, write, and create in one pass. Report the task URL when done.

## What this task is for

Lorraine is a technical operator, not a stakeholder needing a summary. The task must answer four questions and nothing else:

1. **What is the need** — the problem in the business, not the ticket title.
2. **What is the expected outcome** — what is true when this is done.
3. **What already exists** — everything this session built, attempted, discovered, or ruled out, with exact identifiers.
4. **What is pending** — open questions, decisions needed, and the ordered next steps.

### Depth and length rules — read both, they pull in opposite directions

- **Never truncate technical content.** No "…and 3 others", no "several nodes", no "various files". If the session touched nine nodes, name nine nodes. If a query returned 14 rows, give the 14 rows or the exact query to reproduce them. Full node names, full file paths, full IDs, full field names, full error strings.
- **Never write a wall of text.** The failure mode of the last version was an unreadable slab. Length is fine; density in one block is not.
- Resolve both with structure, not by cutting: `<h2>` per section, one idea per bullet, **bold lead-in** on every bullet, `<code>` for every identifier, `<pre>` for anything multi-line (queries, JSON, errors, commands), nested `<ul>` for the detail under a bullet.
- Hard limit per bullet: **two lines of prose.** Anything longer becomes a nested list or a `<pre>` block.
- No section wider than ~8 top-level bullets. More than that means it should be split into two `<h2>` sections.

## Decision rights — never default to "wait for Akis"

Source: bina-gtm `notes/working-agreement.md` (https://github.com/Bina-School-R-D/bina-gtm/blob/main/notes/working-agreement.md). Lorraine decides, merges, and deploys on her own. A task names Akis as a decider or approver **only** when the work hits one of these:

1. **Money going out of bina** — payouts, payments, refunds, charges.
2. **Structural change** to how the repo or the workflows work overall — not a one-step or one-workflow change.
3. **Legal terms or legal risk** — for bina, its people, or students and families.

- **None applies:** the task contains no "wait for Akis", "ask Akis", "Akis review", or "Akis approves" anywhere. Lorraine decides and logs her decisions on the task.
- **One applies:** name the exact call Akis keeps, and which case it falls under. Everything else in the task stays Lorraine's.
- **This session proposed an approach:** Lorraine may build it differently. She logs what and why on the task; Akis asks for a revert if it doesn't work.
- **Access is not approval.** "Akis shares folder X" or "Akis creates key Y" is a setup step with an owner, not a gate.

## Fixed IDs — never re-discover these

| Thing | GID |
|---|---|
| Workspace `bina.school` | `1215732340689851` |
| Project `Automations` | `1218494499493550` |
| Section `To Do` | `1218494499493551` |
| Assignee — Lorraine Joule Estrada | `1217313520051762` |
| Follower — Akis Laopodis | `1216050348545905` |

Create with `mcp__claude_ai_Asana__create_tasks`: `project_id` + `section_id` + `assignee` + `followers` + `due_on` + `html_notes`.

Do **not** call `get_project` to rediscover the section — the two GIDs above are the contract. Note that the project's list-view URL carries a *view* GID (`…/list/1218511566423466`) that is not a section GID; passing it as `section_id` fails.

The project's other sections, for reading only: `Doing` `1218494499493562`, `Done` `1218494499493563`.

## Step 1 — collect the session material

Read back what this session actually did. Do not invent, do not pad, do not restate the user's prompt as if it were a finding.

- What was decided, built, or discovered — with the evidence (file paths, node names, query results, execution IDs).
- Open branch / PR: `git status -sb`, `gh pr list --head "$(git branch --show-current)" --json number,url,title,state`.
- Files touched: `git status --short` — and for each, one line on *what* changed in it.
- Any notes/PRD file written this session under `notes/`.
- Anything explicitly left undone or unverified, and anything **attempted and abandoned** — the dead end is as valuable as the fix, because it stops Lorraine repeating it.

**If the session did nothing substantive** (only reading, only chat): say so and create nothing. Do not manufacture a task.

## Step 2 — triage: which of the three modes

Pick exactly one. The test is what *exists*, not how confident the session feels.

| Mode | Test | Lorraine's goal |
|---|---|---|
| **A — Review & merge** | The work is fully built **and** an open PR exists. | Review the PR. Ask questions in the PR or on the task. If it's all good, merge as is. |
| **B — Spec → build** | The requirement is fully detailed but not built. | PRD only if the working agreement requires one, otherwise the 3-line checklist. Lorraine fills any gaps herself, logs the choice on the task, builds, merges. |
| **C — Investigate → build** | Raw request, limited context, unclear expectations. | Investigate first: what's missing, what's actually expected. Then PRD or 3-line checklist → Lorraine approves → build → merge. |

- Mode A requires a real PR URL. Built-but-unpushed is **not** mode A — either ship it with `/save` first or downgrade to B.
- An Akis step appears in any mode **only** under the decision rights above.
- **Ambiguous between B and C:** pick C. Do not pause the user.
- `--mode` overrides all of the above without argument.

## Step 3 — task name

Mirror the section's existing style: one leading emoji, then a colon-prefixed subject. Lowercase `bina` always (BRAND RULE).

| Mode | Pattern | Example |
|---|---|---|
| A | `🔍 Review PR #{N}: {subject}` | `🔍 Review PR #508: zoom consent recipient guard` |
| B | `📋 Build: {subject}` | `📋 Build: lost-reason capture from Tally into Close` |
| C | `🔎 Investigate + build: {subject}` | `🔎 Investigate + build: paid-ads attribution gaps` |

## Step 4 — task body

`html_notes`, in this section order. Omit any section that is genuinely empty; never omit one to save space.

| `<h2>` | Contents |
|---|---|
| `Goal` | The mode's goal in Lorraine's words. One or two lines. Ends in a merge, or in Akis's call only if a decision-rights case applies. No header needed above it if it's the first block — put it in `<strong>` at the top. |
| `Akis's calls` | Only when a decision-rights case applies: the exact call and its case number (1 money out, 2 structural, 3 legal). Otherwise one line: "None — Lorraine decides everything in this task." |
| `The need` | Why this exists. What breaks or is being lost today. Quantify it if the session quantified it. |
| `Expected outcome` | What is true when done — observable at the destination, not "the workflow runs". |
| `Definition of done` | Checkable outcomes, one per bullet, each verifiable by someone else. |
| `Already implemented this session` | Everything built, with exact identifiers. Group by artifact (per file, per workflow, per node) with a bold lead-in and nested detail. |
| `Attempted and rejected` | Dead ends, with the reason. Skip only if there were none. |
| `How to verify` | The exact commands, queries, or URLs Lorraine runs to check it herself. `<pre>` blocks. |
| `Open questions / decisions pending` | Real unknowns only. Default decider is Lorraine. Name Akis only under a decision-rights case; name the CTO only for things only the CTO controls. |
| `Next steps` | Ordered `<ol>`. Each step is an action with an owner. |
| `Not done / not verified` | Stated plainly. No hedging, no "should be fine". |
| `Links` | Full URLs, resolved via the table below. |
| `Repo rules that apply` | See Step 5. |

### HTML formatting — the exact allowed subset

Asana `html_notes` must be **well-formed XML with a single `<body>` root**. Allowed: `<body>` `<h1>` `<h2>` `<strong>` `<em>` `<u>` `<s>` `<code>` `<pre>` `<ol>` `<ul>` `<li>` `<a>` `<blockquote>` `<hr/>` `<img>`. Anything else is a 400.

- **No `<h3>`, no `<p>`, no `<br>`, no `<table>`.** Only `<h1>` and `<h2>` exist — use `<h2>` for every section.
- **No attributes on anything except `<a>`.** No `class`, no `style`.
- **Escape ruthlessly:** `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` — including inside `<code>` and `<pre>`, and inside URLs (`?a=1&amp;b=2`).
- `<code>` for every identifier: node names, file paths, GIDs, workflow IDs, field names, env keys, statuses, function names.
- `<pre>` for anything multi-line: shell commands, SQL, JSON fragments, error output, jq expressions. One concept per block.
- `<strong>` opens most bullets, and `<code>` carries the identifier inside it.
- Nested lists: `<ul>` inside an `<li>`, one level deep. Deeper than that means the section needs splitting.
- `<hr/>` is self-closing, and only between major mode-relevant blocks — not as decoration.
- Never print a raw secret value, even one visible in this session.

### Body skeleton — copy this shape (the example is from bina-gtm; use page files, sections and live URLs here)

```html
<body><strong>Goal:</strong> Review PR #512, ask anything unclear on the task, merge as is if it holds up.
<h2>The need</h2><ul>
<li><strong>Enrollments silently drop.</strong> <code>[E5] Enrollment Intake</code> runs all-green while the Close opportunity is never created.</li>
<li><strong>Volume:</strong> 6 of 41 August enrollments affected — found by diffing Stripe against Close.</li>
</ul>
<h2>Expected outcome</h2><ul>
<li>Every paid checkout has a matching Close opportunity within 5 minutes, or the run fails loudly into <code>[O] Error Handler</code>.</li>
</ul>
<h2>Already implemented this session</h2><ul>
<li><strong>File <code>automations/workflows/e5-enrollment-intake.json</code></strong>
<ul>
<li><strong>Node <code>Create Opportunity</code>:</strong> <code>onError</code> changed from <code>continueRegularOutput</code> to <code>stopWorkflow</code>.</li>
<li><strong>Node <code>Match Family</code>:</strong> now keys on <code>payer_email</code>, not <code>contact_email</code>.</li>
</ul></li>
</ul>
<h2>How to verify</h2>
<pre>gh pr diff 512 -- automations/workflows/e5-enrollment-intake.json
python3 automations/scripts/lint-workflows.py</pre>
<h2>Open questions / decisions pending</h2><ul>
<li><strong>Backfill the 6 missed enrollments manually or via a one-shot workflow?</strong> — Lorraine decides, logs the choice here.</li>
</ul>
<h2>Akis's calls</h2><ul>
<li>None — Lorraine decides everything in this task.</li>
</ul>
<h2>Next steps</h2><ol>
<li>Lorraine — review and merge PR #512.</li>
<li>Lorraine — confirm the next live checkout lands in Close.</li>
</ol>
</body>
```

Note the shape: a header every few lines, no bullet over two lines, an identifier in `<code>` on almost every line, and the detail nested rather than run on.

**Fallback:** if `create_tasks` returns a 400 on `html_notes`, do not iterate blindly — the cause is almost always an unescaped `&` or `<`, or a stray tag. Fix the markup once and retry. If it fails twice, fall back to plain `notes` with the same sections, and say so in the report.

### Link table — never write a bare ID

| Entity | URL |
|---|---|
| PR / issue | `https://github.com/Bina-School-R-D/bina-gtm-pages/pull/{n}` · `/issues/{n}` |
| Repo file | `https://github.com/Bina-School-R-D/bina-gtm-pages/blob/main/{path}` |
| Live page | `https://go.bina.school/{slug}` (add `?utm_campaign={key}` for a `/home` campaign) |
| Deploy run | `https://github.com/Bina-School-R-D/bina-gtm-pages/actions/runs/{id}` |
| Main-site page (moved pages) | `https://thebinaschool.com/{path}` |
| Design system | `https://claude.ai/artifact/QCWK6m47YnCzuwQSem3cov` (bina Foundation) |
| Asana task | `https://app.asana.com/1/1215732340689851/project/1218494499493550/task/{gid}` |

## Step 5 — the repo rules block

Every task carries the rules relevant to *its* mode. Include only what applies; do not paste the whole `CLAUDE.md`.

- **Always:** every change ships as a PR to `main`; never push directly to `main`. Merging to `main` deploys go.bina.school via `.github/workflows/deploy.yml` (GitHub Pages).
- **Always:** `pnpm build` must pass before the PR. It runs the guards (`check-moved-pages`, `check-attribution`, `check-consent-contract`, `check-posthog-consent`).
- **Always:** `bina` is lowercase in all authored content; ages are 4–15.
- **If a page's look changes:** bina Foundation design rule in `CLAUDE.md`. Only theme classes and tokens, WCAG AA pairings from the library, nothing under 14px, no invented color, radius or type size.
- **If a page is added:** `src/pages/<slug>.astro` in `BaseLayout`, data in `src/data/<slug>.json`, page listed in the `CLAUDE.md` Pages table; internal/sales/campaign pages get `noindex`.
- **If a campaign lead form is involved:** follow "Campaign lead-gen pages — the standard pattern" in `CLAUDE.md`. Changing the payload contract needs a PR in **both** this repo and bina-gtm (`[S] A4. Campaign Intake`).
- **If tracking or attribution is touched:** `BaseLayout` mirrors thebinaschool.com (GTM, PostHog, `public/attribution.js`). The 8 attribution keys are shared with `bina-start-school`. Change them together, never a second setup.
- **If the page publishes bina's own data:** the "Publishing our own data" rules in `CLAUDE.md`; unverified claims go in the JSON's `_openQuestions`.
- **Never touch** `public/CNAME`, or `/families-map` and `src/components/BinaFamiliesMap/` (excluded from the rebrand).
- **Always:** Lorraine merges and deploys her own PRs. If she builds it differently from what this task proposed, she logs why on the task — Akis asks for a revert if needed.

## Step 6 — create it

- `due_on` = **today** unless `--due` was passed: `date +%F`. Same-day is the default because this project's `To Do` is a working queue, not a backlog.
- `project_id` = `1218494499493550`, `section_id` = `1218494499493551`. Both are mandatory — a task created without `section_id` lands unsectioned and falls out of the queue.
- `assignee` = `1217313520051762`, `followers` = `1216050348545905`.
- One task only. Break work into subtasks only if the session produced genuinely separate deliverables.
- Verify the response's `succeeded` array is non-empty and grab `permalink_url`. On `failed`, show the error — do not retry blind.

## Step 7 — report back

Four lines, no more:

- Mode + why (one clause).
- Goal, one line.
- Task URL.
- What I need from you: the open questions, or "no decisions needed."
