# Lenses

Load during the lens step, after the evidence table exists. Judge
every lens. Use the evidence verdicts; do not re-interpret a
not-verified source as support.

| Verdict | Meaning |
| --- | --- |
| confirmed | The lens holds, with a citation into the evidence table |
| gap | The lens does not hold. Name the missing or wrong piece |
| not verified | You could not check. Say what you tried |

## (a) Issue fit

The diff must change the behavior the issue describes.

Confirmed when the symptom, the code path, and the evidence agree.
The diff alone is enough only when the issue makes no production
error or data claim; say that explicitly.

Gap when the PR fixes a neighboring bug, a symptom with the mechanism
left in place, or a different environment than the issue. No issue
at all is a gap: the claim is unverifiable.

## (b) Root cause

Name the mechanism: the wrong invariant, branch, query, or state.
The user-visible symptom is not the cause.

Before confirming, check at least one alternative:

- Config or a flag, not the code the PR edits
- Data already wrong, so the code change does not repair old rows
- A caller passing the bad input
- A race, retry, or deploy skew

Confirmed when the mechanism is named, the path from trigger to
symptom is in the diff or explicitly left unchanged with a reason,
and the alternative was checked against the evidence.

Gap when the writeup only repeats the ticket, skips that path, or
ignores contradicting evidence.

## (c) Case coverage

Build the case table before you pick a verdict. Take cases from:

- The issue's repro and any variant it states
- Each new or edited branch: empty, null, error, partial result, retry, concurrent update
- Data shapes the touched query or payload can take, including rows already stored

Status for each case:

| Status | Use when |
| --- | --- |
| fixed | This PR changes that case and the path is in the diff |
| deferred | Named follow-up exists (issue, comment, or task). Say where |
| unhandled | The case can still happen and nothing tracks it |

Confirmed when every case is fixed or deferred. Gap when a case from
the issue, or a branch the diff introduced, is unhandled. A fix that
special-cases one id, one tenant, or one row is a gap unless the
issue is only that single case.

## (d) New bugs and blind spots

Ask what previously worked for callers of the touched contract.
Search the one-hop caller list from the evidence step.

Look for:

- Swallowed errors and new defaults
- Queries widened or narrowed so old callers see a different set
- Existing rows with no backfill or migration
- Cache, queue, or search index not invalidated
- A flag or config the fix requires left at the old value
- Tests that still assert the buggy behavior, or that only cover the one happy input

Confirmed when that search shows no behavior change outside the
issue. Gap when you can name a broken caller or a stuck side effect.

## (e) Sibling issues

Stay inside one bound. Pick the tightest that fits:

- Same symptom (the incident will recur through a second path)
- Same code path (the helper, query, or state machine the bug lives in)
- Same data invariant (the rule the bad rows violate)

Search only that bound. Report each hit as a file and symbol. A hit
must ship with this PR when leaving it will recreate the incident.

Confirmed when the search found nothing that must ship together, and
you name the search. Gap when a sibling will recreate the incident.
Do not expand into a repository audit. One bound, then stop.

## (f) Merge conflicts

Use the same base as the diff. If the ref exists locally:

```bash
git merge-tree $(git merge-base HEAD <base>) HEAD <base>
```

Clean output: verdict **clean**, resolution plan "none". You may
call this confirmed in the evidence sense; the output template uses
clean / conflicts / not verified.

Conflicts: verdict **conflicts**. List the files. For each, say
which side keeps the invariant the issue cares about, what the other
side still needs, and what to retest. Do not edit, merge, or rebase.

Missing base ref: **not verified**. Name the ref you looked for.
