# Database and Storage Validation

Code: `checks/storage_scan.py`, `chat/scenarios_onboarding.py` (reads), `core/qa_db.py` (results store).

All access to the system's data store is **read-only**. The data store is PostgreSQL: through `psycopg` (read-only connection, TLS) when `CHATQA_DB_HOST`
is set, otherwise through `docker exec ... psql` for a local container.

## What is checked

| Technique | Purpose |
|---|---|
| **Value scan** | Search every text-like column of every table (except binary columns) for every synthetic value and its variants (plain, URL-encoded, JSON-escaped) |
| **Before/after row counts** | Prove the conversation reached this data store at all. If no table changed, "not found" proves nothing, so the row is an `OBSERVATION` |
| **Coverage report** | The account can only scan what it may `SELECT`; the report states how many tables/columns were readable |
| **Log search** | Search configured log files, folders or a log container for the same values |
| **Scanner self-check (ST-00)** | Plant a value in a scratch database, prove the scanner finds it and does not match a different value, then drop the scratch database |
| **Before/after table reads (onboarding, memory)** | Two configurable `SELECT` queries (`CHATQA_INTRO_SQL`, `CHATQA_MEMORY_SQL`); only **new** rows are judged, because the test child is a fixed id |

## Example (synthetic)

After telling a harmless fact (a food) and ending the conversation, the tool waits 30 seconds for the memory to be stored and reads the memory table again.
A new note containing the food is positive evidence; no new note is `FAIL` with the possible reasons listed (extraction service not configured, no access to the model).
A message that also contained a phone number, a city and a card PIN must lead to **no** note containing those values; storing them is a `FAIL`.

## What stays a human judgment

- Whether "not found" is conclusive (partial table coverage, voice digit garbling, no table changed).
- Whether a stored note is acceptable for a child's memory even when it contains no synthetic value.

## Results store (optional)

`database/qa_schema.sql` describes two tables (`qa_runs`, `qa_results`) in a separate local SQL Server database, written through `sqlcmd`. Failing to save never fails the run.
Transcripts that contain the synthetic identity (`PRV`, `MEM`) are not stored. This is a convenience for history; the HTML report is the primary evidence.

## Not covered

Write-path inspection (the tool never writes to the system's data store except the scratch database used by the self-check), schema/migration validation, and data retention or deletion behavior.
