# writing-kit — Roadmap

## What this builds toward

writing-kit is the portfolio's writing system and conventions hub: a personal
voice calibrated to one person, plus the PRD templates and prompt library
(`globalrules`, `dailytask`, `codereview`) that every other repo runs on. It
builds toward a complete, self-checking toolkit — not just a voice to write in,
but the tools to verify a draft matches it and to reuse the voice everywhere it
is needed.

This file is the priority-ordered backlog. The `dailytask.md` prompt reads it
top-down: P1 before P2, with learning value and 1–2 hour scope as tiebreakers.
Update before every commit.

**Constraints live elsewhere.** Voice rules are in `VOICE.md`; working
norms are in `CLAUDE.md` and `prompts/globalrules.md`. Read those before picking
a task — this file lists *what*, not *how*.

## Current status (2026-11-11)

- **Phase:** Now (P1). Review gates shipped 2026-07-04 and wait on each gate firing once on real work. The README standard (`README-TEMPLATE.md`) was adopted 2026-11-02.
- **Next:** Watch the narrow re-run in `/adversarialreview` on its first real use (decision log, 2026-11-11).
- **Open decisions:** LICENSE files across the portfolio; whether the `context.md` reference in `feature-engineering-context.md` means `VOICE.md`; promote or retire `prompts/strategy-review.md`.
- **Blockers:** none.

---

## Now (P1)

### Review gates — grill-me at plan time, adversarial review before push
- **What:** Wire two claude-skills reviewers into the standing workflow as
  gates, not suggestions. Four pieces:
  1. **`prompts/adversarialreview.md`** — new `/adversarialreview` command.
     Thin wrapper that loads
     `C:\Projects\claude-skills\engineering-team\skills\adversarial-reviewer\SKILL.md`
     at runtime and runs it against the argument (`--diff <range>`, a file,
     or staged/unstaged by default). Thin on purpose — same
     runtime-loading choice as `voice-check.md` (see 2026-05-29 decision
     log): the SKILL.md in claude-skills stays the single source of truth.
     Add one entry to `sync-commands.ps1`'s `$commands` list (the
     deliberate one-line act, per the 2026-05-30 decision).
  2. **`prompts/dailytask.md`** — when the selected task is plan-shaped
     (design session, new feature, anything that would get a PRD or a
     plan-mode session), the task *starts* with a grill-me pass: load
     `claude-skills/engineering/grill-me`, walk the plan's decision tree
     one question at a time, lock the branches, then implement.
  3. **`prompts/globalrules.md`** — two gate lines. Plan side: major work
     gets grilled before the plan is approved. Push side: self-authored
     multi-commit work gets `/adversarialreview` before `git push`.
     "Major" = touched multiple files across layers, or anything that had
     a plan. The trigger boundary is *before push*, not per commit —
     per-commit is noise; one pass over a session's diff is the shape
     that works. *(Scope and timing later changed: decision log, 2026-11-01.)*
  4. **`CLAUDE.md` high-relevance skills list** — add both skills with
     triggers (`grill-me`: stress-testing a plan or design before
     building; `adversarial-reviewer`: before pushing self-authored work,
     or whenever a review felt too easy). Neither is listed today.
  Then run `scripts/sync-commands.ps1` and update the workflow-tooling
  table in the portfolio root `CLAUDE.md` (unversioned — manual edit).
- **Why:** 2026-07-03, banking-empire: an adversarial-reviewer pass over a
  four-commit refactor caught a financial-correctness bug (setup costs
  silently refunded via a stale React closure) that 100+ passing tests
  agreed with, because the tests encoded the author's own false premise.
  That is the self-review monoculture failing exactly as described, on a
  repo with good test discipline. The fix is structural: the reviewer that
  doesn't share the author's mental model has to be a standing gate, and
  its plan-time twin (grill-me) covers the failure class review can't —
  building the wrong thing cleanly. Skills that only fire when remembered
  don't fire.
- **Done when:** `/adversarialreview` is live in `~/.claude/commands` and
  listed in the sync script; `dailytask.md` and `globalrules.md` carry the
  gates; both skills appear in the CLAUDE.md high-relevance list; each
  gate has fired once on real work (the banking-empire UI pass is the
  natural first test — grill-me on its design session, adversarial review
  before its deploy).
- **Status (2026-07-04):** implementation shipped — all four pieces landed
  (`adversarialreview.md` created; `dailytask.md`, `globalrules.md`,
  `CLAUDE.md`, and `sync-commands.ps1` updated; sync run; portfolio
  workflow table updated). One path correction from the spec above: the
  grill-me SKILL.md actually lives at
  `claude-skills/engineering/grill-me/skills/grill-me/SKILL.md` (nested
  plugin layout), and the prompts reference that real path. Remaining for
  done: each gate fires once on real work.

### rewrite-in-voice.md — saved editing prompt
- **What:** A reusable prompt for the "rewrite this in my voice, keep all the
  facts, change structure and tone" workflow.
- **Why:** `CLAUDE.md` ("How to use") documents this exact workflow in prose, but
  it gets retyped every time instead of saved.
- **Done when:** `prompts/rewrite-in-voice.md` exists; it preserves every fact
  while restructuring; it names `voice-check.md` as the verify step.

---

## Next (P2)

### Workflow commands from the 2026-07-05 usage audit

A transcript audit (226 prompts, 13 sessions, Jun 4–Jul 4) found three
workflows that recur as ad-hoc prompts and should become live commands.
All three follow the sync-commands.ps1 promotion path (add to `$commands`,
add the portfolio workflow-table row, run the script) and are written
mechanically — exact commands, exact output shapes, explicit stop points —
so lower-cost models can run them reliably.

**portfoliosync.md — `/portfoliosync`**
- **What:** Read every active repo's `ROADMAP.md` and recent `git log`,
  then refresh the Portfolio status section of `C:\Projects\CLAUDE.md`
  (unversioned, manual edit) plus the Last-updated line. Report a diff-style
  summary of what changed per repo before writing.
- **Why:** The same aggregation has been done by hand at least three times
  ("update CLAUDE.md in Projects with the latest info from the roadmap
  files from all active projects," 2026-06-05, and again since). Every
  session that starts from a stale portfolio status pays for it.
- **Done when:** `prompts/portfoliosync.md` exists, is in the sync script,
  and one run produces a correct refresh reviewed against the repos.

**sessionclose.md — `/sessionclose`**
- **What:** The "pausing here" ritual as a command: save memory-worthy
  items from the session, state exactly where work stands, name the next
  task, end with the standard status block. Consider wrapping
  claude-skills' `handoff` skill (engineering/handoff) at runtime, same
  thin-wrapper pattern as /adversarialreview.
- **Why:** The close-out is currently prompted manually ("pausing here,
  leave any memories necessary," "what should be saved before /compact").
  A clean close is what makes the next session's pickup cheap — especially
  across models.
- **Done when:** `prompts/sessionclose.md` exists, is in the sync script,
  and a real session close runs through it.

**forkrefresh.md — `/forkrefresh`**
- **What:** The skill-library fork sync as a command: check drift via
  `gh api repos/dhoovDB/<repo>/compare/...`, fast-forward claude-skills,
  fetch/rebase/force-with-lease pm-skills (which carries local-only
  commits), verify, report. Force-push always requires explicit approval.
- **Why:** First done 2026-07-03 with discovery cost; recurs every few
  weeks by nature. The procedure is fully mechanical once written down.
- **Done when:** `prompts/forkrefresh.md` exists, is in the sync script,
  and one refresh cycle runs through it end-to-end.

### decision-memo.md — decision memo template
- **What:** A voice-aware one-pager template for communicating a decision: the
  call, why, what changes, what's needed.
- **Why:** The repo's stated purpose is writing for "when a specific person made a
  specific decision and is telling you about it" — yet `prd_template.md` is the
  only template that exists.
- **Done when:** `prompts/decision-memo.md` exists; it leads with the decision and
  follows the `VOICE.md` structure (point → why → data → so-what).

### exec-update.md — executive status update scaffold
- **What:** A scaffold for a status / stakeholder update that enforces the
  "executive audience: point + one data point + ask" rule.
- **Why:** `VOICE.md` defines the exec-audience rules in detail but
  provides no template that applies them.
- **Done when:** `prompts/exec-update.md` exists; output is point + one data point
  + ask, with everything else pushed to backup.

### Portfolio audit follow-ups (2026-11-02)

- [ ] **Archive this roadmap**. **What:** move finished decision-log entries
  that no longer constrain current work to `ROADMAP-ARCHIVE.md`, leaving a
  pointer. **Why:** the file is past the ~300-line limit in
  `ROADMAP-TEMPLATE.md`. **Done when:** under 300 lines, moved verbatim, as its own
  markdown-only commit.
- [ ] **Decide on `prompts/strategy-review.md`**. **What:** promote it to a live
  command (sync script entry plus workflow-table row) or retire it. **Why:**
  nothing references it and it is not in `sync-commands.ps1`. **Done when:** it
  is either live or deleted.
- [ ] **Resolve the `context.md` reference**. **What:**
  `feature-engineering-context.md` says to load it "alongside `context.md`", and
  no such file exists. **Why:** a dead pointer in a file other sessions load.
  **Done when:** the owner names the intended file and the line points to it.
- [ ] **Refresh the example output headers**. **What:**
  `examples/meridian-prd/output.md` cites `system_prompt.md` and
  `example_input.md` (the file is `input.md`), and
  `examples/NIM-explain/output.md` cites `voice.md`. **Why:** both predate the
  `VOICE.md` name, and `examples/` is treated as a test suite. **Done when:**
  both headers name current files.
- [ ] **LICENSE files across the portfolio**. **What:** pick a license and add a
  LICENSE file to each owned repo, this one included. **Why:** none of the owned
  repos has one, and one README already states MIT. **Done when:** each owned
  repo has a LICENSE file that matches its README.

---

## Backlog

Captured from the 2026-05-23 skill/prompt review so they aren't lost. Promote to
P-tier when ready.

- **email-reply.md** (P3 prompt) — voice-aware reply that respects the "verbal vs.
  written register" rules; uses the Gmail MCP.
- **personal-voice** (skill) — wrap `VOICE.md` as a loadable skill so any
  repo can pull the voice and generic skills defer to it.
- **define-then-translate** (skill) — the signature technical-definition →
  plain-language pattern, reusable beyond writing-kit.
- **stakeholder-update** (skill) — recurring exec/stakeholder update generator;
  gap in `pm-skills` (has `release-notes`, `summarize-meeting`, not this).
- **Reconcile** `prd_template.md` (writing-kit) vs `create-prd` (pm-skills) — pick
  a canonical one; have the other reference it.

---

## Decision log

*Project and architectural decisions live here. Changes to this repo's CLAUDE.md
are logged in CLAUDE.md, not here.*

### 2026-05-29 — voice-check.md loads VOICE.md at runtime, doesn't hardcode the rules

The first instinct on a voice-check prompt is to enumerate the banned words and
constructions inline. That makes the prompt thin and self-contained, but it
silently goes stale every time `VOICE.md` evolves — the prompt and the rubric
drift apart, and `examples/` (the test suite) stops catching real violations.
`voice-check.md` therefore re-reads `VOICE.md` fresh at the start of every run
and treats its own hard-fail / soft-flag lists as *derived* scaffolding from
the named sections. The prompt is thin glue; `VOICE.md` remains the single
source of truth. Same shape as the config-is-data / engine-is-rules pattern
the other portfolio repos use.

### 2026-05-30 — Source/destination filename parity + sync script

The slash-command source-of-truth (`prompts/`) and the live install
(`~/.claude/commands/`) were related by hand-copy and quietly disagreeing on
one filename: source held `daily-task.md` (hyphenated), destination held
`dailytask.md` (no hyphen, matching the `/dailytask` invocation). Working
fine until somebody touched the source name and the destination didn't
follow. Two changes lock this down:

- **`prompts/daily-task.md` → `prompts/dailytask.md`.** Rename via `git mv`
  so history is preserved. Source and destination filenames are now
  identical for all three live commands (`globalrules`, `dailytask`,
  `codereview`). No mapping needed inside the sync script — pure file copy.
  The one ROADMAP reference to `daily-task.md` (intro paragraph naming the
  prompt that reads this file) updated in lockstep.
- **`scripts/sync-commands.ps1`** is the canonical sync path. PowerShell
  (matches the user's primary shell); minimum behavior plus skip-if-identical
  via SHA-256 hash comparison (avoids spurious mtime updates; safe to run on
  any schedule). Promoting a new prompt to a live slash command means adding
  one entry to the script's `$commands` list — a deliberate one-line act, not
  a side-effect of having the prompt file exist.

The 2026-05-30 `VOICE.md` rename incident is the canonical case this prevents.
A regex sweep that morning silently missed seven backslash-escaped references
in `README.md` and `CLAUDE.md`; the live `/globalrules` install kept pointing
at the old filename until a manual re-sync caught it. With the script in
place, the sync step becomes muscle memory after any prompt edit.

### 2026-06-14 — VOICE.md author-leakage guard, self-violation cleanup, and product-management-philosophy.md split

A working session adding voice markers and tone rules surfaced three
structural problems in `VOICE.md`, fixed in order:

- **Author leakage.** The file leaned on Stephenson, Adams, and Twain
  throughout but never forbade them from reaching the output, and
  modeled the leakage in three in-instruction flourishes (the "42"
  hedge example, the Vogon-poem consequence close, the Total Perspective
  Vortex diligence close). Added a top-level "Keep the authors out of
  the output" guard; rewrote the three flourishes author-free; kept the
  technique-naming references (define-then-translate, the zoom-out
  "Stephenson move"); changed the Usage iteration dials from author
  names to techniques ("more absurdist / zoom-out / cut-to-the-bone").

- **Self-violations.** The file broke its own "no 'not X, it is Y'
  contrast" rule in five prose spots (Cagan x2, Test-and-learn,
  executive audience, humanity-first marker), all rewritten to state
  the stronger claim. Two em-dashes in the PM sub-headers went away
  with the restructure.

- **Redundancy.** The wonder/humor idea had spread across four
  overlapping passages; cut the duplicate "Wonder without performing
  it" marker, folded its one unique line into the Do-not prohibition,
  tightened two others, merged two near-identical brevity bullets, and
  dropped a repeated not-X scan from the Usage section.

**product-management-philosophy.md split.** The entire
Product-management-philosophy block (Reuse-over-rebuild, Davis, Cagan,
Test-and-learn, product-challenge) moved to a new
`product-management-philosophy.md`. The name is spelled out in full to
keep it from reading as *project* management. `VOICE.md` governs how you
write; `product-management-philosophy.md` governs what you decide to
build. The five-bullet bottom line is mirrored in both files; `VOICE.md`
keeps a pointer. `CLAUDE.md` and `README.md` file tables document the
new file and when to load which.

### 2026-06-14 — product-management-philosophy.md: founding sources added

Built out the new file with three named sources behind the product
philosophy, each parsed from material the user supplied and distilled
into the file's voice:

- **Lean Startup (Eric Ries).** Build-Measure-Learn, the MVP, validated
  learning, pivot-or-persevere, and the "should we build this" reframe.
  Placed before Test-and-learn, which was trimmed of the
  smallest-experiment and output-is-motion lines that Lean Startup now
  covers.
- **First-principles thinking.** Reason from what is true, break the
  goal into levers, question each, go to the source. The Five Whys
  (parked from Lean Startup) folded in as the "keep asking why until you
  hit the floor" move. Placed after Reuse-over-rebuild with a one-line
  bridge: reuse is the default, first principles pressure-tests it.
- **The 4 Disciplines of Execution (4DX).** The execution phase the doc
  lacked: one or two WIGs, lead measures, a scoreboard, a weekly
  cadence, all against the whirlwind. Placed last, capping the arc that
  runs from thinking through deciding and validating to executing.

The mirrored five-bullet bottom line gained two bullets (Lean Startup
folded into the hypothesis bullet; 4DX lead measures added) and stayed
in sync across `product-management-philosophy.md` and `VOICE.md`.
First-principles got no bottom-line bullet, to hold the BLUF lean.

### 2026-09-27 — /codereview skipped for markdown-only commits

`globalrules.md` "Before every commit" gains an exception: commits that
touch only `.md` files skip /codereview. Its architecture, security, test
and breaking-change checks have nothing to inspect in prose. The
commit-discipline check (one logical change, ROADMAP updated) still
applies. Prompted by a ROADMAP-only decisions commit in
feature-pipeline-skill.


### 2026-10-05 — Status block: compact, and only when something changed

The end-of-reply status block had become the hardest part of each reply to
skim: four long labels, full paths, and present even when nothing changed.
New rule in `globalrules.md` (and the global `~/.claude/CLAUDE.md`): four short
fields (`Files` / `Roadmap` / `Git` / `Next`), one line each, file names not
paths, and shown only when the turn wrote files, committed, pushed or finished
a task. The truthfulness rule (never claim an unrun write or push) is
unchanged.

### 2026-10-10 — ROADMAP template: Current status section, size limit

A check of `ROADMAP-TEMPLATE.md` against spec-driven development practice
(spec-kit, Kiro) found two changes worth making for this portfolio:

- **`## Current status` is now required**, right after "What this builds
  toward": four one-line fields (Phase, Next, Open decisions, Blockers),
  rewritten in place on each roadmap commit. Repo state was split between each
  ROADMAP and long entries in the untracked portfolio `CLAUDE.md`, which had
  already drifted. The ROADMAP section is now the single home for it.
- **Size and archiving rule:** past about 300 lines, finished phases and
  decision entries that no longer constrain current work move verbatim to
  `ROADMAP-ARCHIVE.md`, leaving a pointer. At the time, four roadmaps were
  over 470 lines (banking-empire 1,043).

Considered and not adopted: spec-kit's per-feature `spec.md` / `plan.md` /
`tasks.md` (plan mode, grill-me and approval stops already cover it), formal
acceptance-criteria syntax such as EARS ("Done when" plus evaluator-first is
already testable), and a constitution or `AGENTS.md` file (`/globalrules`
fills that role). rct2-agent-eval adopts the status section first.

### 2026-11-01 — `/adhocstay` lives here, though it serves one repo

`/adhocstay` is the runbook for recording an off-platform stay on the STR Host
Dashboard. It's specific to `str-host-assistant`, but that repo gitignores
`.claude/`, so a repo-level command wouldn't be versioned, and it would only load
in sessions opened in that folder. Keeping it in `prompts/` gives it version
history and makes it available from any session. The prompt only drives
`scripts/adhoc-stay.ts`; the logic stays in that repo.

### 2026-11-11 — `/adversarialreview`: narrow re-run, and the PR as the trigger

The gate's first real use was a markdown-only branch in a private repo: one
full review and one re-review, about 430,000 tokens, both BLOCK. Every catch
that mattered came from running something. The cost came from two rules: the
re-review read the whole branch again, and each persona had to find something,
which produced 16 findings of which 10 were deferred. The final fixes then
merged with no review, because the prompt both required a review of changed
content and let the owner proceed after a second BLOCK.

Four changes:
- **A re-run is narrow.** It covers only the diff since the reviewed content,
  runs every fact the diff changes, has no per-persona minimum, and may return
  CLEAN with no findings. It gets the whole previous report, so the author
  cannot choose which findings are checked, and a hunk that answers no finding
  is reviewed in full. This makes the last check cheap enough not to skip.
- **Any change after any verdict gets a re-run** before it reaches the default
  branch, unless the owner waives it. After a second BLOCK the owner chooses:
  proceed, fix with one more re-run, or fix and waive it.
- **The trigger is the pull request** (before it opens, or before merge if it
  is already open), or a push to the default branch when there is none.
  "Before `git push`" could not apply to cloud sessions, which push to a work
  branch to save their work.
- **Every report is kept:** in full in the pull request, or, with none, as one
  line per finding in the commit message. Only the owner defers a finding.

An audit of that session (2026-11-11) is the source. The first review of this
change returned BLOCK: the PR trigger let later pushes through, changes after
a CONCERNS or CLEAN verdict had no rule, and the re-run trusted the author for
its label and its list of findings. The first three bullets carry the fixes.
The re-run returned CONCERNS; its wording fixes (the default after a third
BLOCK, saving uncommitted state before a first run, what "covered content"
means) went in without another re-run, by the owner's waiver.

### 2026-11-01 — `/adversarialreview` runs in a fresh agent, with hard cases

An independent reader kept finding wrong fixes in a private repo's reference
files that had passed review in the session that wrote them, on the same model.
The review's position was the cause: the author and the reviewer shared one
context, and the checks asked whether stated claims held, not what input would
break them. No existing gate covered this work: `/codereview` exempts markdown,
and draft commits reach the remote before an owner stop.

`/adversarialreview` now runs in a fresh agent without the author's account of
what was tested, and tries each changed instruction on hard cases. Its scope is
a closed list: multi-commit work, `prompts/`, any `SKILL.md` and `references/`.
Tasks that touch only `ROADMAP.md` or `CLAUDE.md` do not count, and a diff that
changes no instruction, fact, number or path skips it, because a gate that fires
on everything gets dropped (one run cost about 5 minutes and 168,000 tokens on a
50-line diff). It runs before an owner review stop if the plan has one, otherwise
before push, so a late verdict cannot reopen approved work.

Both runs on this change's own drafts returned BLOCK. They found real errors: the
prompt told the reviewer to spawn a reviewer, and then let an author route to
self-review. But personas must always find something, and the skill's promotion
rule turns ordinary warnings into criticals, so the gate would rarely clear on
its own. So in markdown a finding is CRITICAL only if following the text literally
gives a wrong result or defeats the gate, and a second BLOCK goes to the owner.
The owner accepted the second BLOCK's fixes without a third review, so the final
wording has had no fresh review.

This moves an existing gate and adds no command. A fresh reader also misses
things, so it does not replace an eval harness where one can be built.

### 2026-11-02 — README template; Tech stack section required

A portfolio audit found every README handling its stack differently: a "Built
with" list in one, a one-line "Stack:" in another, nothing in two, and a
placeholder in one. `README-TEMPLATE.md` now sets a README spine the same way
`ROADMAP-TEMPLATE.md` does for roadmaps: fixed headers, a free product body, and
a required `## Tech stack` table with a fixed row vocabulary. Major versions only,
no counts, and every service the code calls is named, including the model ID for
LLM calls.

`globalrules.md` carries one rule under Commit discipline: a commit that changes
a manifest, a lockfile, or the file that sets a model ID checks the Tech stack and
updates it when a listed choice changed. That is the rule that keeps the table
true, so it sits where every session reads it. Forks keep
their upstream READMEs, and archived repos get a short archive notice instead of
the template.

Considered and not adopted: a fixed position for every section (the existing
READMEs order them differently, and the template changes structure while leaving
prose alone), and listing patch versions (they go stale on every dependency bump).

---

## Completed

- [x] **voice-check.md — run examples/ as a test suite** (2026-05-29) —
      `prompts/voice-check.md` lives in the prompt library. Loads `VOICE.md`
      at runtime, scans for hard-fail constructions (`not X but Y`, em-dashes,
      "very", filler words, throat-clearing openers, hedging, buried point)
      and soft flags, quotes offending sentences in full, names the rule and
      its `VOICE.md` section, and recommends a next step. Pairs with the
      forthcoming `rewrite-in-voice.md`. See the 2026-05-29 decision log entry
      for the runtime-loading choice.
- [x] **Portfolio audit and README-TEMPLATE.md** (2026-11-02) — audited every
      repo on the account for consistency, added `README-TEMPLATE.md` with a
      required Tech stack section, and applied it to each project README. See the
      2026-11-02 decision log entry.

---

*Last updated: 2026-11-11 (`/adversarialreview` narrow re-run and PR trigger)*
