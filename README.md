# Test Failure Triage Skill

When a build fails 100 of 800 automated tests, it can take SDETs about two days to decide, test by test, whether each failure is a script issue, a run issue or a product bug. This skill changes the unit of work: triage **clusters** (usually 5 to 15 root causes), not individual tests, and attach evidence to every verdict.

The two-hour target below is a goal, not a measured result.

| | Before | After |
|---|---|---|
| Unit of review | Every failed test | 5 to 15 clusters |
| Evidence | Gathered by hand | Bundled per cluster |
| Time | About 2 days | Target: about 2 hours |

## What is in this repo

| Path | What it is |
|---|---|
| `skills/test-failure-triage/SKILL.md` | The skill. Clustering steps, evidence checklist, decision table, output format, guardrails |
| `samples/failures.csv` | 100 synthetic failures from a made-up 800-test build, across 11 root causes |
| `samples/answer_key.csv` | The true label and cluster for each sample failure. Keep it away from the classifier |
| `samples/evidence_bundle_example.json` | One example of the per-cluster evidence bundle and expected verdict |

The sample data is synthetic. It is not a real TestMu export, and its columns are a guess at what an export contains. Check your real export format before building automation on it.

## How it works

1. Cluster failures by error type, normalized message and failed step.
2. Rerun each failure once.
3. Gather evidence per cluster: test step, stack trace, screenshot, UI hierarchy, app logs, pass history, and the app and test diffs since the last green build.
4. Classify each cluster as `script_issue`, `run_issue`, `bug` or `needs_human`, with confidence and cited evidence.
5. Route: retry or infra ticket for run issues, a fix PR for script issues, a ticket with repro for bugs, an SDET queue for low confidence.

Most important rule: never call a real bug a script issue. When the app contradicts the requirement, it is a bug even if editing the assertion would turn the test green.

## Quick start

1. Copy `skills/test-failure-triage/` into your assistant. In Kiro, project skills live in `.kiro/skills/`, and the `.kiro/` folder commits with your code. Other assistants that load skill files can use the same `SKILL.md`.
2. Open `samples/failures.csv` in a chat with the skill loaded and ask for a triage.
3. Compare the verdicts with `samples/answer_key.csv`.
4. When it scores well, run it on a real build.

## Getting failure data from TestMu

You do not need to export 100 tests by hand.

| Option | What it gives you |
|---|---|
| TestMu REST API | Build and session status, errors, command, console, network and Selenium logs, screenshots and video per session |
| TestMu Automation MCP server | Pulls test details, command logs, network logs and console errors into an AI chat |
| TestMu built-in AI root cause analysis | A failure category, timeline and fix steps per analyzed failure. It is priced in credits per analysis, so cluster first and analyze one representative per cluster |

Things to verify for your setup:

- Most TestMu docs describe web (Selenium) automation. If your tests are mobile (Appium), confirm the App Automation API exposes the same logs and screenshots.
- Confirm your plan includes API access and the MCP server.
- Test API rate limits on one build before running a large export.

The app and test repo diffs since the last green build do not come from TestMu. Read them from git.

## Guardrails

- Every verdict cites evidence: a log line, a diff hunk or a UI hierarchy element.
- A script-issue verdict closes only after the fix passes on a rerun.
- Confidence below 0.8 goes to a person.
- Spot-check one or two tests in every large cluster.

## Rollout

| Phase | Work |
|---|---|
| 0. Answer key | SDETs label every failure from the last 5 to 10 failed builds as script, run or bug |
| 1. Rules only | Cluster, rerun, apply infra rules and pass history. No AI |
| 2. Model verdicts | Run the classifier on what is left and score it against the answer key |
| 3. Act on verdicts | Auto-retry run issues, draft fix PRs, draft tickets for bugs |

Track four numbers from day one: time from failure to verdict, accuracy per class, share resolved without a person, and real bugs labeled as script issues (target: zero).

## License

Add a license before sharing outside your team.
