## Agents in this project

- Standing rules per agent are in `.claude/agent-briefs/<agent>.md`. Each agent reads its own file before it starts; the main session does not repeat them in the task text.
- The task text carries only what is specific to the task: the goal, the files or the diff, the behaviour that must be preserved, the acceptance check.
- No agent commits, pushes or stages. The main session commits after it has checked the result against the code.

### Review

<!-- Decide and state: which changes need a pr-reviewer pass before they are merged, and who may waive it. Example: -->
- Every code change gets one `pr-reviewer` pass over `<base>...HEAD` before the pull request is opened. Documentation-only changes are exempt.
- A review task names:
  - what is reviewed: the diff range;
  - what the change can break: three to five concrete questions;
  - what is out of scope: areas the diff does not touch, and what has been checked already;
  - whether to build or run tests (normally not).
- The questions set the focus. They do not replace the agent's own scope and defeat pass, which always cover everything the diff touches.
- The surroundings stay part of every review: the comments of each piece the diff touches, and the functions the changed code calls or is called by, one level out. Not further.
