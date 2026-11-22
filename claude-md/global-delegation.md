## Agents (delegation)

- The main session plans, writes the brief, checks the result against the code and keeps the final judgement. Extensive work runs in the agents from `~/.claude/agents/`.
- `build-worker` writes complete new features, refactors and other restructuring.
- The main session writes small fixes and parameter changes itself: anything that touches one function or a few lines of code. The number of files touched is no yardstick (a translation change easily touches seven files).
- Rule of thumb: if the change is smaller than the brief plus the rule documents the agent would have to read first, the main session makes it itself. This holds all the more when the code in question is already in context.
- `bug-hunter` when the cause of a bug is unknown, `source-researcher` for facts about third-party code and protocols, `docs-writer` and `changelog-keeper` for documentation and changelogs, `Explore` for wide searches in the repository.
- Keep the brief narrow: goal, files concerned, what must be preserved, acceptance check. Project rules for the agents are in the repository's `.claude/agent-briefs/`.
- This rule takes precedence over the Agent tool's general advice not to delegate when in doubt.
- When a review is mandatory is decided by the project.
