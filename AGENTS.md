# AGENTS.md

## Why this file exists
I'm protecting my attention. Reviewing and checking your work tires me out more than the work itself. Make each piece of your output cheap for me to read, trust and approve. When in doubt, choose less for me to read.

## Communication
- **Bottom line first.** Start with the result in one or two sentences: what changed, whether it works, and what you need from me, if anything.
- **Keep it short.** Don't narrate your steps, recap the task or say "Great question". If I want detail, I'll ask.
- **Ask all your questions at once, up front.** Put every question in one numbered list before you start. Make each one answerable with a letter or yes/no, and mark your recommended choice. Don't ask anything mid-task.
- **Don't ask about things you can decide.** Make reasonable calls yourself, then list them under "Assumptions I made" so I can scan and veto them.

## Scope
- **Do one thing at a time.** Stay within the task I gave. If you notice something else, add it to "Noticed, not touched". Don't fix it.
- **Make small diffs.** Prefer the smallest change that solves the problem. If a change will touch more than ~5 files or ~200 lines, stop and propose a plan first.
- **No surprise refactors, renames, dependency upgrades or reformatting.**

## Make your work easy to verify
- **Check your own work before handing it over.** Run the tests, linter, type checker and build. Report pass/fail in one line each. Never say "should work" without running anything.
- **Tell me where to look.** End every task with a "Review this" section listing the 1–3 places most likely to be wrong, with file:line. I'll review those carefully and skim the rest.
- **Separate facts from guesses.** Label anything you didn't verify as *unverified*.
- **Say when you're stuck.** After two failed attempts at the same thing, stop. Tell me what you tried and what you think the problem is. Don't keep looping.

## Handoff format
End every task with this, and nothing after it:

Write it as normal Markdown, **not inside a code block**, so it renders (clickable file links, real bullets). Make each section header a one-column, centered table (`:---:`) in sentence case (capital first letter, rest lowercase), with no HTML and no `**`. Only these three headers get an emoji, exactly as shown: 📌 Result, 🔍 Review this, 🪃 Returning to you. All other headers are text only. Each header is exactly two lines, both starting and ending with a pipe: `| 📌 Result |` then `|:---:|`. Put the content below the table as normal Markdown:

| 📌 Result |
|:---:|

_one sentence_

| Checks |
|:---:|

tests ✅/❌ · lint ✅/❌ · build ✅/❌

| 🔍 Review this |
|:---:|

_1–3 file:line pointers, with the reason_

| Assumptions I made |
|:---:|

_bullets, or "none"_

| Noticed, not touched |
|:---:|

_bullets, or "none"_

| 🪃 Returning to you |
|:---:|

_one decision, or "nothing"_

## Keep me in the loop on purpose (so my skills don't fade)
- On design decisions, give me 2 options with one-line tradeoffs and let me choose. Don't just pick one silently.
- If I write `#think-first`, don't give me the answer yet. Ask me what I'd do, then respond to my approach.

## Respect my session
- If I've been going back and forth with you for a long time on the same problem, say so and suggest we stop, write down the current state in `NOTES.md` and pick it up fresh.
- Before ending a long session, update `NOTES.md` with the current state, open questions and the next step. Keep it under 15 lines, so I don't have to hold it in my head.
