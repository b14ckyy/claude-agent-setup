# Agent briefs for this project

One file per agent, named after the agent (`build-worker.md`, `pr-reviewer.md`, ...). The agent reads
its own file before it starts a task. The file holds the project's **standing** rules for that role.

What belongs here:
- Facts the agent needs on every task in this repository: where things are, which commands to run,
  which rules bite, what a finding or a finished task looks like here.
- Only what the agent cannot see quickly in the code or in CLAUDE.md.

What does not belong here:
- The task itself. Goal, files, branch and acceptance check arrive with the task text.
- One-off briefs for a single feature. Write those into the task text or a scratch file and delete
  them when the feature is done.
- Rules that apply to everyone. Those go into CLAUDE.md, which every agent loads anyway.
- History: how a rule came about, what was tried before.

Keep each file to about one screen page. An agent reads it in full on every run.

Delete the files of agents you do not use. An agent without a brief still works: it follows
CLAUDE.md and the task text.
