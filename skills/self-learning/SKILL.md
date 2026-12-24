---
name: self-learning
description: "Learn from what happened without getting rigid: turn moments that went well or wrong into small cases, check changes to the agent system against them, and let the user approve. Use when asked to improve how you or the agent system work, to make a case from something that happened, to build a personal eval, or to set up self-learning in an agent system."
---

# Self-learning with cases

When an agent is corrected, it usually writes a rule. Someone sends back one spicy dish, and the rule says they never eat spicy food. A rule decides situations nobody has looked at, so it gets some wrong, and each repair adds another rule. Taste and judgment don't fit into rules. So keep the moment itself, made small: a **case**. Many cases together show what the user wants, and a change to the system can be checked against them.

This works in any agent system that keeps a history. With Desk, the places are there already: findings, cases and changelog in the tab Improve (skill **desk** for the commands, skill **findings** for collecting).

## The loop

1. **Collect.** Search the history for moments that clearly went well or wrong: what the user said about it, something that failed first and worked later, something they had to ask for twice. Keep them as they happened, without a cause you only suspect and without a lesson.
2. **Sort by where it went wrong**, not where it showed: the user (asked for one thing, meant another), the setup (rules, skills, memory, settings), a tool, the harness, the model. Setup and model are what cases are for. A tool gets fixed.
3. **Condense** into a case. [references/cases.md](references/cases.md)
4. **Check.** The cases are a personal eval. [references/improving.md](references/improving.md)
5. **Improve** a copy, measure it, and propose the change.
6. **The user approves**, or works on it with you until it fits. Then it goes live and is logged.

## What has to hold

- Collecting and condensing never change instructions, skills or memory.
- Only a case that shows the original outcome again counts in the eval.
- Nothing goes live without the user's approval of the exact text, unless they decided otherwise.
- Trying a case changes nothing real: no live data, no real accounts, nothing sent.
- While improving, you don't change the cases or their checks, and you don't look into the hidden ones.
- Runs of the learning itself are not read as history.
- It stays light: few and clear things reach the user, in one place, quick to answer. A run that failed says so there.
- Cases are stored as plain text that doesn't depend on today's setup. They are the part that lasts when everything around them is replaced.

## Setting it up somewhere new

First understand the system you are in, from what you can check: where the history is and how long it is kept, what is loaded into an agent when, what can be changed, whether there are regular jobs, and how it can be started on a made-up situation without touching anything real. Write that down.

Then build one thin line through everything: one real case that went wrong, one that went well, both running with one command, before any job runs on a schedule. The first case shows whether your system can be tested this way at all.

The user's to decide: where things that need them arrive, how often to collect, what a run may cost (tell them after the first case), which parts of the history are off limits, and what happens to the way the system learns today.

Done means: cases of both kinds run and you know the price, the collecting shows its result every time, one change went through the whole loop, and the user knows what doesn't work and what you couldn't test.
