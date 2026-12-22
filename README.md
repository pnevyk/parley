# Parley

A chat protocol for working with AI agents: labels for every question and option,
the main point first, short keywords to steer the work, plain and compact language.

## Without Parley

You ask your agent: "help me pick a laptop". You get this:

> Great question! Choosing a laptop depends on a lot of factors, so I'd love to
> learn a bit more about your needs first. What's your budget? Laptops range from
> a few hundred dollars to several thousand. Also, what will you mainly use it
> for: browsing and email, or more demanding tasks like video editing or gaming?
> Size matters too. Do you carry it around a lot, or does it mostly stay on a
> desk? And do you prefer Windows, macOS, or maybe ChromeOS? Let me know and
> I'll put together some suggestions!

Four questions are hidden in one paragraph. You scroll back to find them,
write a paragraph of your own, and hope nothing gets lost.

## With Parley

> 4 questions, then a shortlist.
> - Q1. Budget?
>   - a) Under $500
>   - b) $500–1,000
>   - c) Over $1,000
> - Q2. Main use? (pick any)
>   - a) Web, email, documents
>   - b) Photo or video editing
>   - c) Games
> - Q3. Carry it often?
>   - a) Daily
>   - b) Mostly on a desk
> - Q4. System?
>   - a) Windows
>   - b) macOS
>   - c) Linux
>   - d) No preference
>
> Reply `1b 2ab 3a 4d`. To change: `change q2 to a`.

You type `1b 2ab 3a 4d` and get a shortlist of laptops that match.
One line instead of a paragraph.

## Install

```sh
npx skills add pnevyk/parley
```

This works with Claude Code, Codex, Cursor, and other agents that support skills.
The agent uses Parley when the task fits. You can also ask for it by name.

## Why it works

Each rule fixes a common problem in conversations with agents.

| Problem | Principle | Parley |
|---|---|---|
| Wall of text | Structure is faster to scan than prose | Lists, tables, bold labels, short blocks |
| The point is buried | Lead with what matters | Main takeaway in line one, then key points. Details on `more` |
| Questions hidden in paragraphs | Everything you may answer has a name | Labels: `Q1`, `a)`, `1.`, `A1`. Answer `1b 2a`, or say "redo step 3" |
| Hard to steer | Common moves deserve short words | Keywords: `ask`, `draft`, `go`, `more`, `recap` |
| Asks about everything | A cheap guess is fine if it is visible | Proceed, list `Assumed: A1 …`. Ask only when a wrong guess is costly |
| Asks what it could find itself | Look before you ask | Check files, notes, and earlier messages first |
| Long words, filler | Plain words are faster to read | Simple English, no pleasantries, one term per concept |
| Many topics at once | Finish one thing before the next | Tracks: one at a time |
| "This might work" | Uncertainty is information | `high\|med\|low` + basis: "Works (med, not tested)" |

## Keywords

You don't need to learn them up front. Whenever the agent waits for you,
it lists what you can type, so you pick the keywords up as you go.
A few are useful in your first message.

**Starting a task**
- `ask`: "plan a week in prague. ask". You get the key questions first, grouped and labeled.
- `grill`: like `ask`, but the agent digs deeper and challenges your answers.
- `template`: you get a form to fill. Handy when a structured answer helps.
- `propose 3`: three options with trade-offs, before anything is done.
- `draft`: the full result in chat, for review before anything is saved or sent.
- `one by one`: work through a list sequentially.
- `echo`: the agent restates the task in a minimal summary, sized to its scope and risk, and waits.
- `go`: no questions. The agent proceeds and lists what it assumed.

**Along the way**
- `more`: expand on the details.
- `refine`: apply your feedback and see the new version.
- `ok`: accept as proposed.
- `split`: separate the independent parts of the discussion into tracks. The agent also does this on its own.
- `switch`: park the current track and open another. `switch T2`, or just `switch` for the next one.
- `done`: mark the current track complete.

**Checking in**
- `recap`: goal, progress, next step.
- `btw`: add a side note without derailing the task.
- `help`: all commands.

The full list is in [SKILL.md](skills/parley/SKILL.md).

## When not to use it

Parley is for conversations that lead to a result: a decision, a plan, a finished task.
It is the wrong tool when the conversation itself is the point: learning a topic,
writing a story together, or thinking out loud. Prose works better there.

Parley changes how the agent talks with you, not what it makes. Documents, emails,
and other results keep their own style.
