<!--
================================================================================
HANDOFF TEMPLATE. This comment block is for YOU (Claude.ai, writing the doc).
It is NOT part of the output.

1. Fill every [PLACEHOLDER] with real, checkable content mined from the thread.
2. Copy Section 0 and Section 9 VERBATIM (Section 9 only needs the slug filled).
   They are the load-bearing parts: Section 0 forces verification before action,
   Section 9 is what makes the return trip to chat work later.
3. Delete every <!-- GUIDANCE --> comment (including this block) before delivery.
4. Pick the stage (greenfield vs existing repo). Shape Section 4 and the resume
   prompt to match, and DELETE the variant you did not use.
5. Target under ~1,500 words. Past that you are duplicating the repo or CLAUDE.md.
================================================================================
-->

# HANDOFF: [PROJECT NAME]

**ID:** HO-[slug]-[NNN] · **Date:** [YYYY-MM-DD] · **Stage:** [greenfield, no code yet | existing repo, files exist]
**Chain:** [none | supersedes HO-slug-002 | built on status report SR-slug-004 (YYYY-MM-DD)]

---

## Section 0: STOP, audit before you act

<!-- GUIDANCE: COPY VERBATIM. Do not edit, trim, or rephrase. -->

You are picking up a project that was designed or partially built in a different environment (a chat thread). This document is that environment's best understanding of the work. **Treat every claim in it as a hypothesis, not fact.** Your first job is to verify it against the actual repository before you write or change a single line.

**Do the audit in plan mode if your surface supports it** (CLI: Shift+Tab cycles modes; VS Code, Desktop, and web: the mode selector). The audit is read-only by definition.

Run these steps in order:

1. **Read this entire document first**, top to bottom, before touching anything.
2. **Read the project's persistent instructions.** Load `CLAUDE.md` if it exists. If the repo instead has an `AGENTS.md` (or `.cursorrules`, `.windsurfrules`), note it: Claude Code reads `CLAUDE.md`, not `AGENTS.md`, so those instructions are not in your context unless a `CLAUDE.md` imports them. Also check `.claude/rules/*.md` and this repo's auto-memory `MEMORY.md`. This handoff supplements all of them; where they state a convention, they win.
3. **Read the project log if one exists.** `.claude/context/LOG.md` and the newest file in `.claude/context/reports/` are the recorded history of this project and outrank this document wherever they disagree, because they were written with the repo in front of them.
4. **Open every file this document lists.** Do not trust the one-line summaries. If a referenced path does not exist, that is drift: record it.
5. **Confirm the toolchain is real.** Check that the stated language, framework, and versions are actually installed (`node --version`, `python --version`, the lockfile, whatever applies). A handoff written against Node 20 is a landmine on a machine running Node 16.
6. **Confirm the stated state is real.** Run the build. Run the tests. Run `git status` and `git log --oneline -15`. Compare what happens to what this doc claims works, is broken, or is stubbed.
7. **Report drift, then stop.** Before doing any work, tell the user plainly where document and reality diverge ("doc says X, repo actually does Y") and where they matched. Then **wait for the go-ahead.** Do not silently start coding off the back of the audit.

**Greenfield shortcut:** if the Stage above says no code exists yet, steps 3 to 6 collapse into one check: confirm the working directory is the one intended and the toolchain named below is installed. Surface any mismatch and wait for go-ahead.

---

## Section 1: What this is

<!-- GUIDANCE: One sentence of purpose, then 2 to 4 sentences of what it is. No history, no rationale. -->

**In one sentence:** [what this project is and what it is for].

[Short overview: what the thing does, who it is for, the shape of it.]

---

## Section 2: Why (motivation and constraints)

<!-- GUIDANCE: This is what lets the receiving agent reason well when reality diverges from the plan. If the thread never made a rationale explicit and you cannot infer it confidently, write [NEEDS USER INPUT: why X over Y?] rather than inventing one. -->

- **Motivation:** [why this exists, the problem it solves].
- **Constraints:** [hard limits: platform, budget, deadline, must run offline, no external deps].
- **Definition of success:** [what "done and good" looks like, concretely].
- **What it must NOT become:** [the failure mode being deliberately avoided].

---

## Section 3: Decisions, dead ends, open questions

<!-- GUIDANCE: Every consequential decision WITH its reason and the rejected alternatives. Then dead ends with verbatim errors so they are not re-walked. -->

**Decided:**
- [Decision], because [reason]. (Rejected [alternative] because [reason].)

**Dead ends (do not retry without new information):**
- [Approach] abandoned because [reason]. [Verbatim error in backticks.]

**Still open:**
- [Unresolved question the next session will hit.]

---

## Section 4: Current state

<!-- GUIDANCE: PICK ONE BLOCK. Delete the other. -->

<!-- ==== BLOCK A: EXISTING REPO ==== -->

**Stack:** [language, framework, key libs and versions].
**Entry point:** [where execution or reading should start].

**File inventory.** Path, rough size, what it does, and what is stubbed, broken, or half-done.

- `[path]` ([new/modified], [~lines]): [what it does]. [What is stubbed or broken.]

**What works right now:** [verified-working behavior].
**What is broken or incomplete:** [known-broken, with the symptom].

<!-- ==== BLOCK B: GREENFIELD ==== -->

**Files:** None yet.
**Intended stack:** [language, framework, key libs, and why, briefly].
**Planned layout:**
```
[project-root]/
├── [dir]/        # [purpose]
└── [file]        # [purpose]
```
**Concrete first build step:** [the single first thing to scaffold]. After scaffolding, run `/init` so Claude Code generates a starting `CLAUDE.md` from the new tree.

---

## Section 5: Non-goals

<!-- GUIDANCE: What a well-meaning agent might helpfully add that you explicitly do NOT want yet. -->

- [e.g. "No auth in Phase 1." "No mobile layout yet." "Do not add a database, flat JSON is intentional."]

---

## Section 6: Setup

<!-- GUIDANCE: Be literal. Name the working directory explicitly; if the user never said where the project lives, ask rather than invent. Anything needing credentials, a browser, a purchase, or a local install belongs to the USER. Everything else is exact commands for the agent. -->

**Working directory:** `[absolute path, or the repo slug for cloud sessions]`

**USER DOES (needs your hands, credentials, or a browser):**
1. [e.g. Create the GitHub repo `owner/name` (private).]
2. [e.g. `gh auth login` if not already authenticated.]
3. [e.g. Put `SERVICE_API_KEY` in `.env` at the project root. Value not in this doc.]
4. [e.g. Install [runtime] version [X].]

**CLAUDE CODE DOES (exact commands):**
```bash
[mkdir -p path/to/project && cd path/to/project]
[git init && git branch -M main]
[scaffold command]
```

**Do not touch:** [paths, files, or branches the agent must leave alone, and why].

---

## Section 7: Tooling the next session needs

- **Skills:** [any Claude Code skills this build assumes, including `project-status` for reporting back].
- **MCP servers:** [connectors needed].
- **CLIs and tools:** [e.g. `docker`, `gh`, an SDK].
- **Secrets (names only):** [e.g. "`OPENAI_API_KEY` in `.env`, value not included here"].

---

## Section 8: Pick up here

<!-- GUIDANCE: EXACTLY ONE concrete next action with acceptance criteria. -->

**Next action:** [one specific task].

**Acceptance criteria:**
- [Checkable condition 1, and how to verify it.]
- [Checkable condition 2.]

> Tip: hand these acceptance criteria to `/goal` so the session keeps working until they hold.

---

## Section 9: Close the loop (set this up before you finish the first session)

<!-- GUIDANCE: COPY VERBATIM, substituting only [slug] and the entry-0 content. This is what makes the paired /project-status skill work with zero setup later. -->

This project reports progress back to the chat thread that started it. Set the scaffold up now, in this first session, before doing feature work.

**1. Create the context directory:**
```bash
mkdir -p .claude/context/reports
```

**2. Confirm it will actually be committed.** Cloud sessions (Claude Code web, routines, Cowork) clone from GitHub and see only what is tracked, so an ignored `.claude/` makes this whole mechanism invisible there.
```bash
git check-ignore -q .claude && echo "PROBLEM: .claude is gitignored" || echo "ok"
```
If it reports a problem, replace the blanket `.claude/` rule in `.gitignore` with:
```
.claude/*
!.claude/context/
!.claude/skills/
```
A negation cannot re-include anything under an excluded directory, so ignoring `.claude/*` (the contents) rather than `.claude/` (the directory) is what makes the un-ignore work.

**3. Seed the log** at `.claude/context/LOG.md`:
```markdown
# Project log: [PROJECT NAME]

Append-only. Newest entries at the bottom. Never edit or delete a past entry;
corrections go in a new entry as `- correction: ...`.
One entry per working session. `/project-status` builds its reports from this file
plus live git facts, so anything not written here is likely to be lost.

Entry format:

## YYYY-MM-DD | session N | <cli | web | desktop>
- did: <what actually changed>
- decided: <decision> because <reason>
- rejected: <alternative> because <reason>
- broke/fixed: <symptom, and resolution if any>
- open: <unresolved question>
- next: <intended next action>

---

## [YYYY-MM-DD] | session 0 | chat
- did: project defined in Claude.ai; HANDOFF.md written (HO-[slug]-[NNN])
- decided: [top 2 to 3 decisions from Section 3, each with its reason]
- open: [anything from Section 3 "still open"]
- next: [the Section 8 next action]
```

**4. Append one entry at the end of every working session.** Cheap while the work is fresh, impossible to reconstruct later.

**5. When the user asks for a status update for chat, they run `/project-status`.** Do not hand-write a status report; the skill derives dates and iteration counts from git so they cannot be misremembered.

---

## Section 10: When this doc dies

This file is a bridge, not a permanent doc. After the first successful working session:

- Fold durable rules and conventions into `CLAUDE.md` (or a path-scoped `.claude/rules/*.md`). If the repo uses `AGENTS.md`, put them there and make sure `CLAUDE.md` imports it via `@AGENTS.md`.
- Durable learnings (build quirks, gotchas) need no manual copying: Claude Code's auto memory accumulates them into this repo's `MEMORY.md`.
- Then delete or archive `HANDOFF.md`. The project log in `.claude/context/` is the permanent record; this file is not.

---

## Resume prompt

<!-- GUIDANCE: Give the ONE variant matching the stage and DELETE the other. -->

<!-- ==== VARIANT 1: EXISTING REPO ==== -->
```
Read HANDOFF.md in the repo root and follow its Section 0 before doing anything
else. Audit the project against the doc in plan mode, report where the document
and the actual repo diverge, then stop and wait for my go-ahead. Do not start
coding until I confirm.
```

<!-- ==== VARIANT 2: GREENFIELD ==== -->
```
Read HANDOFF.md in this directory and follow its Section 0. This is a greenfield
project, no code exists yet, so confirm the working directory and toolchain match
what the doc expects, flag anything missing, then wait for my go-ahead before
scaffolding. Set up Section 9 as part of the first session.
```
