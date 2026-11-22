# Brief for `pr-reviewer` - <project name>

Read together with the repository's CLAUDE.md. The task text names the pull request, branch or diff.

## How a change reaches you

<Where pull requests come from (forks, feature branches) and which branches they target. How to read
the description and the diff without checking anything out, e.g. `git diff <base>...<head>` and
`git show <head>:<path>`. Who posts the result: normally the main session or the maintainer, never you.>

## What a finding is here

The agent orders findings by practical impact. These lists add the project's own rules to that order;
they do not replace it.

**Blocker**
- <A change that breaks behaviour for users of a released version.>
- <A violated invariant that can lose or corrupt data.>
- <...>

**Major**
- <A project rule whose violation causes real follow-up work: missing translations, forbidden construct,
  missing marker in the commit message, ...>
- <...>

**Minor / Nit**: <what counts as noise here: unrelated refactors, comments on untouched code, ...>

## Comments

<Name the project's comment convention (a file to read), or delete this section: the agent then applies
its built-in default.>

## Method

- <The source of truth for facts the review depends on: a pinned dependency's sources, a protocol
  definition file, a schema. Say where it is on disk.>
- Facts about third-party behaviour are not asserted from memory. State the question under "Uncertain -
  needs verification" so the main session can hand it to `source-researcher`.
- Do not build or run tests unless the task text asks.
- Report in the format the agent definition prescribes. <Optional: "Add a merge recommendation at the end.">
