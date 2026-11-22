# Agent roles - generic (user-level)

No frontmatter on purpose: Claude Code treats this file as documentation, not as an agent.
Project facts come from the repository's CLAUDE.md, the per-task brief, or `.claude/agent-briefs/<agent>.md`.

| Agent | Model / effort | Writes | Tools |
|---|---|---|---|
| `build-worker` | opus / high | source code | Read, Grep, Glob, Edit, Write, Bash, PowerShell, WebFetch |
| `pr-reviewer` | opus / xhigh, maxTurns 120 | - | Read, Grep, Glob, Bash, PowerShell |
| `bug-hunter` | opus / xhigh, maxTurns 120 | - (may run existing checks/tests and temp scripts outside the repo) | Read, Grep, Glob, Bash, PowerShell |
| `source-researcher` | opus / medium | - | WebFetch, WebSearch, Read, Grep, Glob, Bash, PowerShell |
| `docs-writer` | opus / high | documentation files only | Read, Grep, Glob, Edit, Write, Bash, PowerShell |
| `changelog-keeper` | sonnet / high | changelog + release-note files only | Read, Grep, Glob, Edit, Write, Bash, PowerShell |
| `Explore` | sonnet / high | - | Read, Grep, Glob, Bash, PowerShell |

## Rules for authoring these agents
1. `description` is the trigger - state when the agent is used AND when not.
2. Subagents load the repository's CLAUDE.md but NOT the main session's memory. Every agent prompt says: "The rules in the repository's CLAUDE.md apply unchanged; additional rules arrive with the task brief." Nothing project-specific goes into the agent itself. Role-only project facts live in `.claude/agent-briefs/<agent>.md` so CLAUDE.md stays lean.
3. Only three agents write: build-worker (source code), docs-writer (documentation files only), changelog-keeper (changelog/release-note files only). All others are read-only (no Edit/Write). No agent ever commits or pushes.
4. Test an agent against a known case before you rely on it: a past bug with a known root cause for `bug-hunter`, a merged pull request whose defects you know for `pr-reviewer`. After a material change to a prompt, run that case again.
5. The defeat pass exists once, in `pr-reviewer.md`; `build-worker` reads it from there. Do not copy it into other agents.
6. A same-named agent under `<repo>/.claude/agents/` overrides the user-level one when a project needs a variant.

## Technical notes
- Set `effort` explicitly on every agent; without it the agent inherits the session effort.
- Use the model aliases (`opus`, `sonnet`), not pinned model ids, so the agents follow model updates. Change the aliases to what your plan offers.
- Every agent has an explicit `tools` list; without one it inherits every tool of the session, MCP servers included.
- `Explore` replaces the built-in Explore agent, which would otherwise inherit the main session's model.
- Optional: `"env": {"CLAUDE_CODE_SUBAGENT_MODEL": "opus"}` in `~/.claude/settings.json` keeps ad-hoc general-purpose subagents off the main session's model.
- A `model` parameter passed by the main session per invocation overrides the frontmatter. `/tasks` shows the model and effort a subagent actually runs on.
- Claude Code's WebFetch returns a smaller model's summary, not the raw page. Exact code and line numbers come from raw files (curl) or local clones.
- Files with broken frontmatter are skipped silently: after edits run `claude plugin validate` against this folder; the first byte must be `-`, no BOM.
- `PowerShell` in the tool lists matters only on Windows; on other systems the entry is ignored.
