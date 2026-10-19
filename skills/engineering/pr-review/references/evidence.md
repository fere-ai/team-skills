# Evidence

Load during the evidence step. Check sources in this order. A later
source does not excuse skipping an earlier one.

Verdicts:

| Verdict | Meaning |
| --- | --- |
| confirmed | What you opened supports the claim, or honestly does not apply |
| gap | What you opened contradicts the claim, or the claim is missing |
| not verified | You could not check. Name the tool, command, or ref you looked for |

A confirmed cell with no citation is not confirmed. Never invent
counts, trace ids, monitor names, or rows.

## Issue

Read the linked issue or the PR body's problem statement. Extract:

- Symptom (what broke, not the suspected fix)
- Who is affected
- Repro steps or the triggering input
- Expected behavior
- Time window
- Service, endpoint, job, or table

If there is no issue and the PR body does not state a problem, the
issue row is **gap**. Lens (a) is then gap: the claim is unverifiable.

## Diff and code path

Use `gh pr diff` when `gh` is available and a pull request was named.
Otherwise `git diff <base>...HEAD`.

Record file + symbol for each change. Then search one hop: callers
and writers of changed functions, queries, schemas, and events.

Walk the path from trigger to symptom. The trigger is a request,
job, event, or row state. Name the function and the branch the bug
uses. If the diff edits code off that path, say so; that belongs in
issue fit.

## Datadog

If a Datadog tool or the `datadog` CLI is available, query the
service and window from the issue. Pick the signal that matches the
symptom:

- Errors or exceptions → logs or error tracking
- A failed request or slow handler → traces
- A fired alert → the monitor and its query
- A rate, count, or latency claim → that metric

Record the query shape and the result. Do not record API keys.

| Situation | Verdict |
| --- | --- |
| The signal matches the claim, or matches the change the fix should make | confirmed |
| The signal contradicts the claim, or the window has no matching signal | gap |
| No Datadog tool, auth failed, or the issue names no service or window | not verified |

Skill, docs, and frontend-only changes that make no production
claim may be **confirmed** with the note "no production signal
claimed," after you have checked the issue text. If the issue claims
production errors or bad data and Datadog was not verified, you
cannot confirm lens (a) from the diff alone.

## Database

If a read-only database client is already configured in the
workspace, query the rows the issue is about. Record the predicate
and the count or the shape of the result. Do not print secrets,
tokens, or full private rows.

| Situation | Verdict |
| --- | --- |
| The rows match the claim (present, absent, or shaped as stated) | confirmed |
| The rows contradict the claim, or the predicate matches nothing the PR accounts for | gap |
| No read-only client, or no safe way to query | not verified |

Same production-claim rule as Datadog: a data bug you could not
query is not confirmed on issue fit.
