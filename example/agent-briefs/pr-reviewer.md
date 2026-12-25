# Brief for `pr-reviewer` - Sprout

Read together with the repository's CLAUDE.md. The task text names the pull request, branch or diff.

## How a change reaches you

Pull requests target `main`; fixes for a released version target `release/<x.y>`. Read the description
with `gh pr view N --json title,body`, the diff with `git diff main...<head>`, files after the change
with `git show <head>:<path>`. Never check anything out. Findings go to the maintainer, who posts one
finished comment; you never post.

## How a finding is ranked

The rank follows from what the finding does, by the definitions below. The cases under each definition
are **examples** from this project, with the number of the criterion they meet. They are not the list:
a finding that fits a criterion gets its rank whether or not it resembles an example. Within a rank,
sort by practical impact.

**Blocker: the change must not be merged as it is.** A real input or a normal use reaches at least one:

1. **Released behaviour breaks or silently changes** for a configuration, platform or mode the changed
   code serves, including one the pull request does not mention.
2. **User data can be lost, corrupted or made unreadable.**
3. **The greenhouse is acted on in a way the user did not ask for** (a valve or vent switched, an alert
   sent or withheld), or a reading is shown wrong: growers act on it.
4. **The program crashes, hangs or freezes.**
5. **An invariant other code relies on for correctness is broken**, so code outside the diff becomes
   wrong without being touched.
6. **A secret leaves its place**: a key, token or password in a log line, a URL, a fixture or the
   repository.

Examples here:
- A reading stored or returned in a unit other than the SI base unit (3).
- An earlier migration file edited, or a path that can drop readings (2).
- A missing reading turned into 0 anywhere between ingest and chart (3).
- Work done inside the MQTT callback beyond enqueueing: ingest stalls and readings are lost (2, 5).

**Major: correct in the main path, and still to be fixed before the merge.** At least one holds, and no
blocker criterion does:

1. **A written project rule is broken** (CLAUDE.md, the contributing guide), and breaking it causes a
   defect or follow-up work for someone else.
2. **A secondary path is wrong**: an error path, a less common mode, setting or platform, a limit value.
3. **Something every change owes is missing**: a translation key, a marker in the commit message, a
   licence header, a log line for a new failure path, a changelog line.
4. **A cost is added where it runs constantly**: per frame, per message, per request.
5. **The pull request claims something the code does not do.**

Examples here:
- New user-visible strings without `t()`, or keys in `en.json` but not in `nl.json` (1, 3).
- A naive `datetime` (1).
- A notification sent outside `alerts.dispatch()` (1).
- A dependency added without a reason in the description (1).

**Minor: the change works and breaks no rule that costs anyone anything.** It is about the shape of the
diff. Examples: refactors riding along, comments added to untouched code, renamed variables.

**Between two ranks** take the higher one if the worse outcome is reachable with a real input, and name
that input. If it cannot be shown either way, rank lower and put the question under "Uncertain". A
finding in code the diff did not write but makes reachable is ranked like any other, tagged
"pre-existing".

## Comments

No project convention. Apply the agent's default.

## Method

- Sensor payload formats are checked against `docs/sensors/*.md` and the fixtures, not from memory.
- What a sensor model really sends is not yours to assert: put the question under "Uncertain - needs
  verification" for `source-researcher`.
- Do not build or run tests unless the task text asks.
- Report in the format the agent definition prescribes. Add a merge recommendation at the end.
