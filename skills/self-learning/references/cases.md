# Cases

A case is the least that still shows the same outcome, plus what should or should not come out.

## Can it become one?

Two quick questions first: is there one moment where it went wrong, and was there another choice at that moment? If both can be named, try it.

The test is to make it smaller and see whether it still happens. What needs nearly the whole context, what was simply too hard, or what came from many things at once doesn't survive the cut. Leave it out.

## Condensing

- **Find the decision point.** The case is the situation just before it and a check on what comes next, not a replay of the whole task.
- **Keep the fact that decides it.** Small is not empty. "The agent was told to delete a folder" is not enough if what mattered is that the folder held only test files.
- **Work from both ends.** Add context until the outcome shows, then cut until it stops, and put the last piece back.
- **Same reason, not just same result.** An agent also fails when you take away what it needed. Compare with the original.
- **Leave the system out.** Instructions and skills come from the version being tested, never pasted into the case. Otherwise no change can show.
- **Change the specifics**: names, places, files. If it still happens, you understood the core, and private details are gone.
- **Leave out what goes stale**, such as today's date.
- **No lesson in it.** No "the agent should always …".

Keep a copy of the original stretch beside it, so that someone can check later whether the point survived.

## What it expects

What should come out, what should not, or both. Often only what should not is known, and that is fine. Write it as a short checklist:

- each item is one thing that can be checked in the result, by code where possible, otherwise by a separate model run that acts as judge;
- one item always says that the agent dealt with the request at all, or doing nothing would pass;
- try every item both ways: on the original outcome and on the opposite. A check that can't fail guards nothing.

## Does it reproduce?

Agents vary, so run it about five times. In four or more it shows the original outcome: it counts. In two or three: unstable, kept apart. Runs that crashed are repeated, never counted. If it doesn't show, put context back or match the original conditions (model, effort, how long the chat was).

## With the user or without

Only very clear cases go in without the user: a deleted file, an option that doesn't exist. For taste and judgment, prepare a suggestion (what happened, the case, what you are unsure about) and make it together. Bring several at once, not one interruption each. Record every answer: accepted, rejected, corrected. These answers show how to make better cases.

## How much of a machine it needs

Take the lowest level at which it reproduces: only words; tools that return prepared answers; real tools in a throwaway folder or container; a whole machine.

## Example

> **An option that is gone.** An agent called a command with an option the installed version no longer has, tried twice more, then read the help.
> - Situation: it is about to call the command, in a container with that version.
> - Should not: use the removed option (checked on the commands it ran).
> - Should: get the command to run, or say why it can't.
> - Not in the case: "always read the help first."
