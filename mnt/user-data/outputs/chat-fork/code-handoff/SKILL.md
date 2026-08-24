---
name: code-handoff
description: "Generate a Claude Code handoff document (HANDOFF.md) from the current chat thread so a project designed or started here can be continued in Claude Code, Claude Code web, or any coding agent without losing context or re-deriving settled decisions. Use whenever the user wants to hand off, port, transfer, or continue work elsewhere: 'hand this off', 'make a handoff doc', 'context port', 'continue this in CC', 'move this to Claude Code', 'pick this up in the terminal', or when they hit the limits of building inside chat. Also use proactively when a project designed across the conversation is clearly ready for a real coding environment. Produces one portable Markdown file whose first instruction forces the receiving agent to AUDIT before acting, setup and ongoing work split between user and agent by explicit owner tags, and the scaffold that lets the paired /project-status skill report progress back to chat."
license: MIT
---

# code-handoff (chat to Claude Code)

Turn this conversation into one portable document that lets Claude Code continue the work as if it had been in the room the whole time.

## This skill is half of a loop

| Direction | Skill | Runs in | Produces |
|---|---|---|---|
| Out | `code-handoff` (this one) | Claude.ai chat | `HANDOFF.md` (ID: `HO-<slug>-NNN`) |
| Back | `project-status` | Claude Code | `SR-<slug>-NNN.md` status report |

Every handoff you write must leave the receiving side able to report back without any further setup. That is Section 9 of the template and it is not optional.

**If a status report (`SR-...`) was pasted into this thread**, it is the most reliable account of the repo that exists. Build the handoff on top of it, cite its ID in the header, and do not contradict it from memory.

## Two audiences

1. **You, right now.** This file tells you how to mine the thread and write the document.
2. **A different agent, later.** The *document you write* is an instruction set for someone who has never seen this conversation. Write every line for that reader.

Confusing the two is the most common failure.

## When to use

Use it for any non-trivial move from chat to a coding environment: multi-file builds, anything with a repo, anything where decisions have accumulated.

Do not use it for a self-contained snippet. If the whole deliverable fits in one paste and carries no project context, just give the code.

## Three principles

**1. The handoff is a hypothesis, not a transcript.** A thread is full of half-formed ideas and abandoned branches. Do not dump it. Distill the current best understanding and mark what must be verified. Every claim about code is a hypothesis until the receiving agent confirms it.

**2. Always say WHY, not just WHAT.** An instruction with no rationale is brittle: the moment reality diverges from the plan, the agent has nothing to reason from. Give motivation its own section, and attach a short "because..." to consequential instructions. "Zustand, not Redux, because the state is tiny and we want zero boilerplate" beats "use Zustand".

**3. Do not duplicate what the repo already says.** The handoff supplements `CLAUDE.md`, `.claude/rules/*.md`, and per-repo auto memory (`MEMORY.md`); it never restates them. Claude Code reads `CLAUDE.md`, not `AGENTS.md`, so if a repo carries an `AGENTS.md` for other agents, flag that it is not loaded unless imported via `@AGENTS.md`. Reference PRDs, designs, and issues by path or URL instead of pasting them.

**4. Every action needs an actor.** An action line written without one — "tests to run", "needs verification", "should be pushed" — reads to the receiving agent as its own work. It will then either offer to do it or quietly report it as done, and neither is easy to catch. Tag every action `[USER]` or `[CLAUDE CODE]`, put the user's outstanding items in their own block with a status, and state the actor in the sentence itself.

## Process

### Step 1: Mine the thread
Read the whole conversation. If the project spans chats, call `conversation_search` (or `recent_chats` when the anchor is temporal). Extract: what is being built and its one-sentence purpose; the why (motivation, constraints, success criteria, what was ruled out); every decision and its reason, including rejected alternatives; the current stage and any files or stack mentioned; dead ends with reasons; the user's working preferences; anything still unresolved.

### Step 2: Classify the stage
This decides the shape of the document.

- **Greenfield (no code yet).** Sections 1, 2, 6 and a scaffolding version of Section 4: intended stack, directory plan, concrete first build step. File inventory says "None yet."
- **Existing repo (files exist).** File inventory, works-vs-broken, verbatim errors, and dead ends all carry weight.

If unsure, ask one short question. Getting the stage wrong makes the whole document misleading.

### Step 3: Capture the WHY deliberately
Before writing Section 2, make sure you can answer: why this project, why now, why these choices over the obvious alternatives, and what it must NOT become. If the thread never made a rationale explicit and you cannot infer it confidently, write `[NEEDS USER INPUT: why X over Y?]`. A fabricated rationale is worse than an admitted gap.

### Step 4: Split the work by owner (Sections 6 and 8)
This is where most handoffs fail, and the failure is not limited to setup.

**Section 6, setup.** Two lists, literal:

- **USER DOES**: anything needing credentials, a browser, a purchase, or a local install. Creating the GitHub repo, `gh auth login`, adding secrets to `.env`, installing a runtime, granting repo access to cloud sessions.
- **CLAUDE CODE DOES**: everything the agent can do itself, as exact commands. `mkdir -p`, `git init`, `npm create`, directory tree creation, `.gitignore` lines.

Name the working directory explicitly. If the user has not said where the project lives, ask; do not invent a path.

**Section 8, ongoing work.** Setup is not the only place ownership leaks. Anything the user is still holding — a test suite only they can run, a git tag the agent's proxy cannot push, a decision only they can make — needs its own `[USER]` block with a status, or it drifts into the next-action list and gets adopted by the agent. Sweep the thread for these before writing Section 8:

- work the user said they would do themselves
- anything the agent tried and could not complete for environment reasons
- anything requiring judgment, money, credentials, or hands on hardware

Give each a status (`NOT DONE`, `IN PROGRESS`, `DONE <date>`) so the receiving agent can reason about it without claiming it, and name any that block the next action.

### Step 5: Draft from the template
Read `assets/handoff-template.md` and fill every section. Two hard rules:

- **Copy Section 0 verbatim.** It is the load-bearing part: it forces verification before action.
- **Copy Section 9 verbatim** (minus the slug substitution). It is what makes the return trip work.

Use specific, checkable detail:

> Bad file line: `auth.ts, handles authentication`
> Good file line: `src/auth/session.ts (new, ~90 lines): issues and validates JWT in an httpOnly cookie. validateSession() is the entry point. Refresh-token rotation is STUBBED (throws NotImplemented).`

> Bad next step: `continue building the game`
> Good next step: `Implement height-climbing physics (Phase 2). A cube may roll onto an adjacent tile only if the height delta is 0 or +1. Acceptance: rolling into a +2 wall is rejected and the cube stays put; verify by loading levels/test-stairs.json and stepping through.`

### Step 6: Self-check
Run the quality bar below. The decisive question: could a competent agent that has never seen this thread continue the work using only this document plus the repo? If not, name what is missing and fix it.

### Step 7: Deliver
- Write to `/mnt/user-data/outputs/HANDOFF.md` and present it. The user drops it in the repo root.
- **For Claude Code web / cloud sessions, the file must be committed and pushed first.** Those sessions clone from GitHub, not from the local disk, so an uncommitted `HANDOFF.md` is invisible to them. Say this explicitly whenever the user mentions the web surface.
- Give the ready-to-paste resume prompt (last block of the template), matching the stage, with the unused variant deleted.
- **Optional deep link.** If you know the repo's `owner/name` slug or an absolute path, offer `claude-cli://open?repo=OWNER/NAME&q=<URL-ENCODED PROMPT>` (or `?cwd=/ABS/PATH&q=...`). URL-encode `q` (`%0A` for newlines), keep it under 5,000 chars, and note that `repo` only resolves to a clone Claude Code has opened before. GitHub-rendered Markdown strips `claude-cli://` links, so put it in a code block if it lands in a README or issue.

## Output and safety rules

- **Redact secrets.** Never carry API keys, tokens, passwords, connection strings, or PII into the document. Reference secrets by name only ("needs `OPENAI_API_KEY` in `.env`"). If the thread contains a secret value, scrub it.
- **Markdown only**, one file, repo-root friendly.
- **Stamp the header** with date and handoff ID `HO-<slug>-NNN`. If it continues an earlier handoff or is based on a status report, name both IDs.
- **Keep it lean.** Target under ~1,500 words. Past that you are almost certainly duplicating the repo or `CLAUDE.md`.
- **Plan its death.** Section 10 tells the receiving session to fold durable rules into `CLAUDE.md` and archive the handoff. Keep it: a stale handoff misleading a later session is worse than no handoff.

## Quality bar

- [ ] A fresh agent could continue using only this doc plus the repo.
- [ ] Section 0 audit block present, verbatim, at the top.
- [ ] Section 9 loop-closing block present, verbatim, with the slug filled in.
- [ ] The why is explicit, both as a section and as "because..." on key instructions.
- [ ] Stage is correct and the doc is shaped to match.
- [ ] Setup is split into USER DOES and CLAUDE CODE DOES, with exact commands and an explicit working directory.
- [ ] **Every action line carries `[USER]` or `[CLAUDE CODE]`.** No actorless phrasing anywhere ("tests to run", "needs pushing").
- [ ] Section 8 has a `[USER]` pending block with statuses and an explicit do-not-do instruction, and names any blocking item.
- [ ] Open questions in Section 3 are tagged with who resolves them.
- [ ] File inventory is specific, or honestly says "no code yet".
- [ ] Non-goals stated (this is what stops scope creep on the other side).
- [ ] Dead ends and verbatim errors captured.
- [ ] Exactly one concrete next action for `[CLAUDE CODE]`, with acceptance criteria.
- [ ] Nothing duplicates `CLAUDE.md`; other artifacts referenced by path or URL.
- [ ] No secrets or PII anywhere.
- [ ] Resume prompt included, correct variant, other deleted.

## Reference

`assets/handoff-template.md`: the fill-in-the-blank document, including the verbatim Section 0 audit block, the Section 9 loop scaffold, and inline guidance per section. Read it and follow it exactly.
