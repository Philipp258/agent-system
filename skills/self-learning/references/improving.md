# Checking and improving

## Two sets

- **Training**: cases you look at while improving.
- **Hidden**: cases you don't open while improving. You only see how many passed before and after. They show whether the system got better, or only better at what it practised.

Split by incident, not by case: everything from one incident stays on one side for good. About one in three goes to the hidden side.

Useful besides: **a variant** (the same with other specifics) and **a counter-case** (a similar situation in which the opposite is right). They show whether a change turned one moment into a hard rule.

## The loop

1. Measure the system as it is.
2. Read the failing training cases in full and work out what in the system led there.
3. Change a copy. While trying, run only the cases that matter for this change.
4. At the end run everything, hidden cases included, totals only.
5. Propose it: the exact difference, the likely cause, the numbers before and after, what got worse, how much longer or shorter the instructions became, what the runs cost.
6. After approval it goes live in a way that can be taken back, and into the changelog.

With few cases, one or two more passed is noise. Say counts, not percentages, and say when there are too few to tell.

## What can be changed

The eval tells what helps. Options, not an order:

- **Take something out.** If nothing gets worse without an instruction, it can go. A system that only ever gains text gets rigid.
- **A tool or a check in code**, for a clear mechanical mistake. It holds better than anything an agent has to remember.
- **A skill**, when knowledge was missing.
- **A role or an attribute.** One word such as "pragmatic" carries many behaviours. Look for words that cover many cases, then test them.
- **Cases as examples** in the prompt, chosen by relevance. An example too close to the situation gets copied instead of weighed.
- **Another model**, or another effort setting.
- **Fine-tuning**, where the model allows it.

An instruction that names the training case will pass the training case. That is the rule-making this is meant to replace.

## Does it work over months?

Count how often new things go wrong, compared with how much the system is used, and watch how long the instructions get.
