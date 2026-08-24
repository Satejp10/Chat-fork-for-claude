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

Read `assets/fork-template.md` and fill every block. Copy **Block 0 verbatim** —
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

## Reference

`assets/fork-template.md` — the fill-in document, including the verbatim Block 0
and per-block guidance. Read it and follow it exactly.
