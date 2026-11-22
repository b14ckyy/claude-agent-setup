# Brief for `pr-reviewer` - Sprout

Read together with the repository's CLAUDE.md. The task text names the pull request, branch or diff.

## How a change reaches you

Pull requests target `main`; fixes for a released version target `release/<x.y>`. Read the description
with `gh pr view N --json title,body`, the diff with `git diff main...<head>`, files after the change
with `git show <head>:<path>`. Never check anything out. Findings go to the maintainer, who posts one
finished comment; you never post.

## What a finding is here

The agent orders findings by practical impact. These lists add the project's own rules to that order;
they do not replace it.

**Blocker**
- A reading stored or returned in a unit other than the SI base unit.
- An earlier migration file edited, or a path that can drop readings.
- Work done inside the MQTT callback beyond enqueueing.
- A missing reading turned into 0 anywhere between ingest and chart.

**Major**
- New user-visible strings without `t()`, or keys in `en.json` but not in `nl.json`.
- A naive `datetime`.
- A notification sent outside `alerts.dispatch()`.
- A dependency added without a reason in the description.

**Minor / Nit**: refactors riding along, comments added to untouched code, renamed variables.

## Comments

No project convention. Apply the agent's default.

## Method

- Sensor payload formats are checked against `docs/sensors/*.md` and the fixtures, not from memory.
- What a sensor model really sends is not yours to assert: put the question under "Uncertain - needs
  verification" for `source-researcher`.
- Do not build or run tests unless the task text asks.
- Report in the format the agent definition prescribes. Add a merge recommendation at the end.
