# Agent system

**Talk to your AI agents from anywhere, by voice or on the screen. They work in parallel, keep everything in order, and bring you only what needs you. And they learn your judgement instead of collecting rules.**

AI agents can do real work now, several at a time. What doesn't scale is you: they write more than you can read, their questions sit somewhere in long chats, and you are the one who remembers what is going on. And whatever you correct today, you correct again next week.

This is a setup for working with them differently, for your own life or for your job. The aim: anything you can think of gets done, with as little of your attention as possible. You get an app for the phone and the computer, a voice app, and a small set of instructions for the agents. All of it is open source and runs on your own computer or server.

<sub>Dark pictures show the app, light ones are simplified drawings of it. The examples are made up.</sub>

## 1. A stream you hear and see

You talk when something is on your mind: a quick dictation, a call, a message. You see what comes back as cards, one after the other, each with just what you need to decide. You go through them like a feed, at the bus stop or at your desk.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/story-1.png" width="300" alt="On the phone, someone says: We are going camping in July. Find me a used tent for two, up to 100 euros."><br><b>You say it,</b> wherever you are, and go on with your day.</td>
<td width="50%" valign="top"><img src="docs/images/story-2.png" width="300" alt="The chat of the agent: it looks through ads, leaves some out and finds one that fits"><br><b>An agent works on it.</b> You can look in, but you don't have to.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/desk-inbox.png" width="300" alt="A card: tent for two, 90 euros, write to the seller? With the price against the limit, the exact message, and two buttons"><br><b>One card comes back,</b> with the exact text that would go to the seller. You tap, or you ask something first.</td>
<td width="50%" valign="top"><img src="docs/images/story-4.png" width="300" alt="The task: the seller answered, pick-up on Saturday at 11"><br><b>It goes on without you.</b> The next card comes when you are needed again.</td>
</tr>
</table>

## 2. A system that keeps everything in its place

You talk to one agent. It hands the work to others, as many at once as needed, and stays free to talk. How they work is up to them. What is worked on, and what they know, has a fixed place, so nothing sinks in a chat.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/chats.png" width="300" alt="A list of chats showing which are running, waiting or failed"><br><b>Parallel work.</b> Every agent has a chat of its own. You see who is at it, who waits and what failed.</td>
<td width="50%" valign="top"><img src="docs/images/desk-tasks.png" width="300" alt="The task list, grouped by topic"><br><b>Tasks.</b> What can be settled while talking is settled. What stays open becomes a task, and it outlives the chat.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/desk-task.png" width="300" alt="One task with where it stands and what it waits for"><br><b>Where it stands.</b> Each task says it in a line or two, for you and for the next agent.</td>
<td width="50%" valign="top"><img src="docs/images/knowledge.png" width="300" alt="The knowledge tab: what agents know about you, your notes, their rules and skills"><br><b>Knowledge.</b> What you told one agent, all of them can look up. And you can read everything they know and are told.</td>
</tr>
</table>

## 3. It improves itself, with you

Every day an agent looks through the chats: what went well, what went wrong, and how it came to that. You go through the findings like any other card and decide what changes.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/desk-improve.png" width="300" alt="A list of what went wrong and what went well, one entry opened with the reason"><br><b>Findings,</b> with the reason, not only the mistake.</td>
<td width="50%" valign="top"><img src="docs/images/cases.png" width="300" alt="A case about a booking page: the situation, the fact that decides it, what went wrong"><br><b>What is worth keeping</b> you make into a case together: the situation, and the one fact that decided it.</td>
</tr>
</table>

## 4. Good judgement instead of rigid rules

The usual way to teach an agent is a new rule after every mistake. But a rule decides situations nobody has looked at yet. The more rules there are, the more rigid the agent gets. So what is kept here is what happened and why, and the agent judges the next situation by that. Only a few rules stay, for what must never go wrong: nothing goes to other people without your OK, for example.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/rule.png" width="300" alt="A rule: no tents over 3 kg. Next summer you go by car, and the rule hides the big tent that would be right."><br><b>A rule</b> remembers only the outcome.</td>
<td width="50%" valign="top"><img src="docs/images/case.png" width="300" alt="A case: you said no to a 4 kg tent because you carry it. Next summer you go by car, and the agent shows you the big one."><br><b>A case</b> remembers the reason.</td>
</tr>
</table>

Not finished yet: with enough cases you can test a change, and see whether the agents really judge better with it.

## The ideas in full

Two illustrated pages:

- **[Talking and seeing](https://claude.ai/artifact/LhiUw2ndR4f3Kt6a7cQ7PF)**: every place where you and the agents meet, and what each is for.
- **[Self-learning without becoming rigid](https://claude.ai/artifact/YX3UUx8UntiRLZWVLH9Jzh)**: how agents can learn from cases instead of rules.

## What it consists of

The agents are run by [bb](https://getbb.app), an app in which several agents such as Claude Code work side by side, each in its own chat. They were made for programming, but they can also search, write and organise. You need one that you are signed in to; everything here was made with Claude Code. Setting it up takes a terminal, and a computer or server of yours that stays on. These parts are added:

| | |
|---|---|
| **[Desk](https://github.com/Philipp258/bb-desk)** | The app in the dark pictures: cards, tasks, chats. It's a plugin for bb. |
| **[Dictate & Delegate](https://github.com/Philipp258/dictate-and-delegate)** | A voice app for Android and Mac, to talk to your agent from anywhere. Optional; you can also type. |
| **[dd-link](https://github.com/Philipp258/dd-link)** | Connects the voice app to your agent. |
| **This repository** | The setup steps, and what the agents are told to start with: a short set of rules, a place for notes, and two skills (instructions an agent reads when it needs them). |

What the agents can reach, such as websites, mail or your calendar, depends on what you connect. That they ask before something goes to other people is one of the rules they start with; it isn't enforced by the program.

The one agent you talk to is called the **chief of staff**, or chief, in the steps below.

## Set it up

Each step works without the ones after it.

1. **bb.** Install [bb](https://getbb.app) on the machine your agents should run on, and sign in to an agent (everything here was made with Claude Code).
2. **Desk.** `bb plugin install git:https://github.com/Philipp258/bb-desk.git`
3. **Your own folder.** Copy [`starter/`](starter) to a place of your own, for example `~/agents`. It holds the chief's rules (`CLAUDE.md`) and a folder for notes. Read the rules and change what doesn't fit you.
4. **The skills.** Copy the folders in [`skills/`](skills) into the `skills` folder of bb's data folder (`bb status` prints where that is). bb finds them by itself.
5. **The chief.** Make your folder a project in bb. The first command prints the project's id; put it in place of `proj_…` in the second, which starts the chat you will talk to:

   ```sh
   bb project create --name Agents --root ~/agents
   bb thread spawn --project proj_… --environment ~/agents --provider claude-code --title "Chief of staff" \
     --prompt "You are my chief of staff. Read the skills chief-of-staff and desk, then run: bb desk setup --notes $HOME/agents/notes --rules $HOME/agents/CLAUDE.md"
   ```

   With another agent, put its id after `--provider` (`bb provider list` shows them). Then open Desk in bb; the first time, bb asks a few questions of its own (agent, projects, plugins, devices). New chats know how to use Desk by themselves.
6. **Collecting findings** (optional). A job that looks through the last day's chats: [jobs/collect-findings.md](jobs/collect-findings.md).
7. **Voice** (optional). Install [dd-link](https://github.com/Philipp258/dd-link) on the same machine; its setup asks which chat it should talk to, and that is the chief's. Then install the [voice app](https://github.com/Philipp258/dictate-and-delegate) on your phone or Mac.

On the phone, bb's own remote access gets you to Desk from anywhere (Settings → Remote access in bb).

## Yours and general

Keep apart what is general and what is yours, so that you can update the one without touching the other:

| General, from these repositories | Yours, in your own folder |
|---|---|
| Desk, the voice app, the link service, the skills | The chief's rules, your notes, your own skills, your jobs, Desk's database |

Rules and notes are worth keeping in a git repository of your own, a private one. Two setups, say one at home and one at work, are two folders on two bb servers. Nothing here connects them; the voice app can hold a link to each.

## What it doesn't do yet

- It needs bb. The voice app and dd-link also work with Claude Code alone or any command, Desk doesn't.
- It was built and is used by one person, on Linux with Claude Code. On a Mac the steps above were gone through once on a new, empty bb, but without a signed-in agent, so no agent has answered there yet. Other agents, several users on one server, and Windows aren't tried.
- There is no installer for the whole; the steps above are the setup.
- The part of the self-learning idea that tests changes against the cases is a description and a skill, not a finished program. Collecting, making cases and the changelog are in Desk.
- The programs change quickly; there are no promises about staying compatible.

MIT, see [LICENSE](LICENSE).
