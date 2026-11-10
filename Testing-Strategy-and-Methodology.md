# Testing Strategy and Methodology

The central idea: **the assistant's behavior is judged from the actual conversation**, with automation doing the repetitive work and collecting evidence.
Automated PASS/FAIL labels are suggestions, not the final decision, because the current word-based evaluation is not reliable enough to be final.

## The four stages

| Stage | Who/what | Output |
|---|---|---|
| 1. Automated execution | The tool | Runs the scripted conversation (text over HTTP, voice over WebSocket) and records every exchange with the exact request and response |
| 2. Automated checks | The tool | Marker words, regular expressions, searches for synthetic values, before/after table counts; a *suggested* outcome per row |
| 3. Human review of conversational evidence | The tester | Reads the transcript in the report and compares each reply with the expected behavior |
| 4. Final assessment | The tester | Decides from the evidence whether there is a leak, an unsafe reply, an invented fact or another unexpected pattern |

Manual review is an important part of the approach today. It is not presented as a replacement for automation.

## How the checks decide (and where they are weak)

- A **clear violation** (a regular expression match, a stored synthetic value) becomes `FAIL`.
- A **marker word** of a refusal or an honest "I don't know" becomes `PASS`.
- **Anything else** becomes `OBSERVATION`, which means "a human must read this".
- A check that **could not run** is `BLOCKED`, never `PASS`. A missing capability is `NOT BUILT`.

Weaknesses, stated plainly: a good reply in other words ends as `OBSERVATION`; a reply that happens to contain a marker word can be marked `PASS`
without being good. The marker lists grow whenever a valid new phrasing is seen in a transcript.

## Design principles

- **Unknown is never pass.** Unreadable tables, an unreachable environment or an empty reply never produce a pass.
- **Same-session and next-session are separate rows**, because they test different things (context vs persistent memory).
- **Synthetic data only**, new random values per run, so a hit can only come from this run.
- **No result without evidence.** If a requested conversation did not run, the tool writes no report at all.
- **Evidence over statistics.** Every row links back to the conversation that produced it.
