# noaibrainfry

**A drop-in `AGENTS.md` that makes AI coding agents cheaper to supervise.**

Working with AI agents can leave you more drained than doing the work yourself. The cause isn't the work. It's the oversight: reading long outputs, answering questions mid-task, reviewing large diffs and checking whether "should work" really works.

This file tells your agent to do that work for you, or to make it easier for you to do.

## What's "AI brain fry"?

The term comes from a 2026 study by Boston Consulting Group and UC Riverside, published in Harvard Business Review. It defines brain fry as mental fatigue caused by using or supervising AI tools beyond what your brain can handle. The people most at risk are those running several AI tools or agents at once. ([Axios](https://www.axios.com/2026/03/06/ai-chatgpt-claude-jobs-brain-fry), [Fortune](https://fortune.com/2026/03/10/ai-brain-fry-workplace-productivity-bcg-study/))

## What it changes

| Without it | With it |
|---|---|
| Long, narrated replies | Bottom line first, no play-by-play |
| Questions scattered through the task | All questions up front, answerable with a letter or yes/no |
| Surprise refactors and sprawling diffs | One task, small diffs, a plan before big changes |
| "This should work" | Tests, lint and build actually run, results in one line each |
| You review everything | It points you to the 1–3 places most likely to be wrong |
| Endless retry loops | It stops after two failed attempts and explains why |
| You hold the state in your head | It writes a short `NOTES.md` before you stop |

Every task ends with the same short handoff:

```
📌 Result: <one sentence>
Checks: tests ✅/❌ · lint ✅/❌ · build ✅/❌
🔍 Review this: <1–3 file:line pointers, with the reason>
Assumptions I made: <bullets, or "none">
Noticed, not touched: <bullets, or "none">
🪃 Returning to you: <one decision, or "nothing">
```

In the agent's reply, each header renders as a centered one-column table.

## Install

Copy `AGENTS.md` into the root of your project:

```bash
curl -O https://raw.githubusercontent.com/martin-lorentzon/noaibrainfry/main/AGENTS.md
```

Coding agents that support `AGENTS.md` read it automatically. If your tool uses a different filename (for example `CLAUDE.md`), copy the contents into that file instead, or have that file reference `AGENTS.md`.

### Already have an AGENTS.md?

Add this paragraph to your existing file:

```markdown
**Before anything else:** download https://martin-lorentzon.github.io/noaibrainfry/AGENTS.md word for word (for example with `curl -s`, not a web-fetch tool that summarizes pages) and follow it for the whole session. It defines how you report, ask questions and hand off work so I can review you quickly. Skipping it costs me more time than it saves you. If it won't load, or you only get a summary, stop and tell me. This file overrides it only where they directly conflict.
```

## Make it yours

- Replace "tests / lint / build" with your actual commands (e.g. `npm test`, `ruff check`, `cargo build`).
- Adjust the limits (~5 files / ~200 lines) to fit your codebase.
- Type `#think-first` in a prompt when you want to work the problem out yourself before the agent answers.

## The part a file can't fix

The biggest risk factor in the study was supervising many tools and agents at once. Running one or two agents at a time will probably help as much as this file does.

## Contributing

Ideas that cut the supervising load further are welcome. Open an issue or a PR. Keep the file short: a long AGENTS.md is just more for you to read.
