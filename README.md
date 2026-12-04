# chat-fork

Two [Claude](https://claude.ai) skills for continuing a conversation somewhere
else without losing the thread — and without re-explaining everything.

Long chats hit a wall. You want to spin a subtopic into its own room, or move a
project into a real coding environment, but Claude.ai has no "fork" button and a
fresh chat knows nothing. Pasting the whole transcript is expensive and pasting a
vague summary loses the parts that mattered. These skills produce a single
handoff document that carries the decisions, the constraints, and — critically —
**your own prompts verbatim**, so intent survives the move.

| Skill | Forks a chat into | Produces |
|---|---|---|
| [`fork-chat`](./fork-chat) | a **new Claude.ai chat** | `FORK-<slug>-NNN.md` |
| [`code-handoff`](./code-handoff) | **Claude Code** (or any coding agent) | `HANDOFF.md` |

## Why two skills

A new chat and a coding agent need different things.

`fork-chat` assumes **the parent chat still exists**, so its document is a
compressed summary plus a *recovery pointer* — pre-written search queries the new
chat runs against the parent to pull back any detail that was compressed out. The
summary stays small; the depth stays retrievable on demand.

`code-handoff` assumes the chat is **the only record**, so its document is a
self-contained hypothesis the agent must audit against the real repo before acting
— file inventory, dead ends, verbatim errors, setup split between you and the
agent.

Same DNA, different failure modes.

## What they share

**Your prompts, verbatim.** Both docs quote your actual messages, unedited, rather
than paraphrasing them. Your wording is roughly a tenth of a chat's tokens but
carries almost all of the intent — and paraphrase is what silently strips the
*actor* out of an instruction ("I'll run the tests myself" becomes a limp "tests
to run").

**Owner tags on every action.** Every task is tagged `[USER]` or `[CLAUDE]` /
`[CLAUDE CODE]`. The receiving chat is told, up front, that `[USER]` items are
yours — not to be done, offered, or reported as done. This exists because the
common failure is a new chat quietly adopting *your* pending work as its own.

**Reason attached to every decision.** "Chose X because Y, rejected Z because W."
A rule with no reason can't survive a situation its author didn't foresee.

**A ledger of what was left out.** An omission that's *named* reads as deliberate;
one that's just missing reads as forgotten. The docs say which sections they
skipped.

## Install

These are personal skills for Claude.ai (and Claude Code, for `code-handoff`).

1. Download the skill folder you want (`fork-chat/` or `code-handoff/`). For
   `code-handoff`, keep its `SKILL.md` and `assets/` together.
2. Add it as a skill:
   - **Claude.ai** — Settings → Capabilities → Skills → upload the folder (zip it
     first if upload expects an archive).
   - **Claude Code** — drop it in your skills directory (e.g.
     `.claude/skills/code-handoff/`).
3. Invoke by name, or just ask: *"fork this chat"*, *"hand this off to Claude
   Code"*.

Both are self-contained. `fork-chat` is a single `SKILL.md` with its template
built in, so it can't be installed without it. `code-handoff` is a `SKILL.md` plus
one template in `assets/`. No scripts, no dependencies.

## Using them

**`fork-chat`** — when a subtopic deserves its own chat. It writes the fork doc,
then gives you a short **start prompt** to type in the composer *alongside* the
pasted doc. (The prompt is separate on purpose: a long paste in claude.ai can
convert into an empty "pasted text" attachment, and a typed prompt survives that
and forces the new chat to confirm the doc arrived.)

**`code-handoff`** — when a project outgrows the chat. It writes `HANDOFF.md` whose
first instruction forces the agent to **audit before acting** — verify the doc
against the actual repo and report drift before writing a line. It also scaffolds
the return trip (see below).

## The return trip (not yet published)

`code-handoff` is half of a two-way loop. The other half, **`project-status`**,
runs *inside* Claude Code and generates a status report you paste back into chat,
so the chat's memory of the project stays current. Every `HANDOFF.md` sets up the
scaffold `project-status` needs.

**`project-status` is not published in this repo yet.** Until it is, `code-handoff`
works fully on its own — the return-trip scaffold is inert, not broken.

## Repo social preview

If you fork or reuse this repo, set a social preview image under
**Settings → General → Social preview** (1280×640 PNG) so shared links render with
a card instead of a bare URL. GitHub has no per-repo Open Graph tags; the uploaded
image is the equivalent.

## License

MIT — see [LICENSE](./LICENSE).
