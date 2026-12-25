# Brief for `build-worker` - <project name>

Read together with the repository's CLAUDE.md. The task text names the files, the behaviour and the
acceptance check; this file holds what every implementation task here needs.

## The tree

| Area | Where | Notes |
|---|---|---|
| <frontend / backend / tools / docs> | `<path>` | <language, framework, layering rule in one phrase> |
| ... | ... | ... |

<Line endings and encoding if they are unusual. Primary OS and shell.>

## Check commands - run them and report their real output

```
<command>    # <when to run it, what counts as a pass>
<command>    # ...
```

<What the agent must never run: the application itself, device or release builds, anything slow or with
side effects. Say who does those instead.>

## Tests

- <Where tests live and how new ones are named.>
- <Portability rule: no absolute paths, no machine-specific fixtures; how optional real-data tests are gated.>

## Git

- <Which branch to work on; which branches are never touched directly.>
- Never commit, never push, never stage. Uncommitted changes you did not make stay exactly as they are
  and are listed in the report.

## Rules that bite

<The five to ten project rules that implementations break most often. One line each, concrete enough
to check: the shared component to use, the forbidden construct, the invariant that must hold.>

- **<topic>**: <rule>.
- **<topic>**: <rule>.

## Before handing back

Read "How a finding is ranked" in `.claude/agent-briefs/pr-reviewer.md` and check your own diff against
every Blocker and Major criterion, and its comment lines against the comment rule that brief names.
Report per criterion: checked / found and fixed / found and left (with the reason). The review that
follows is for what you could not see, not for what these lists already name.

## Report

Files changed with `path:line` per hunk; each check command and its real outcome; anything you saw but
did not touch; open points. Verified and assumed kept apart.
