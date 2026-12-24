# The job that collects findings

Once a day an agent looks through the last day's chats and Desk's cards and notes what went well and what didn't. It only collects: it makes no cases and changes nothing.

Set up Improve once, in the chat where you want to talk about improvements (it can be the chief, or a chat of its own). It needs a task for its cards:

```sh
bb desk task new --title "Self-improvement" --priority later --topic Agents
bb desk improve setup --task task_… --chat thr_…     # the ids the commands print
```

Then save the text below as `collect-findings.txt` and make the job from it:

```sh
bb automation create --name "Collect findings" --project proj_personal \
  --cron "30 3 * * *" --timezone Europe/London \
  --prompt "$(cat collect-findings.txt)"
```

```text
Collect findings for the last 24 hours. Read the skill "findings" first and follow it.

Look through the chats that were active (bb thread list, bb thread log) and through Desk's cards (bb desk card list --since …). Skip runs of this job. Check bb desk finding list so that nothing is noted twice.

You only collect: no cases, no changes to rules, skills or notes, nothing sent to anyone.

End with one line: how many chats you read, how many findings you added, and what you couldn't read.
```

So that a failed run shows up in your inbox under that task: `bb desk job link auto_… --task task_…`. To try the job at once: `bb automation run auto_… --project proj_personal`.

It uses your agent's normal limits, more on days with many chats. Pause it any time in bb's automations.
