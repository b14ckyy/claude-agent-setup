# Installation - for the Claude session

You are the Claude Code session of someone who wants this agent setup. Work through the steps in
order. Ask the user where a step says so; do not guess facts about their project.

Nothing here is committed or pushed by you. Never delete a file of the user's without asking.

## Step 1 - look at what is there

- `~/.claude/agents/`: which agents exist already, and which of them have the same name as one in
  this package (`build-worker`, `pr-reviewer`, `bug-hunter`, `source-researcher`, `docs-writer`,
  `changelog-keeper`, `Explore`).
- `~/.claude/CLAUDE.md`: does it exist, does it already say anything about agents or delegation.
- The project repository: its `CLAUDE.md`, and whether `.claude/agent-briefs/` exists.
- Whether `.claude/` is ignored by git in that repository (`git check-ignore .claude`).

Tell the user what you found in a few lines before changing anything.

## Step 2 - back up

Copy everything you are about to replace or edit into `~/.claude/backup-before-agent-setup-<YYYY-MM-DD>/`,
keeping the structure. That is: same-named agent files, `~/.claude/CLAUDE.md`, the project's
`CLAUDE.md`, an existing `.claude/agent-briefs/`.

## Step 3 - agents

1. Copy `agents/*.md` from this package to `~/.claude/agents/`. For a same-named agent that already
   exists, show the user the difference and ask which one to keep.
2. Ask the user which models their plan offers. If `opus` or `sonnet` is not available to them, change
   the `model:` lines accordingly, and remove `effort:` lines for models without effort levels.
3. Ask which agents they do not want and leave those out. If `pr-reviewer` is left out, remove the
   sentence in `build-worker.md` that tells it to read the defeat pass from `pr-reviewer.md`.
4. Run `claude plugin validate ~/.claude/agents`. Every agent file must begin with `---` as its first
   bytes, without a BOM.

## Step 4 - global CLAUDE.md

Show the user `claude-md/global-delegation.md` and ask whether to add it to `~/.claude/CLAUDE.md` as
it is. Translate it if their `CLAUDE.md` is in another language. If the file already has rules about
delegation, propose one merged section instead of two that can contradict each other.

Remove from the list of agents in that section any agent left out in step 3.

## Step 5 - project briefs

For every agent the user keeps, fill `project-template/.claude/agent-briefs/<agent>.md` for their
repository and write it to `<repo>/.claude/agent-briefs/<agent>.md`.

- Fill each `<placeholder>` from what you can verify in the repository: the directory tree, the
  package manifests, the CI configuration, the existing `CLAUDE.md`, the contributing guide. Check
  commands come from the manifests and the CI files, and you run each one once to confirm it works
  before you write it down.
- What you cannot verify, ask. "Rules that bite" and the examples under "How a finding is ranked" in
  particular come from the user: ask which mistakes keep happening in this project and what they would
  refuse to merge. Do not invent rules to fill the section.
- The rank criteria in the reviewer brief are general and stay. Ask the user only whether one cannot
  occur in their project and whether one is missing, and what "outside itself" means there.
- A section that has nothing for this project is deleted, not left with a placeholder.
- Keep each file to about one screen page. `example/` shows the level of detail.
- Do not copy anything from `example/`; that project is invented.

Then show the user `claude-md/project-agents.md` and add it to the project's `CLAUDE.md` once they
have decided the review rule (which changes need a review, who may waive it).

If `.claude/` is not ignored by git, ask whether the briefs should be committed (shared with other
contributors) or kept local (add `.claude/agent-briefs/` to `.gitignore`).

## Step 6 - verify and report

- `claude plugin validate ~/.claude/agents` passes.
- No `<placeholder>` is left in any installed brief (`grep -n "<[a-z /.-]*>"`).
- Tell the user to start a new session and check `/agents`: agents and `CLAUDE.md` are loaded at
  session start, so the current session does not have them yet.

Report: where the backup is, which agents were installed and with which models, what was added to
which `CLAUDE.md`, which brief sections are still thin because the user had no answer yet.

Suggest one test to the user: give `pr-reviewer` a merged change whose problems they already know, and
`bug-hunter` a past bug with a known cause. That shows quickly whether the briefs carry enough.
