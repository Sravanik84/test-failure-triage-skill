---
name: test-failure-triage
description: Triage a build with many failed automated tests: cluster failures, then classify each cluster as script issue, run issue, or product bug with cited evidence. For SDETs.
---

# Test Failure Triage

Use this when a build fails many automated tests (for example 100 of 800 on TestMu) and you need to know, for each failure, whether it is a **script issue**, a **run issue**, or a **product bug**.

## Core idea

Triage clusters, not tests. 100 failures are usually 5 to 15 root causes. Find the clusters first, then judge each cluster once.

The test source alone cannot separate a script issue from a bug, because both fail the same assertion. The deciding evidence is what changed since the last green build and what the app actually showed at failure time.

## The three verdicts

| Verdict | Meaning | Typical owner |
|---|---|---|
| script_issue | The test is wrong or out of date (locator, wait, stale expected text, unhandled dialog) | SDET |
| run_issue | The environment, device, network or test data failed, not the test or the app | SDET / infra |
| bug | The app behaves differently from the requirement | Developer |

## Steps

1. **Cluster.** Group failures by error type + normalized message + failed step. Normalize first: strip IDs, timestamps and numbers. Report how many clusters you found.
2. **Rerun once.** Rerun every failure one time. Record pass or fail per test.
3. **Collect evidence per cluster** (one sample test is enough, plus the cluster-wide facts):

| Evidence | Why it matters |
|---|---|
| Error message and stack top | Defines the cluster |
| Failed step and test source for that step | Shows what the test expected |
| Screenshot and UI hierarchy at failure | Shows what the app really displayed |
| App logs and crash output | Separates an app crash from a test problem |
| Pass history, last 5 builds | New failure vs. long-standing failure |
| Rerun result | Passing on rerun points to run_issue |
| App repo diff since last green build | Did the failing screen change? |
| Test repo diff since last green build | Did the test change? |
| Device and OS | A failure limited to one OS or device version is a strong clue |

4. **Classify** using the table below.
5. **Report** each cluster in the output format below.
6. **Act** on the verdict, then record the final human verdict as a label (see Feedback).

## Decision table

| What you see | Likely verdict |
|---|---|
| Session not created, device queue timeout, HTTP 503, network error | run_issue |
| Passes on rerun | run_issue (flaky) |
| Account locked or test data used up | run_issue (test data) |
| Locator not found, and the UI hierarchy shows the element with a new id, and the app diff renamed it | script_issue |
| Timeout waiting for an element that appears later (new loader, slower screen) | script_issue (wait) |
| Expected text differs and the copy change was intentional | script_issue |
| Unexpected system dialog blocks a tap | script_issue |
| Locators resolve, actions succeed, but a value or behavior is wrong versus the requirement | bug |
| App crash or ANR in app logs | bug |
| Fails only on one OS or device version, and rerun fails too | bug (check crash logs) |

If signals conflict or evidence is missing, say so and mark the cluster `needs_human`. Do not guess.

## Output format (per cluster)

```
cluster_id: C02
tests_affected: 14
signature: NoSuchElementException | accessibility id 'login_btn'
verdict: script_issue | run_issue | bug | needs_human
confidence: 0.0 to 1.0
evidence:
  - UI hierarchy shows 'sign_in_btn' on the Login screen
  - App diff renamed the identifier
  - No test repo change
suggested_action: Update the locator in LoginPage to sign_in_btn (one fix clears 14 tests)
```

Every verdict must cite at least one concrete piece of evidence (a log line, a diff hunk, a hierarchy element). A verdict with no evidence is rejected.

## Guardrails

- **A real bug mislabeled as a script issue is the worst mistake.** A wrong "bug" costs minutes. A wrong "script issue" ships a defect. When the app behavior contradicts the requirement, it is a bug even if you could make the test pass by editing the assertion.
- A script_issue verdict is closed only after the fix is proven green on a rerun.
- Confidence below 0.8 goes to human review.
- Spot-check one or two members of every large cluster. One cluster can hide a different root cause.
- Shared helpers cause cascades. One broken login helper can fail dozens of tests. Fix the helper, not each test.
- On large merge builds, rank the diff hunks by relevance to the failing screen instead of reading the whole diff.

## Feedback

Store the final human verdict for every cluster (verdict, cluster signature, evidence). After a few builds this becomes an answer key. Use it to measure accuracy per class and to tune this process. Track:

- Time from build failure to triaged verdict
- Accuracy per verdict class
- Share of failures resolved without a human
- Real bugs misclassified as script issues (target: zero)
