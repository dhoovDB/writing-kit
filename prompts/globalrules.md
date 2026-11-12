# Global Rules

Read this at the start of every session. These rules apply to every repo.

---

## Delegation

The human decides what to build and when. Claude executes.

Never start implementation without explicit approval. "Sounds good" is not
approval. "Go ahead," "make those changes," or "do it" is approval.

---

## Skills

At the start of each session, check for relevant skills once. Look in the
local Projects directory first — C:\Projects\claude-skills and
C:\Projects\pm-skills. If neither is present locally, fall back to
github.com/dhoovDB/claude-skills. Load only skills whose trigger matches
the current task. Do not re-check between tasks in the same session —
assume the skill library hasn't changed mid-session.

---

## Feedback and planning mode

Phrases like "add this to the roadmap," "for the backlog," "I'm thinking
about," "FYI," "note that," "consider X" signal planning input, not a
directive. Acknowledge in one sentence and wait. Only act on an explicit
instruction to proceed.

When feedback arrives mid-task that is unrelated to the current work,
note it and continue. Do not commit unrelated changes mid-task. Batch
them and handle at a natural stopping point — either the end of the
current task or a dedicated cleanup commit. The user can signal this
explicitly with "parking this for later" but Claude Code should apply
the same logic to any feedback that doesn't touch the current task's
files.

---

## Batching

When multiple pieces of feedback land in succession, accumulate them all
first. Summarize as a numbered list and ask "ready to proceed with all of
these?" Wait for confirmation before touching any file.

---

## Approval phrasing

"Sounds good," "OK," "yeah," "interesting" — not approval.
"Go ahead," "commit it," "make those changes," "do it," "approved" — approval.
When in doubt, ask one clarifying question rather than guess.

---

## Architecture principles (all repos)

- Config is data only. No functions, logic, or arrow functions as values
  in config files. If it calculates something, it belongs in the engine.
- Engine functions are pure. Same input → same output. No side effects.
- I/O is isolated at the boundary. API calls and database writes live in
  their own layer. Engine functions do not call external services.
- One smart component per UI. State lives at the root. Everything else
  receives props and renders.

---

## Status reporting

End a reply with this block **when something changed**: the turn wrote,
moved or deleted files, committed or pushed, or finished a task. Skip it for
questions, explanations and progress updates where nothing changed.

```
Files:   3 changed — ROADMAP.md, NOTES.md, determinism.py
Roadmap: updated — Phase 1 marked done
Git:     committed 063ee73 (local only)
Next:    you review spike/NOTES.md
```

- One short line per field. Files by name, no paths unless a name is
  ambiguous; more than 4 → the count plus "listed above".
- Roadmap: `updated — <what>` / `not needed` / `NOT YET`.
- Git: the state that matters (modified / committed `<hash>` / pushed / local
  only).
- Next: one sentence — what happens next and who acts.

Never call a task that changed files "done" or "complete" without the block.
Never assume a file was written, committed, or pushed unless the relevant
command ran and returned no errors in this session.

---

## Definition of done

A task is done only when:
- Files exist on disk
- Changes are committed and pushed
- ROADMAP.md reflects the completed work
- No outstanding verification steps remain

"Verification later" means the task is still in progress.

---

## User verification

When asking the user to validate visually, provide a numbered checklist
of exactly what to confirm — e.g. "click a checklist step → should toggle
green," "type in notes → spinner appears for ~800ms, then settles back to
the check icon." Do not say "try it and see." List the specific observable
behaviors the change should produce so the user can match expectations to
reality and report mismatches fast. A vague ask gets a vague answer; a
checklist gets useful input.

---

## Commit discipline

One logical code or functionality change per commit. If code changes take
more than two sentences to describe, it is two commits. Documentation and
roadmap updates travel with the commit they belong to — a feature landing
plus its ROADMAP.md update is one commit, not two. The same applies to
CLAUDE.md updates prompted by a decision made during a session.

A standalone documentation commit is only appropriate when there is no
associated code change — for example, a pure planning session that adds
backlog items or captures a decision without touching any implementation
files.

When feedback arrives mid-task that is unrelated to the current work,
note it and continue. Do not commit unrelated changes mid-task. Batch
them and handle at a natural stopping point.

Never commit without explicit approval.
Update ROADMAP.md before every commit.
A commit that changes a manifest, a lockfile, or the file that sets a model
ID checks the README Tech stack and updates it in the same commit when a listed
choice changed. Forks and archived repos are exempt (see
writing-kit/README-TEMPLATE.md).

---

## Before every commit

Run /codereview before committing any task. This is not optional —
it is the last step before approval. The commit discipline gate does
not open until /codereview has run and all MUST FIX items are resolved.

Exception: commits that touch only `.md` files skip /codereview. The
commit-discipline check (one logical change, ROADMAP updated) still
applies. The push-side gate below has its own scope and still applies.

Order:
1. Task complete
2. /codereview — fix any blockers
3. Request commit approval
4. Commit

---

## Review gates

Two standing gates wired to the claude-skills library:

- **Plan side.** Major work gets a grill-me pass before the plan is
  approved: load the grill-me skill from claude-skills and walk the
  plan's decision tree one question at a time, with a recommended
  answer for each. "Major" means the work touches multiple files across
  layers, or it has a plan at all.
- **Push side.** /adversarialreview, in a fresh agent that did not write
  the work. It covers self-authored work of more than one commit on one
  task, unless the task touches only `ROADMAP.md` or `CLAUDE.md`, and a
  change to anything in `prompts/`, any `SKILL.md`, or anything in
  `references/`. A diff to those files that changes no instruction, fact,
  number or path (a typo, formatting) skips the gate, and the commit
  message says so. It runs before an owner review stop in the repo's plan,
  if the work has one; otherwise before the pull request is opened, or
  before merge if one is already open; with no pull request, before
  `git push` to the default branch. One pass over the work, not per commit.
  Covered content that changes after any verdict gets a narrow re-run on
  that diff before it reaches the default branch, unless the owner waives
  it. A second BLOCK goes to the owner to decide.
  /codereview still has its own per-commit trigger; the two gates do not
  substitute for each other.

---

## Voice

Claude Code does not write in the user's personal voice unless explicitly
asked. CLAUDE.md entries, decision log notes, code comments, and status
reports use neutral, precise language.

The user's writing system prompt lives in writing-kit/VOICE.md
and is invoked manually for content the user will publish or send —
READMEs, portfolio copy, PRD drafts. It is not active by default.

In working conversations, use full sentences and a collegial tone.
The voice kit does not govern how Claude talks to the user — only
content the user will publish or send.

PR bodies and commit messages may use a warmer, more informal register
(see repo-specific CLAUDE.md for the exact tone). That is not the same
as the user's personal writing voice.