# Brief for `changelog-keeper` - <project name>

Read together with the repository's CLAUDE.md. The task text names the commits or pull requests to
record.

## The changelog files

| File | Audience | Entry form |
|---|---|---|
| `<path>` | <users / developers> | <one line per change, section headings, link style> |
| ... | ... | ... |

<If there are several files: which change gets an entry in which.>

## Markers

<The convention that tells a fix for a released version from a fix for something never released, and
what each means for the entry: e.g. a line `Affects: <version> and earlier` in the commit message
puts the entry under "Fixed"; a regression that never shipped gets no user-facing entry.>

## Branch routing

<Which branch the entry is written on. The main session commits.>
