# Brief for `bug-hunter` - <project name>

Read together with the repository's CLAUDE.md. The task text names the symptom, the suspected area and
the behaviour that must be preserved.

## Where things are

| Symptom area | Start reading at | Notes |
|---|---|---|
| <connection / storage / UI / import ...> | `<path>` | <the one fact that saves a wrong turn> |
| ... | ... | ... |

## Evidence the project already has

- <Log files: where they are, how to read the levels.>
- <Debug views, recorded sessions, test fixtures that reproduce classes of bugs.>

## Known non-bugs - check before hunting

- <Behaviour that looks wrong but is intended, with one phrase of why.>
- <...>

## Reproducing

You may run: `<check command>`, `<test command>`. Throwaway scripts go to the system temp directory.
Never: <start the application, talk to hardware, run device builds, touch build output folders>.

## What the report must contain

- <Project-specific additions to the agent's report: which released versions are affected, which
  branch the fix belongs on, which platforms share the code path.>
