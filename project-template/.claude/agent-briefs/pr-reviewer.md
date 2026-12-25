# Brief for `pr-reviewer` - <project name>

Read together with the repository's CLAUDE.md. The task text names the pull request, branch or diff.

## How a change reaches you

<Where pull requests come from (forks, feature branches) and which branches they target. How to read
the description and the diff without checking anything out, e.g. `git diff <base>...<head>` and
`git show <head>:<path>`. Who posts the result: normally the main session or the maintainer, never you.>

## How a finding is ranked

The rank follows from what the finding does, by the definitions below. The cases under each definition
are **examples** from this project, with the number of the criterion they meet. They are not the list:
a finding that fits a criterion gets its rank whether or not it resembles an example. Within a rank,
sort by practical impact.

<The criteria below are general. Delete one that cannot occur in this project, add one the project
needs, and reword "outside itself" to what that is here (a device, a customer system, a payment).
Then list the project's known cases as examples. Three to six per rank are enough.>

**Blocker: the change must not be merged as it is.** A real input or a normal use reaches at least one:

1. **Released behaviour breaks or silently changes** for a configuration, platform or mode the changed
   code serves, including one the pull request does not mention.
2. **User data can be lost, corrupted or made unreadable.**
3. **The program acts on something outside itself in a way the user did not ask for** (a command sent,
   a setting changed on a device, a connection ended, a message delivered), or shows a wrong value that
   people act on.
4. **The program crashes, hangs or freezes.**
5. **An invariant other code relies on for correctness is broken**, so code outside the diff becomes
   wrong without being touched.
6. **A secret leaves its place**: a key, token or password in a log line, a URL, a fixture or the
   repository.

Examples here:
- <A way a criterion has been met in this project, with its number, e.g. "An earlier migration
  file edited (2)".>
- <...>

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
- <A project rule whose violation keeps coming back, with its number, e.g. "A string without the
  translation call (1, 3)". Say what is NOT a finding where the rule has exceptions.>
- <...>

**Minor: the change works and breaks no rule that costs anyone anything.** It is about the shape of the
diff. Examples: <what counts as noise here: unrelated refactors, comments on
untouched code, ...>

**Between two ranks** take the higher one if the worse outcome is reachable with a real input, and name
that input. If it cannot be shown either way, rank lower and put the question under "Uncertain". A
finding in code the diff did not write but makes reachable is ranked like any other, tagged
"pre-existing".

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
