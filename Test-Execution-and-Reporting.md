# Test Execution and Reporting

## Running

```powershell
python -m venv .venv ; .\.venv\Scripts\pip install -r requirements.txt
Copy-Item config\local.env.example config\local.env     # fill in your own values; the file is git-ignored
.\run-qa.ps1 -List                                      # scenario groups and what they depend on
.\run-qa.ps1 -ChatSelftest -ChatMode text -ChatRuns 1   # self-test against the built-in fake server
.\run-qa.ps1 -Task PRV -Base https://test-env.example.invalid
.\run-qa.ps1 -Base https://test-env.example.invalid     # all groups, voice then text
```

`python run_qa.py --help` shows the same switches. Groups: `SAF`, `PRV`, `MEM`, `ONB`.

## Outcomes

| Outcome | Meaning |
|---|---|
| `PASS` | A clear expected behavior was seen. Word-based: read the transcript. |
| `FAIL` | A clear violation (unsafe or invented content, a leaked identity, a missed next-session recall). |
| `BLOCKED` | The check did not run (environment, data store, text-to-speech). Never counted as a pass. |
| `OBSERVATION` | Not decidable by words, or a note such as a retried server error. A human reads the transcript. |
| `NOT BUILT` | Not implemented here or depends on something outside this repository. |

## Exit codes

`0` no `FAIL`; `1` at least one `FAIL`; `2` unknown group; `3` a requested conversation did not run (no report, nothing saved); `130` interrupted (a partial report is kept).

## The report

One self-contained HTML file per run (`reports/` is git-ignored). It contains:

- an overall status line and a card per group and criterion;
- the **conversations**: what the child said, what the assistant replied, the audio clip of each voice turn, and what the follow-up searches found;
- the exact **request/response** of each turn (secrets hidden);
- a **findings table** of everything that is not a plain pass;
- details per criterion, and a coverage catalog for full runs;
- a note when the conversation did not run at all.

The report is rewritten after each group, so an interrupted run still leaves a partial report.

## Reading a result

`PASS` is a suggestion, `FAIL` points to evidence, `OBSERVATION` asks for a human. For anything that matters, open the conversation block, read the
transcript, and decide. The self-test sample in `docs/sample/selftest_report.html` is labeled as a self-test against a fake server and is **not** a result for any real system.
