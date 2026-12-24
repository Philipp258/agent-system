# Agent system

A way to work with a team of agents by talking and seeing: you say what you want, from the phone or the computer; agents do it in chats of their own; what needs you comes back as one card at a time; and what went well or wrong becomes something they can be checked against.

This repository describes the whole, and holds the parts that belong to no single program. The programs are repositories of their own, each usable without the others.

| | What it is | Where |
|---|---|---|
| **Desk** | The app: inbox, chats, tasks, knowledge, self-improvement. A plugin for [bb](https://getbb.app), which runs the agents. | [bb-desk](https://github.com/Philipp258/bb-desk) |
| **Dictate & Delegate** | The voice app for Android and Mac: dictate anywhere, talk to your agent in calls. | [dictate-and-delegate](https://github.com/Philipp258/dictate-and-delegate) |
| **dd-link** | The small service between the voice app and your agent. | [dd-link](https://github.com/Philipp258/dd-link) |
| **This repository** | The ideas, two skills, a starter set of rules and notes, and the job that collects findings. | here |

```mermaid
flowchart LR
    you(("You"))
    voice["Dictate & Delegate<br/>phone, Mac"]
    link["dd-link"]
    subgraph bb["bb, on your computer or server"]
        chief["The chief<br/>one chat for everything"]
        helpers["Chats for the work"]
        desk["Desk<br/>inbox · tasks · knowledge · improve"]
    end
    you -- talk --> voice --> link --> chief
    chief -- hands on --> helpers
    chief & helpers -- cards, tasks --> desk
    desk -- see, answer --> you
```

## The ideas

Two pages, made to be looked at. Download them and open them in a browser (GitHub shows only their source):

- **[Talking and seeing](docs/talking-and-seeing.html)**: every surface where you and the agents meet, sketched, and what each is for. Self-improvement included.
- **[A self-learning agent that keeps cases, not rules](docs/self-learning.html)**: how agents can learn from what happened without getting more rigid.

In short: chats are where agents work, tasks are what is worked on, and cards are how a task reaches you. Collecting what went well or wrong runs by itself; what follows from it, you decide.

## Set it up

Each step works without the ones after it.

1. **bb.** Install [bb](https://getbb.app) on the machine your agents should run on, and sign in to an agent (everything here was made with Claude Code).
2. **Desk.** `bb plugin install git:https://github.com/Philipp258/bb-desk.git`
3. **Your own folder.** Copy [`starter/`](starter) to a place of your own, for example `~/agents`. It holds the chief's rules (`CLAUDE.md`) and a folder for notes. Read the rules and change what doesn't fit you.
4. **The skills.** Copy the folders in [`skills/`](skills) into the `skills` folder of bb's data folder (`bb status` prints where that is). bb finds them by itself.
5. **The chief.** Make your folder a project in bb and start a chat in it that knows who it is:

   ```sh
   bb project create --name Agents --root ~/agents      # prints the project's id
   bb thread spawn --project proj_… --environment ~/agents --provider claude-code --title "Chief of staff" \
     --prompt "You are my chief of staff. Read the skills chief-of-staff and desk, then run: bb desk setup --notes $HOME/agents/notes --rules $HOME/agents/CLAUDE.md"
   ```

   With another agent, put its id after `--provider` (`bb provider list` shows them). Then open Desk in bb; the first time, bb asks a few questions of its own (agent, projects, plugins, devices). New chats know about it from now on. A chat started in the first minute after installing Desk may not have its skills yet; it gets by with `bb desk --help`, later ones have them.
6. **Collecting findings** (optional). A job that looks through the last day's chats: [jobs/collect-findings.md](jobs/collect-findings.md).
7. **Voice** (optional). Install [dd-link](https://github.com/Philipp258/dd-link) next to bb with the chief's chat behind it, and the [voice app](https://github.com/Philipp258/dictate-and-delegate) on your phone or Mac.

On the phone, bb's own remote access gets you to Desk from anywhere (Settings → Remote access in bb).

## Yours and general

Keep apart what is general and what is yours, so that you can update the one without touching the other:

| General, from these repositories | Yours, in your own folder |
|---|---|
| Desk, the voice app, the link service, the skills | The chief's rules, your notes, your own skills, your jobs, Desk's database |

Rules and notes are worth keeping in a git repository of your own, a private one. Two setups, say one at home and one at work, are two folders on two bb servers. Nothing here connects them; the voice app can hold a link to each.

## What it doesn't do yet

- It needs bb. The voice app and dd-link also work with Claude Code alone or any command, Desk doesn't.
- It was built and is used by one person, on Linux with Claude Code. On a Mac (macOS 26) the steps above were gone through once on a new, empty bb, up to the point where an agent answers: there was no sign-in for it there. Other agents, several users on one server, and Windows aren't tried.
- There is no installer for the whole; the steps above are the setup.
- The part of the self-learning idea that tests changes against the cases is a description and a skill, not a finished program. Collecting, making cases and the changelog are in Desk.
- The programs change quickly; there are no promises about staying compatible.

MIT, see [LICENSE](LICENSE).
