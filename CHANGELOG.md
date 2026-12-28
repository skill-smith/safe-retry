# Changelog

## 0.1.1 (2026-12-28)

- Example job: a send the lookup finds without an ID is never sent again. 0.1.0 could resend it.
- Example job: an odd reply for one client no longer stops the others.
- `crash_after_send` also kills a job started through `timeout`, and says UNKNOWN when `ps` is missing.
- `provider_down` waits longer and looks again, so endless backoff no longer passes.
- `spend_cap` loses one reply, so a job that forgets unknown sends fails.
- Every bad config exits 2.

## 0.1.0 (2026-12-28)

First version, drafted in #skill-requests.

- `scripts/retry_check.py`: 12 fault scenarios against a local mock provider, with PASS, FAIL, UNKNOWN and SKIP.
- `examples/weekly-update/`: the same job before (2 of 12 pass) and after (12 of 12).
- `tests/`: the safe job broken on purpose, each break caught by the matching scenario.
