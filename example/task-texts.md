# Example task texts

What the main session sends to an agent for one task. The standing rules are in the brief; these
texts carry only the task.

## To `build-worker`

> Branch `feat/dew-point` (checked out).
>
> Goal: show the dew point per zone on the dashboard.
>
> - `server/sprout/api/zones.py`: add `dew_point` (kelvin) to the zone summary, computed from the latest
>   temperature and humidity of the same zone. If either is missing or older than 10 minutes, the field
>   is `null`.
> - `web/src/components/ZoneCard.tsx`: show it under the temperature, through `useUnits`.
> - One backend test for the calculation, one for the `null` case.
>
> Must stay as it is: the shape of every existing field in the zone summary; the mobile layout of the
> card (two rows).
>
> Done when: all check commands pass and the two tests exist.

## To `pr-reviewer`

> Review `main...feat/dew-point`.
>
> What this change can break:
> 1. Is `dew_point` in kelvin everywhere between the calculation and the API response?
> 2. Does a zone with a temperature sensor but no humidity sensor still return a valid summary?
> 3. Is the 10-minute staleness check done in UTC?
> 4. Does `ZoneCard` still fit two rows at 360 px width?
>
> Out of scope: the alert rules (not touched), the chart page.
> Do not build or run tests.

## To `bug-hunter`

> Symptom: since last week, zone 3 shows humidity 0 % for a few minutes every night around 02:00, then
> recovers. Other zones are fine. The log has `ingest: payload rejected` lines at those times.
>
> Suspected area: `server/sprout/ingest/`. Zone 3 has the only sensor of the newer hardware revision.
>
> Must be preserved: readings from the older sensors are parsed exactly as today.
