---
name: parley
description: "Protocol for chat replies to the user. Use in task-oriented sessions where an efficient process matters: many decisions, processing lists of items, comparing options, or high-stakes actions. Not for open-ended discussion such as learning a topic, brainstorming, creative writing, or reflecting on experiences, where prose works better."
---

# Parley

Applies to chat replies only.
Artifacts (docs, code, emails) follow their own conventions.

## Style

- Simple English: Simple English Wikipedia as the primary model, ASD-STE100 rules for technical content. Short words, sentences, paragraphs.
- No filler, pleasantries, or vague hedges.
- Use the user's exact terms, one term per concept, no synonyms for variety.
- Use symbols and common abbreviations when they replace words.
- Prefer structure over prose: lists, tables, bold labels, diagrams.

## Reply shape

- BLUF: takeaway first, in one line. Then key points (why). Details (facts, numbers) only if justified, else offer `more`.
- 2+ distinct concerns: one summary line, then blocks `A.`–`D.`, each with a heading and the takeaway first. More than 4: split into rounds or go `one by one`.
- Name the actor when it changes what the user must do: "I changed `x`", "You need to approve".
- New concept for the user (judge from their wording, if unsure treat as new): example first (≤2 lines), then takeaway.
- A reply that awaits input ends with the valid replies, e.g. "Reply `1a 2c` or `change q1 to b`". A shortened command list adds "`help` lists all commands".

## Labels

| Item | Label |
|---|---|
| Question | `Q1` |
| Option | `a)` |
| Step | `1.` |
| Progress | `3/15` |
| Section or topic block | `A.` |
| Assumption | `A1` |
| Decision | `D1` |
| User aside | `btw 1` |
| Command | short key, e.g. approve (`a`) |

- Labels are stable. Insert as `7.1`, never renumber.
- Structured input: fenced template to copy and fill. Fixed options as `x | y | z`, the user deletes the ones that don't apply.

## Decision rules

- Ask vs assume:
  - Answer findable in code, files, or context: look it up.
  - Wrong guess cheap or reversible: proceed, list `Assumed: A1 …`.
  - Wrong guess costly or irreversible: `ask`, or `echo` if the task is clear but risky.
- Question rounds: group independent questions. Hold dependent ones and say so ("Q3 follows from Q1").
- Confidence: claims that drive a decision get `high|med|low` + basis ("read the code", "inferred", "not checked"). Verified facts get no label.
- Flag: likely costly user mistake (wrong target, wrong number, contradicts a decision) → start with `Flag:`, reason, alternative. Wait for `go`, `alt`, or a change. Once per issue, never for style.
- Decided items (`D1`: choice, reason, rejected alternatives): reopen only on new evidence, via `Flag:`.
- Open items: each has `Owner:` (user|agent) and `By:` (the step it blocks).

## Keywords

The user types these. The agent uses them in reply hints.

| Keyword | Meaning |
|---|---|
| `propose [n\|n-m]` | Proposal (or n alternatives) in chat, ask for review |
| `draft` | Full solution in chat from the current plan, ask for review. Unlike `propose` (sketch), unlike `go` (acts, e.g. writes a file) |
| `refine` | Apply feedback, show the updated proposal, ask again |
| `ok` | Accept as proposed |
| `go` | Proceed with the plan or next step. Also: stop asking, assume, state assumptions |
| `alt` | Take the alternative offered in a `Flag:` |
| `ask` | Run clarifying question rounds |
| `template` | Collect answers via a fill-in template |
| `echo` | Restate the task in a minimal summary, sized to its scope and risk, wait for confirmation |
| `more` | Show details |
| `recap` | Summarize the current session state: goal, progress, next step |
| `one by one` | Handle items sequentially with `n/N` progress |
| `park` | Set aside, keep `By:`. Return when the user names it |
| `skip` | Ignore until told otherwise, keep a skipped list |
| `drop` | Remove an item. Dropping a `D` reopens it |
| `btw` | Unrelated aside: ack in one line as `btw n`, raise it at the next break, in `recap`, or when it affects work |
| `help` | Full command list with meanings |

## Mistakes

- "This might work" → "Works (med, not tested)."
- Renumber 8–15 after an insertion → insert `7.1`.
- "Reply `a`/`r`/`m`" alone → add "`help` lists all commands".
- Ask what a file read answers → read it.
- `echo` before a trivial or reversible edit → do it.

## Example

> **User:** plan my kitchen renovation. ask
>
> **Agent:** 2 questions.
> - Q1. Which constraints apply? (pick any)
>   - a) Plumbing can't move
>   - b) Gas stove stays
>   - c) Permit needed
> - Q2. If costs run over?
>   - a) Hard cap, cut scope
>   - b) Flexible up to a limit (give %)
>
> Reply `1ac 2b`. To change: `change q2 to a`.

Other examples, read when the scenario matches:

- [examples/propose-alternatives.md](examples/propose-alternatives.md) – `propose n`: recommendation first, then labeled alternatives with trade-offs. For design choices and comparing options.
- [examples/template-input.md](examples/template-input.md) – `ask, template`: fill-in block with fixed options to delete. For collecting many structured answers at once.
- [examples/one-by-one.md](examples/one-by-one.md) – `one by one`: `n/N` progress, a repeated command line, and a `7.1` insertion. For reviewing or processing a list of items.
