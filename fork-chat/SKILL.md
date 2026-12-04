---
name: fork-chat
description: "Fork the current Claude.ai conversation into a new chat without losing the thread. Produces one Markdown fork document — a compressed summary plus the user's own prompts verbatim, plus a recovery pointer that lets the new chat pull missing detail out of the parent chat on demand via past-chat search. Use when the user wants to branch, fork, split, or spin off a side topic into its own conversation, when a thread has grown long enough that a subtopic deserves its own room, or when they say 'branch this', 'fork this chat', or 'carry this into a new chat'. Not for handing work to Claude Code (use code-handoff) and not for archiving a full transcript."
license: MIT
---

# fork-chat (chat to chat)

Turn the current conversation into one document that lets a **new Claude.ai chat**
pick up a specific thread of this one, without dragging the whole conversation
along and without re-explaining anything.

## What makes this different from a handoff

A handoff assumes the source is gone. A fork assumes **the parent chat is still
there.** That single fact changes the design:

- The document does not have to be complete. It has to be *accurate*, and it has
  to know where the rest lives.
- It carries a **recovery pointer** — pre-written search queries the new chat runs
  against the parent when it hits a gap. Detail stays in the parent; only the
  spine travels.
- It is scoped to one fork point and one purpose. Everything after the fork
  point, and everything unrelated to the purpose, gets cut or compressed to a line.

**Adjacent tools, do not confuse them:**

| Want | Use |
|---|---|
| Continue a *subtopic* in a fresh chat | this skill |
| Continue the work in Claude Code | `code-handoff` |
| A complete, lossless archive of the thread | the user's transcript exporter, not a skill |

## The loss model — read this before writing anything

This document is lossy on purpose. Know exactly what you are trading.

**Kept verbatim:** the user's own substantive prompts. They are roughly a tenth of
a thread's tokens and carry nearly all of the intent, the constraints, and — the
part that matters most — **who was going to do what.** Paraphrasing a prompt is
what silently strips the actor out of an instruction.

**Compressed:** your own outputs, reasoning, and drafts. Summarize to conclusions.

**Dropped:** everything after the fork point, everything off-purpose, bare
acknowledgments, and abandoned tangents that led nowhere.

**Recoverable on demand:** anything compressed or dropped, via the pointer in
Block 9 — *provided* the parent chat still exists and is in scope.

Rough budget: aim for 2,000–4,000 tokens of summary and however many the kept
prompts need. Treat 12,000 tokens total as the ceiling. If you are past it, you
are copying the transcript rather than forking from it, and the user already has
a better tool for that.

## Before you write: the scope check

Past-chat search cannot cross the project boundary. It reaches **either** all
chats outside projects **or** the chats inside one specific project — never both.

So ask, in one line, if it is not already obvious:

> Will the new chat live in the same place as this one (both standalone, or both
> inside this project)?

If the answer is no, the recovery pointer will not work. Say so plainly and offer
the choice: keep the fork in the same scope, or accept that the document is all
the new chat will ever have and write it fuller to compensate.

Also confirm the parent is not an incognito chat. Incognito chats are never
searchable, and deleting the parent later breaks every pointer in the fork doc.
Both facts go in the document header as a warning, not just in your reply.

## Process

### Step 1: Get the fork point and the purpose

These two facts shape everything. If the user has not given them, ask once, short:

> Fork from where, and to explore what?

"From where we settled the pricing table, to chase the Reddit angle" is enough.
Do not proceed without both — a fork doc with no purpose is just a bad summary.

### Step 2: Mine the thread

Read the conversation from the start up to the fork point. Extract:

- what the work is, in one sentence
- why it exists: motivation, constraints, what it must not become
- every decision that still binds, with its reason and what was rejected
- dead ends, with the reason they died
- current state: what exists, what is named, what is half-done
- open questions
- **every action item, and who owns it**
- the skills, connectors, and plugins actually used
- every URL fetched or cited, and what was taken from it
- distinctive words and phrases that would make good search queries later

If the work spans earlier chats, use `conversation_search` to pull them in.

### Step 3: Select the prompts to keep verbatim

Go through the user's messages in order. Keep a prompt verbatim if it does any of:

- sets a constraint or a rule
- makes or reverses a decision
- assigns work to a person or to Claude
- corrects something you got wrong
- states a preference about the output
- introduces a fact only the user knew

Drop a prompt if it is a bare acknowledgment — "ok", "yes", "continue", "go
ahead", "looks good" — and carries nothing else. A short message that *also*
decides something is kept, not dropped.

Two rules with no exceptions:

- **Never paraphrase a kept prompt.** Quote it exactly, typos and all. The moment
  you rewrite it, it becomes your account of what the user wanted.
- **Never invent one.** If the user never said it, it is not in the appendix.

Number them and date them so the new chat can reason about order.

### Step 4: Tag every action with an owner

This is the defect this skill exists to prevent. An action line written without an
actor — "tests to run", "needs verification", "should be pushed" — reads to the
next chat as *its own* work. It will then either offer to do it or quietly report
it as done. Both are wrong and both are hard to catch.

The fix is structural, not stylistic:

- Every action line starts with `[USER]` or `[CLAUDE]`. No exceptions.
- `[USER]` items live in their own subsection with an explicit prohibition.
- `[USER]` items carry a status (`NOT DONE`, `IN PROGRESS`, `DONE <date>`) so the
  new chat can report on them without claiming them.
- Actorless phrasing is banned outright. Rewrite "the 28-case matrix needs
  running" as `[USER] runs the 28-case matrix. Status: NOT DONE.`

Before delivering, reread every bullet that describes work. If it has no owner
tag, that is a defect — fix it or ask the user who owns it.

### Step 5: Build the recovery pointer

This is the part that makes the compression safe, and the part most likely to be
done badly.

Past-chat search is text retrieval. It matches on **words that actually appeared
in the parent chat.** A query written in your own summarizing vocabulary will
return nothing, and a pointer that returns nothing is worse than no pointer,
because the new chat will fall back on the summary and answer confidently from
compressed detail.

So build the pointer as a table of `topic → exact query`, where every query is
made of distinctive terms lifted from the parent chat verbatim. Proper nouns,
file names, error strings, tool names, invented shorthand — those retrieve.
Generic words — "the plan", "our approach", "that discussion" — do not.

Include a query for every topic you compressed hard or dropped. Then add the line
that stops confident guessing: if a query returns nothing, the new chat says so
rather than reconstructing an answer from the summary.

### Step 6: Record the environment and the sources

**Environment is a dependency check, not a credit list.** If the fork relied on
a connector, skill, or plugin, name it and instruct the new chat to confirm it is
available *before* proceeding — and to say so out loud if it is not, rather than
silently substituting something weaker. A fork that quietly downgrades its tools
produces work that looks continuous and is not.

**Sources are record-only, with a dated exception.** List each URL, what was taken
from it, and the date it was read. Instruct the new chat not to re-fetch — the
finding is already recorded and re-fetching burns tokens and time. The exception:
if the fork's own purpose needs data newer than the recorded date, fetching is
correct. Do not write a blanket ban; it will block the exact work the fork
exists to do.

Never carry secrets, keys, or tokens into the document. Reference them by name.

### Step 7: Write from the template

Fill every block of the template in the **Template** section at the end of this
file. Copy **Block 0 verbatim** —
it is what makes the receiving chat respect the owner tags, the source rule, and
the pointer instead of skimming past them.

Omit blocks that are genuinely empty, and name them in the ledger line at the top
of the document. An omitted block that is *announced* reads as deliberate; one
that just is not there reads as forgotten, and the next chat will not know which
happened.

### Step 8: Deliver three things

Always all three, without asking:

1. Write to `/mnt/user-data/outputs/FORK-<slug>-<NNN>.md` and present it.
2. Reproduce the complete document in a single fenced code block in the reply, so
   it can be copied on a phone without opening a file.
3. Give the **start prompt** as its own separate code block — the last block of
   the template, copied verbatim.

The start prompt is not optional and is not part of the document. The user types
it in the composer and pastes or attaches the document alongside it. That split is
deliberate: a long paste in claude.ai can convert into a "pasted text" attachment,
which leaves the message body empty, and a message that is nothing but an
attachment carries no request at all. Block 0 cannot fix that, because Block 0 is
inside the file. The typed prompt survives the conversion, points at Block 0, and
forces a read-back that catches an empty attachment before any work is built on it.

## Writing rules for the document itself

- **Write for a reader who has never seen this conversation.** Not for the user,
  and not for you. Every unexplained shorthand is a hole.
- **Always give the reason.** "Chose X, because Y. Rejected Z because W." A rule
  with no reason cannot survive contact with a situation its author did not
  foresee.
- **Do not restate memory or profile.** Preferences, role, and working style
  already travel to every chat. Repeating them wastes the budget the fork needs.
- **Mark uncertainty rather than smoothing it.** `[UNCERTAIN: the parent chat may
  have settled this — query "…"]` is useful. A confident guess is a landmine.
- **No secrets, no PII.**

## Quality bar

- [ ] Fork point and purpose both stated in the header.
- [ ] Block 0 present, verbatim.
- [ ] Ledger line names every omitted block.
- [ ] Scope warning present: parent chat title, same-scope requirement, and the
      note that deleting the parent breaks the pointer.
- [ ] Every decision carries a reason.
- [ ] **Every action line carries `[USER]` or `[CLAUDE]`.** No actorless work.
- [ ] `[USER]` items carry a status and an explicit do-not-do instruction.
- [ ] Environment listed as a check, with the do-not-silently-substitute rule.
- [ ] Sources listed with date read, record-only, with the newer-data exception.
- [ ] Recovery pointer queries use words that actually appear in the parent chat,
      not summarizing vocabulary.
- [ ] Appendix holds the user's prompts verbatim, unedited, numbered, in order.
- [ ] Exactly one first action, with an owner and acceptance criteria.
- [ ] Under the token ceiling.
- [ ] No secrets or PII.

## Template

The fill-in document, including the verbatim Block 0 and per-block guidance. It
lives inside this file on purpose, so the skill can never be installed without it.
Copy everything inside the outer four-backtick fence (not the fence itself), fill
it, and follow its guidance exactly.

````markdown
<!--
================================================================================
FORK TEMPLATE. This comment block is for YOU (the Claude writing the doc).
It is NOT part of the output.

1. Fill every [PLACEHOLDER] with real content mined from the thread.
2. Copy Block 0 VERBATIM. It is what makes the receiving chat honor the owner
   tags, the source rule, and the recovery pointer instead of skimming them.
3. Omit any block that is genuinely empty, and name it in the ledger line.
4. Delete every <!-- GUIDANCE --> comment (including this one) before delivery.
5. Ceiling: ~12,000 tokens including the appendix. Past that, this is a
   transcript, not a fork.
================================================================================
-->

# FORK: [FORK TITLE — the subtopic, not the parent's title]

**ID:** FK-[slug]-[NNN] · **Date:** [YYYY-MM-DD]
**Parent chat:** "[EXACT parent chat title]"
**Fork point:** [where in the parent this forks from]
**Purpose of this fork:** [the one thing this new chat is for]
**Scope:** [standalone chat | project "[NAME]"] — this fork must stay in the same
scope, or the recovery pointer in Block 9 cannot reach the parent.
**Blocks omitted as empty:** [none | Block 4, Block 5]

> **Pointer warning.** Block 9 depends on the parent chat still existing, being
> searchable (not incognito), and being in the scope named above. Deleting or
> moving the parent silently breaks every query below.

---

## Block 0: Read this before you act

<!-- GUIDANCE: COPY VERBATIM. Do not edit, trim, or rephrase. -->

This document is a fork of an earlier conversation. It carries a compressed
account of that conversation plus the user's own prompts verbatim. It is
deliberately incomplete — the detail that was cut still lives in the parent chat,
and Block 9 tells you how to retrieve it.

Read the whole document before responding. Then hold to these five rules for the
rest of this conversation:

1. **Owner tags are binding.** Every action line is tagged `[USER]` or
   `[CLAUDE]`. `[USER]` items are the user's own work, reported to you so you know
   the state of the project. They are not your tasks. Do not do them, do not offer
   to do them, and never describe them as done. If you find an action line with no
   owner tag, stop and ask who owns it rather than assuming it is yours.

2. **The summary is compressed, so do not treat it as complete.** Where this
   document is thin and the answer matters, run the matching query from Block 9
   against the parent chat before answering.

3. **If a Block 9 query returns nothing, say so.** Do not reconstruct the missing
   detail from the summary and present it as recovered. A stated gap is useful; a
   confident guess is not.

4. **Sources in Block 8 are a record, not a reading list.** Do not re-fetch them.
   The findings are already written down. Fetch only if this fork specifically
   needs data newer than the date recorded beside the URL.

5. **Confirm the environment in Block 7 before doing work that depends on it.** If
   a listed skill, connector, or plugin is unavailable here, say so out loud. Do
   not silently substitute a weaker tool — the output would look continuous with
   the parent's work while quietly not being.

---

## Block 1: What this is

<!-- GUIDANCE: One sentence on the overall work, then 2-4 sentences on what this
     fork specifically is chasing and why it earned its own chat. -->

**The work:** [one sentence — what the overall project or topic is].

**This fork:** [what this fork is exploring, and why it was split out].

**Constraints that still apply:** [hard limits carried over from the parent].

**What this fork must NOT become:** [the scope creep being pre-empted].

---

## Block 2: Background from the parent

<!-- GUIDANCE: The compressed summary. Everything the new chat needs to understand
     the fork point. Conclusions, not narrative. Anything you compress hard here
     should get a query in Block 9. -->

[Condensed account of the parent conversation up to the fork point. Cover what
was established, what was built, and where things stood. Keep it to conclusions
and current state — the reasoning that produced them is recoverable via Block 9.]

---

## Block 3: Decisions locked

<!-- GUIDANCE: Only decisions that still bind after the fork point. Each one
     needs its reason, or it cannot survive a situation its author did not
     foresee. Name rejected alternatives so they are not re-proposed. -->

- **[Decision]**, because [reason]. (Rejected [alternative] because [reason].)
- **[Decision]**, because [reason].

---

## Block 4: Dead ends

<!-- GUIDANCE: Approaches already tried and abandoned, with the reason. Include
     verbatim error text in backticks where it exists. Omit this block if the
     parent genuinely produced none, and say so in the ledger line. -->

- **[Approach]** — abandoned because [reason]. [`verbatim error, if any`]

---

## Block 5: Open questions

<!-- GUIDANCE: Unresolved things the new chat will hit. Distinguish "undecided"
     from "unknown" — they need different next moves. -->

- [Question]. Status: [undecided by user | unknown, needs research].

---

## Block 6: Division of labor

<!-- GUIDANCE: THE most defect-prone block. Every line starts with an owner tag.
     Actorless phrasing ("tests to run", "needs pushing") is banned — it reads to
     the next chat as its own work. -->

### `[USER]` — the user's own work. Do not do. Do not offer. Never report as done.

- `[USER]` [action, phrased with the user as the actor]. Status: [NOT DONE | IN PROGRESS | DONE YYYY-MM-DD].
- `[USER]` [action]. Status: [status]. [Why it can only be theirs, if not obvious.]

### `[CLAUDE]` — this chat's work

- `[CLAUDE]` [action].
- `[CLAUDE]` [action].

---

## Block 7: Environment used (verify before proceeding)

<!-- GUIDANCE: A dependency check, not a credit list. Only list what the work
     actually depended on. -->

- **Skills:** [names, or "none"].
- **Connectors / MCP:** [names and any permission notes, or "none"].
- **Plugins:** [names, or "none"].
- **Secrets referenced (names only):** [e.g. `SERVICE_API_KEY` — value not in this doc].

If any of the above is unavailable in this chat, say so before proceeding. Do not
silently substitute a different tool.

---

## Block 8: Sources (record only — do not re-fetch)

<!-- GUIDANCE: URL, what was taken from it, date read. The date is what makes the
     exception workable. -->

- [URL] — [what was taken from it]. Read [YYYY-MM-DD].
- [URL] — [what was taken from it]. Read [YYYY-MM-DD].

These are recorded findings, not a reading list. Re-fetch **only** if this fork
needs data newer than the date beside the URL.

---

## Block 9: Recovery pointer

<!-- GUIDANCE: The load-bearing block. Every query must be built from distinctive
     words that ACTUALLY APPEARED in the parent chat — proper nouns, file names,
     error strings, tool names, the user's own shorthand. Queries written in your
     summarizing vocabulary retrieve nothing. Write one query for every topic you
     compressed hard or dropped. -->

The parent chat "[EXACT parent chat title]" is still open. To recover detail this
document compressed, search past chats using these queries:

| If you need | Search the parent for |
|---|---|
| [topic compressed in Block 2] | `[exact distinctive terms from the parent]` |
| [why a decision went that way] | `[exact distinctive terms]` |
| [detail behind a dead end] | `[exact distinctive terms]` |

If a query returns nothing, say so. Do not fill the gap from this document.

---

## Block 10: First action

<!-- GUIDANCE: EXACTLY ONE action, with an owner tag and acceptance criteria. -->

`[CLAUDE]` **Next action:** [one specific task].

**Acceptance criteria:**
- [Checkable condition, and how to know it holds.]
- [Checkable condition.]

---

## Appendix A: The user's prompts, verbatim

<!-- GUIDANCE: Exact quotes, unedited, typos preserved, in original order. No
     paraphrase, no invention, no tidying. Bare acknowledgments are excluded.
     Bracketed notes are yours and go OUTSIDE the quoted text. -->

Reproduced exactly as sent. Where these conflict with the summary above, **these
win** — the summary is an interpretation, these are the record.

**[1]** [YYYY-MM-DD]
> [verbatim prompt]

**[2]** [YYYY-MM-DD]
> [verbatim prompt]

**[3]** [YYYY-MM-DD]
> [verbatim prompt]

*[N acknowledgment-only messages omitted.]*

---

## How to start the new chat

<!-- GUIDANCE: Keep verbatim. The prompt is typed in the composer, NOT pasted as
     part of this document. That is the point: a long paste can convert into a
     "pasted text" attachment, leaving the message body empty, and a bare
     attachment carries no request. The typed prompt survives that conversion and
     forces the read-back that catches an empty attachment. -->

Type this in the composer, then paste or attach this document:

```
This is a fork of an earlier chat. The attached document is the context.
Read all of it, follow Block 0, and before doing any work state back the fork's
purpose and the first action so I know it arrived intact. Do not start work
until I confirm.
```

If the new chat cannot state the purpose and first action back, the document did
not arrive — re-send it as an uploaded `.md` file rather than a paste.
````
