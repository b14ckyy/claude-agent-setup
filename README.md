# Claude Code agent setup

A small set of subagents for Claude Code, plus the rule files that make a main session actually use
them: seven user-level agents, a delegation rule for your global `CLAUDE.md`, and per-project brief
templates.

It comes out of daily work on a mid-sized desktop application (Rust backend, web frontend, several
protocols to third-party firmware), maintained by one developer with Claude writing the code. The
project's own rules are not in here; the templates show where yours go.

## The idea

One main session plans, delegates, checks and commits. Agents do the tool-heavy work in their own
context and hand back a report.

Rules live in three layers, and each layer holds only what the layer above cannot know:

| Layer | File | Holds | Changes |
|---|---|---|---|
| Role | `~/.claude/agents/<agent>.md` | how the role works in any repository: method, limits, report format | rarely |
| Project | `<repo>/.claude/agent-briefs/<agent>.md` | what this role needs in this repository: the tree, check commands, rules that bite, how a finding is ranked here | when the project changes |
| Task | the text the main session sends | this one task: goal, files or diff, what must be preserved, acceptance check | every time |

The repository's `CLAUDE.md` sits across all three: every agent loads it. Subagents do not see the
main session's memory, which is why project rules for agents have to be in files.

## The agents

| Agent | Does | Writes |
|---|---|---|
| `build-worker` | implements features, refactors and larger fixes, runs the checks, self-reviews before handing back | source code |
| `pr-reviewer` | reviews a diff against a fixed list of questions that past reviews got wrong | nothing |
| `bug-hunter` | traces a symptom to its root cause and proposes a minimal fix | nothing |
| `source-researcher` | answers questions about third-party code and protocols from the actual source, with citations | nothing |
| `docs-writer` | writes documentation from the code and cites what each statement was checked against | documentation |
| `changelog-keeper` | derives changelog entries from commits, in the project's format | changelogs |
| `Explore` | finds things in the repository; replaces the built-in agent of the same name with a cheaper model | nothing |

No agent commits or pushes. Only three can edit files at all.

Two things in the prompts are worth reading even if you write your own agents:

- **The defeat pass** in `agents/pr-reviewer.md`. Nine questions the reviewer has to answer with
  evidence for every new branch, guard or arithmetic line: who writes this value later, which modes
  must not get the new behaviour, which input did the old code accept that the new code rejects, what
  are the units on both sides, and so on. They exist because the misses in earlier reviews were code
  that had been read and judged correct. `build-worker` runs the same list on its own diff.
- **The report formats.** Each agent separates what it verified from what it assumes, and says what
  it did not check.
- **Ranks by definition** in the reviewer's brief template. Blocker, Major and Minor are defined by
  what a finding does; the project's known cases follow as examples. A list of cases alone invites
  the reviewer to rank everything else at will. `build-worker` checks its own diff against the same
  criteria before it hands back, so the review is spent on what the implementer could not see.

## When the main session delegates

`claude-md/global-delegation.md` is a section for your global `CLAUDE.md`. Without it, a main session
tends to write most code itself: the Agent tool's own description advises restraint. The rule draws
the line by size of the change, not by number of files: new features, refactors and restructuring go
to `build-worker`; a fix that touches one function stays in the main session. If the change is
smaller than the brief the agent would have to read, delegating costs more than it saves.

## Narrow briefs

The task text decides how long an agent runs. A review task that says "review this branch" makes the
reviewer read widely; one that names the diff range and three to five things the change can break
keeps it focused. In the project this comes from, a broad review task cost 47 tool calls for a
one-line fix, a task with five questions 12 to 18.

The questions set the focus. They do not replace the reviewer's own list, which always covers
everything the diff touches, and the surroundings stay part of it: the comments of each piece the
diff touches, and what the changed code calls or is called by, one level out.
`claude-md/project-agents.md` has the wording for a project `CLAUDE.md`, and `example/task-texts.md`
shows three task texts.

## Install

Clone or download this repository, open Claude Code in the project you want to set up, and say:

> Read INSTALL.md in `<path to this folder>` and set this up for me.

`INSTALL.md` is written for the Claude session. It backs up what you have, installs the agents,
shows you the `CLAUDE.md` sections before adding them, and fills the brief templates from your
repository together with you.

By hand: copy `agents/*.md` to `~/.claude/agents/`, add the two sections from `claude-md/` to your
global and project `CLAUDE.md`, and copy `project-template/.claude/agent-briefs/` into your
repository.

## Adapting it

- **Models.** The agents use the aliases `opus` and `sonnet`. Change the `model:` and `effort:` lines
  to what your plan offers. The reviewer and the bug hunter are set to the highest effort on purpose.
- **Agents you do not need.** Delete the file and its brief template. Nothing depends on a specific
  agent except `build-worker`, which reads the defeat pass from `pr-reviewer.md`.
- **Your own agents.** `agents/README.md` has the authoring rules. The important one: say in the
  `description` when the agent is used and when it is not, because that is what the main session
  decides by.
- **Private briefs.** If your briefs contain things you do not want in a public repository, add
  `.claude/` to `.gitignore` and keep them local.

## What is in this repository

```
agents/                              the seven agents and their authoring rules  -> ~/.claude/agents/
claude-md/global-delegation.md       section for ~/.claude/CLAUDE.md
claude-md/project-agents.md          section for <repo>/CLAUDE.md
project-template/.claude/agent-briefs/   brief templates with placeholders      -> <repo>/.claude/agent-briefs/
example/                             the templates filled in for an invented project
INSTALL.md                           installation steps for the Claude session
```

## License

MIT, see `LICENSE`.
