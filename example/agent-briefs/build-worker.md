# Brief for `build-worker` - Sprout

Read together with the repository's CLAUDE.md. The task text names the files, the behaviour and the
acceptance check; this file holds what every implementation task here needs.

## The tree

| Area | Where | Notes |
|---|---|---|
| Backend | `server/sprout/` - `ingest/` (MQTT), `store/` (SQLite), `api/` (FastAPI routes), `alerts/` | Python 3.12, one feature = one package |
| Frontend | `web/src/` - `pages/`, `components/`, `hooks/`, `i18n/{en,nl}.json` | React + TypeScript, function components only |
| Tools | `tools/fake_sensor.py`, `tools/replay.py` | read their docstring first |
| Docs | `docs/` | not yours unless the task names a page |

LF line endings everywhere. Linux and macOS, bash.

## Check commands - run them and report their real output

```
ruff check server && mypy server/sprout     # after any Python change, both must be clean
pytest server/tests -q                      # after any Python change
npm --prefix web run typecheck              # after any frontend change, 0 errors
npm --prefix web run build                  # for substantial frontend changes
```

Never start the server or the dev frontend, and never connect to the MQTT broker: the broker in
`.env` is the real greenhouse. Smoke tests are the main session's job.

## Tests

- Backend tests live next to the package they test, in `server/tests/<package>/`.
- No test reads `.env` or the real database. Sensor data comes from `server/tests/fixtures/`; a test
  that needs a recorded day is skipped when `SPROUT_REPLAY_FILE` is unset.

## Git

- Work on the branch the task names. Never on `main` or `release/*` directly.
- Never commit, never push, never stage. Uncommitted changes you did not make stay exactly as they are
  and are listed in the report.

## Rules that bite

- **Units**: readings are stored in SI base units (kelvin, pascal, relative humidity 0..1). Conversion
  to what the user sees happens only in `web/src/hooks/useUnits.ts`.
- **Time**: UTC in the database and the API; the browser converts. No `datetime.now()` without `tz=UTC`.
- **Schema**: a change is a new numbered file in `server/sprout/store/migrations/`; earlier files are
  never edited.
- **Ingest never blocks**: the MQTT callback only enqueues. Parsing and storing happen in the worker.
- **A silent sensor is not a zero**: a missing reading is stored as missing, never as 0.
- **i18n**: every user-visible string through `t()`, keys in both `en.json` and `nl.json` in the same
  change.
- **Alerts** go through `alerts.dispatch()`; nothing else sends notifications.

## Before handing back

Read "How a finding is ranked" in `.claude/agent-briefs/pr-reviewer.md` and check your own diff against
every Blocker and Major criterion, and its comment lines against the comment rule that brief names.
Report per criterion: checked / found and fixed / found and left (with the reason). The review that
follows is for what you could not see, not for what these lists already name.

## Report

Files changed with `path:line` per hunk; each check command and its real outcome; i18n keys added;
anything you saw but did not touch; open points. Verified and assumed kept apart.
