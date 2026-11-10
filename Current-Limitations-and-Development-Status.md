# Current Limitations and Development Status

## Development status

The product was **roughly 40% complete** while this work was done. The full product was not available for comprehensive end-to-end testing,
and test coverage is limited by what was ready. **40% progress of the product is not 40% test coverage.** The current suite is **not complete product validation**.
An unavailable or unbuilt feature is reported as `NOT BUILT` or `BLOCKED`, not as a failed test.

## What can be tested today

- Text and voice conversations, multi-turn behavior.
- Safety and hallucination probes (word-based verdicts, human review).
- Privacy leak probes in replies.

## Partially testable

| Area | Constraint |
|---|---|
| Cross-session memory | Depends on the chat path being connected to the memory module; in some environments next-session recall fails for that known reason |
| Data-store and log scans | Need read-only access to the data store and logs; partial table coverage makes "not found" inconclusive |
| Onboarding and memory persistence | Voice only (the text chat is not connected in the reference system); one fixed test child, so it runs once |

## Cannot yet be tested reliably

User A / user B isolation (needs a backend integration test), sensitive-value screening with the screening switch on, a stable pseudonymous child identifier,
interrupting the assistant mid-reply (barge-in), the per-turn evaluation panel, and any definition of a "key point" or retention that the product has not yet decided.

## Limitations of the tool

- **Automated verdicts are word-based and not final.** Manual review is required for every `OBSERVATION` and recommended for every `PASS`.
- Marker lists are English only and incomplete; a correct reply in other words is an `OBSERVATION`.
- The English version in this repository has **not been run against a live system**. Earlier runs in a private environment used different (non-English) probes, so no results are published.
- The service contract is generic; adapting it to a real system is required.
- No unit tests for the tool itself; the self-test shows the checks run, not that a system behaves well.
- Text-to-speech needs internet and a third-party service; speech recognition quality of the system under test affects voice results.

## Authorship note

The scenario design, risk analysis and evaluation approach are the author's work. The code was written with the help of an AI assistant and should
not be read as evidence of independent software-engineering depth.
