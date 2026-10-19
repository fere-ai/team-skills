---
name: pr-review
description: >-
  Reviews a pull request for issue fit, root cause, case coverage,
  new bugs, sibling defects, and merge conflicts. Use when reviewing
  a PR, pull request, or bugfix, or when the user asks whether a
  change fixes the reported issue.
license: MIT
metadata:
  audience: engineering
  author: Pranav Prakash
  version: "0.1.0"
---

# PR review

Review a pull request against the issue it claims to fix. Six lenses:
issue fit, root cause, case coverage, new bugs, sibling defects, and
merge conflicts. Don't use for style-only review, SQL or FastAPI
latency (use `architecture-review`), or the pre-ship contract and
docs sweep (use `double-check`).

Produce the review in the conversation. Write a file only if asked.
Do not merge, rebase, or edit the branch unless the user asks after
the review.

## When to use

Use on a pull request, a branch, or a diff that claims to fix a bug
or incident. Work from the repo in the workspace. A missing issue,
a missing base branch, or a missing Datadog or database tool is a
recorded gap or "not verified" — never a pass.

## Workflow

Copy this checklist and work through it in order:

```
PR Review Progress:
- [ ] Issue and diff gathered (or issue recorded as missing)
- [ ] Change set enumerated (files + symbols + one hop of callers)
- [ ] Code path from trigger to symptom named
- [ ] Evidence pass done (issue, diff, Datadog, database)
- [ ] Six lenses judged (confirmed / gap / not verified)
- [ ] Merge conflicts checked against the base, or base missing
- [ ] Review written; no branch edits
```

1. **Gather the claim.** If `gh` is available and the user named a
   pull request, read `gh pr view` and `gh pr diff`. Otherwise use
   the local branch. Read the linked issue, ticket, or the problem
   statement in the PR body. Extract symptom, who is affected,
   repro, expected behavior, time window, and service or endpoint.
   Done when you have that list, or you have recorded that there
   is no issue.

2. **Enumerate the change set.** Diff against the base: the PR base,
   else the branch the user named, else `origin/main` if that ref
   exists locally (`git diff <base>...HEAD`). List every touched
   file and symbol. Search one hop out: callers and writers of
   changed functions, queries, and schemas. Done when the list is
   files + symbols, not "the backend."

3. **Name the code path.** Walk from the trigger (request, job,
   event, or row state) to the symptom. Name the function and the
   branch. Done when that path is written down, or you can say the
   diff does not touch it.

4. **Evidence.** Load
   [references/evidence.md](references/evidence.md). Check sources
   in order: issue, diff, code path, Datadog, database. Done when
   each source is confirmed, gap, or not verified, with what you
   actually ran or opened.

5. **Judge the six lenses.** Load
   [references/lenses.md](references/lenses.md). Done when each
   lens has a verdict and a citation, or an explicit not-verified
   reason.

6. **Merge conflicts.** Base is the same ref as step 2. If it
   exists locally, run
   `git merge-tree $(git merge-base HEAD <base>) HEAD <base>`.
   Done when the result is clean, or you have listed conflict
   files and a resolution plan. If the base ref is missing, mark
   not verified. Do not apply the resolution.

7. **Produce** the review below. **Verify** against the checklist.
   Then ask whether the user wants the gaps implemented.

## Output

```markdown
# PR review: [PR or branch] — [issue]

## Claim
- Issue: [link or "none — claim unverifiable"]
- What the PR says it fixes:
- Diff base: [branch]
- Change set: [files + symbols]

## Evidence
| Source | What you checked | Result | Verdict |
| Issue | | | confirmed / gap / not verified |
| Diff and code path | | | |
| Datadog | | | |
| Database | | | |

## (a) Issue fit
- Verdict:
- Finding: [symptom → path → evidence]

## (b) Root cause
- Stated cause: [mechanism, not the symptom]
- Alternatives checked:
- Verdict:

## (c) Case coverage
| Case | Source (issue / branch / data) | Status (fixed / deferred / unhandled) |
- Verdict:

## (d) New bugs and blind spots
- Verdict:
- Findings:

## (e) Sibling issues
- Bound: [same symptom / same path / same invariant]
- Searched:
- Verdict:
- Findings:

## (f) Merge conflicts
- Base:
- Verdict: clean / conflicts / not verified
- Resolution plan: [files, which side keeps the invariant, what to retest — or "none"]

## Open questions
- [Only what you could not verify]
```

## Pitfalls

- Treating a plausible diff as proof the incident is fixed.
- Confirming a lens with no file, query, log, or monitor citation.
- Inventing Datadog counts or database rows when the tool is missing.
- Calling Datadog or the database "fine" on a production-error claim you could not query.
- Letting sibling search become a repository audit.
- Resolving merge conflicts by editing during the review.
- Restating the ticket and calling it a root cause.

## Verification

- [ ] Issue text was read, or its absence is the (a) finding
- [ ] Change set is files + symbols, plus one hop of callers
- [ ] Code path from trigger to symptom is named
- [ ] Datadog and database are each confirmed, gap, or not verified
- [ ] Not-verified sources name the tool or ref you looked for
- [ ] Each lens has a verdict
- [ ] Case table covers the issue's repro and the edited branches
- [ ] Sibling findings stay inside one bound
- [ ] Conflicts are clean, planned, or not verified — and not edited
- [ ] Output matches the template

## Resources

Load only the file the current step needs:

- [references/evidence.md](references/evidence.md) — issue, diff, Datadog, and database, and when each verdict applies
- [references/lenses.md](references/lenses.md) — how to judge the six lenses
