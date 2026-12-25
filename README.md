# Agent system

**Get things done with AI agents while spending as little of your attention as possible. You say what you want, from anywhere. Agents work on it side by side. Only what needs you comes back, one card at a time, and nothing gets lost on the way.**

Agents can do a lot by now. What runs short is you. Saying what you want takes typing. Ten agents are ten chats to keep in your head. And what you corrected last week you correct again, or it became a rule that now gets other things wrong.

This is a working setup built around those three problems. It runs on your own machine, with agents you already have (Claude Code and others), and all of its own parts are open source.

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/story-1-dark.svg"><img src="docs/readme/story-1-light.svg" width="176" alt="Step 1: a phone with any app open. You press a key and say: a used tent for two, up to 100 euros."></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/story-2-dark.svg"><img src="docs/readme/story-2-light.svg" width="176" alt="Step 2: a chief chat with three chats below it, working at the same time: tent, route, packing."></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/story-3-dark.svg"><img src="docs/readme/story-3-light.svg" width="176" alt="Step 3: one card in the inbox. Tent for two, 90 euros, with a picture, your limit, and the buttons Send it and Not this one."></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/story-4-dark.svg"><img src="docs/readme/story-4-light.svg" width="176" alt="Step 4: the task Camping trip, with where it stands: tent picked, route in work, stove waiting for you."></picture>
</p>

1. **Say it.** Press a key in any app and talk, or type. *"I want to go camping in June. Find a used tent for two, up to €100, and plan the rest."*
2. **Agents work.** One chat, the chief, takes it and hands the parts to chats of their own. They run at the same time, on your computer or a server, while you do something else.
3. **One card comes back.** A find, a question, a draft, a result. It starts with what it is about, shows the few facts that decide it, and you answer with a tap or in your own words.
4. **It stays tracked.** What is still open is a task with one line on where it stands. It is there tomorrow and in a month, whatever happened to the chat.

Every example on this page is made up.

## The three ideas

### 1. Talk and see

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/streams-dark.svg"><img src="docs/readme/streams-light.svg" width="720" alt="Two ways to the same agents. By voice: dictation, a call, a meeting. On screen: cards, tasks, pages."></picture></p>

Speaking is the quickest way to say what you want. Looking is the quickest way to take in what came out. So there are two ways to the same agents, and you take the one that suits the moment.

- **By voice.** Dictate in any app and send it to your agent. Talk with it hands-free in a call while your hands are busy; it answers aloud and you can talk over it. Or let it follow a meeting and keep a page of it.
- **On screen.** Cards to answer, tasks to look up, chats to step into, and whole pages an agent builds when a result needs more than a paragraph: a comparison, a map, a small app.

What can be settled while you talk is settled then. Only what is still open afterwards becomes a task.

### 2. One place where nothing gets lost

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/nouns-dark.svg"><img src="docs/readme/nouns-light.svg" width="720" alt="Three things kept apart. Chats are where agents work. A task is what is worked on, and it lasts. A card is how a task reaches you: one step, then it is gone."></picture></p>

With many agents, what matters sinks in long chats. So the work is kept apart from the chats:

- A **chat** is only where an agent works. Agents decide how many they need, and you can step into any of them.
- A **task** is what is being worked on. It lasts for days or months, has a priority, says who has it (you or an agent), and carries one line that is kept current: where it stands.
- A **card** is how a task reaches you. It is written once, answered in one step, and then gone. You go through cards one at a time, most urgent first, so you never face everything at once.

Two more things live in the same place. **Knowledge:** everything your agents know about you and everything they are told (notes, rules, skills) is plain text you can read in the app. **Jobs:** what runs on a schedule, when it runs next, and how the last run went.

This is the app, Desk, on a phone:

<p align="center">
<img src="docs/readme/desk-inbox.png" width="250" alt="Desk, Inbox: a card about a tent for two for 90 euros, with its context, a picture, two meters, the exact message that would go to the seller, and the buttons Send it and Not this one.">
<img src="docs/readme/desk-tasks.png" width="250" alt="Desk, Tasks: tasks under the topics Agents, Home and Work, each with who has it and how urgent it is.">
<img src="docs/readme/desk-improve.png" width="250" alt="Desk, Improve: a list of findings, what went well and what went wrong, one of them opened.">
</p>

### 3. Judgement, not rules

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/rules-cases-dark.svg"><img src="docs/readme/rules-cases-light.svg" width="720" alt="The same reactions twice, as dots for liked and not liked. Left, two straight rule lines cut the field and four dots land on the wrong side. Right, no lines: a soft outline follows the liked dots."></picture></p>

Correct an agent and it usually writes itself a rule. Send back one spicy dish, and the rule says you never eat spicy food. A rule decides situations nobody has looked at, so it gets some of them wrong, and every repair adds another rule. The agent doesn't get smarter. It gets more rigid.

Taste and judgement don't fit into rules. So the moment itself is kept, made small: a **case**. What was asked, what came out, and the one fact that decided it. Many cases together show what you want, the way a line never can. And a case can be run again, so a change to your agents can be checked against what actually happened to you.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/loop-dark.svg"><img src="docs/readme/loop-light.svg" width="720" alt="A loop around a growing collection of cases. One: collect what went well or wrong. Two: make cases, with you. Three: check a change against the cases. Four: you approve. One, two and four work today; three is described, not built."></picture></p>

It never runs by itself. A job only collects. Which moment becomes a case, and which change goes live, is yours to say, on a card.

Rules keep their place where a thing is predictable and a mistake can't be undone: *nothing goes to other people without my OK* is a good rule. The [starter set](starter/CLAUDE.md) has seven of them, and that is meant to stay a short list.

## What you can count on

- **You decide.** Nothing goes to other people, becomes public or costs money without your OK. A card that sends something shows the exact text that goes out.
- **Nothing fails silently.** A job that failed is red in the list and puts a card in your inbox, with the reason.
- **Nothing is hidden.** What an agent knows and is told, you can read. What it changed about itself is in a changelog.
- **It is yours.** It runs on your machine, with your own agent subscriptions and keys. There is no account and no server of this project.

These are things the agents are told and the app is built around. They are not locks: an agent has the permissions you give it in bb.

## The parts

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/parts-dark.svg"><img src="docs/readme/parts-light.svg" width="720" alt="How the parts fit. You talk to the voice app on your phone or Mac. It reaches the chief chat through the link service. The chief hands work to other chats. All of them write cards and tasks into Desk, which you see and answer in a browser or on the phone. Chief, chats and Desk run in bb on your own machine."></picture></p>

Each part is a repository of its own and works without the others.

| Part | What it is | Works without the rest as |
|---|---|---|
| [**Desk**](https://github.com/Philipp258/bb-desk) | The app: Inbox, Chat, Tasks, Knowledge, Improve. A plugin for bb. | an inbox and task list for any agents in bb |
| [**Dictate & Delegate**](https://github.com/Philipp258/dictate-and-delegate) | The voice app for Android and Mac: dictation in any app, calls, meetings. | a dictation app |
| [**dd-link**](https://github.com/Philipp258/dd-link) | The small service between the voice app and your agent. | a voice line to Claude Code alone, or to any program |
| **This repository** | The ideas as two pages, two skills (`chief-of-staff`, `self-learning`), a starter set of rules and notes, and the job that collects findings. | reading |

[bb](https://getbb.app) is not part of this project. It is a free, open-source app that runs coding agents as chats on your own machine and lets you reach them from a browser or phone. The agents themselves are whatever you are signed in to; everything here was made and used with Claude Code.

Two illustrated pages show the ideas in full:

- [Talking and seeing](https://claude.ai/artifact/LhiUw2ndR4f3Kt6a7cQ7PF): every screen where you and the agents meet, sketched, and what each is for.
- [A self-learning agent that keeps cases, not rules](https://claude.ai/artifact/YX3UUx8UntiRLZWVLH9Jzh): the third idea in full.

## Set it up

Each step works without the ones after it.

1. **bb.** Install [bb](https://getbb.app) on the machine your agents should run on, and sign in to an agent.
2. **Desk.** `bb plugin install git:https://github.com/Philipp258/bb-desk.git`
3. **Your own folder.** Copy [`starter/`](starter) to a place of your own, for example `~/agents`. It holds the chief's rules (`CLAUDE.md`) and a folder for notes. Read the rules and change what doesn't fit you.
4. **The skills.** Copy the folders in [`skills/`](skills) into the `skills` folder of bb's data folder (`bb status` prints where that is). bb finds them by itself.
5. **The chief.** Make your folder a project in bb. The first command prints the project's id; put it in place of `proj_…` in the second, which starts the chat you will talk to:

   ```sh
   bb project create --name Agents --root ~/agents
   bb thread spawn --project proj_… --environment ~/agents --provider claude-code --title "Chief of staff" \
     --prompt "You are my chief of staff. Read the skills chief-of-staff and desk, then run: bb desk setup --notes $HOME/agents/notes --rules $HOME/agents/CLAUDE.md"
   ```

   With another agent, put its id after `--provider` (`bb provider list` shows them). Then open Desk in bb and ask the chief for something.
6. **Collecting findings** (optional). A job that looks through the last day's chats: [jobs/collect-findings.md](jobs/collect-findings.md).
7. **Voice** (optional). Install [dd-link](https://github.com/Philipp258/dd-link) on the same machine; its setup asks which chat it should talk to, and that is the chief's. Then install the [voice app](https://github.com/Philipp258/dictate-and-delegate) on your phone or Mac.

To reach Desk from your phone, turn on bb's remote access (Settings → Remote access in bb).

## Yours and general

What is here is general. What makes it yours stays in a folder of your own, so you can update the one without touching the other.

| General, from these repositories | Yours, in your own folder |
|---|---|
| Desk, the voice app, the link service, the skills | The chief's rules, your notes, your own skills, your jobs, Desk's database |

Two setups, say one at home and one at work, are two folders on two machines. Nothing here connects them. The Android voice app can hold a link to each.

## Where it stands

- **One person built it and uses it every day**, on Linux with Claude Code: the voice app for months, Desk since December 2026. Other agents, several people on one server and Windows are not tried. On a Mac the setup above was gone through once, up to the point where an agent would answer.
- **The third idea is the youngest.** Collecting, making cases with you and the changelog are in Desk. Checking a change against the cases is a method described in the `self-learning` skill, not a program.
- **It needs bb** for Desk. The voice app and dd-link also work with Claude Code alone.
- **Desk sends no notifications.** The inbox is a place you go to. Answers to something you dictated stand in your conversation with the agent; dd-link can only tell you, by a command of your choice, when a message got no answer or a new device connected.
- **Calls are made for English; German works too**, other languages are not tried. The voice app needs your own keys at the model providers.
- **There is no installer** for the whole; the steps above are the setup. The programs change quickly, with no promise to stay compatible.

MIT, see [LICENSE](LICENSE).
