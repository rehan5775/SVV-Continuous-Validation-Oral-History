# Task 3: Continuous Validation Evidence

The CI pipeline should generate and preserve the following evidence for every execution.

| Evidence required | Information to be recorded |
|---|---|
| Validation test results | Total tests executed, number passed, number failed, number skipped, test names, and execution duration. |
| Quality check outcomes | Each quality attribute checked, its acceptance threshold, measured value, and whether the criterion was satisfied. |
| Failed validation conditions | Failed test/check name, expected result, actual result, error message, relevant log excerpt, and failure timestamp. Sensitive interview data must be masked. |
| Software version | Git commit SHA, branch name, pull request number (if applicable), and build/version identifier. |
| Pipeline execution status | Pipeline run ID, start and finish time, trigger event (push or pull request), and final status (successful or failed). |
| Validation report | Overall pass/fail summary, test totals, quality-check results, performance measurements, known issues, and links or names of stored artifacts. |

## Evidence storage and retention
- Save machine-readable test reports (for example, JUnit XML) and a readable summary (for example, Markdown or HTML).
- Preserve build logs, static-analysis output, and performance-test results as CI artifacts.
- Associate every artifact with the exact Git commit SHA and pipeline run ID so results can be traced to the submitted code.
- Retain evidence according to the organization's retention policy.
- Do not store interview recordings, private interview content, passwords, access tokens, or other sensitive personal information in CI logs or reports.

## Example validation summary

| Item | Example value |
|---|---|
| Commit identifier | `a1b2c3d` (illustrative) |
| Tests executed | 100 |
| Tests passed | 100 |
| Tests failed | 0 |
| Quality checks | 7 passed, 0 failed |
| Pipeline status | Successful (illustrative) |
| Report | `validation-report.html` |
| Additional artifacts | `junit-results.xml`, `static-analysis-report.txt`, `performance-results.csv`, `pipeline.log` |

The example values above are placeholders to show the expected report format. A real pipeline must populate them from its own execution rather than using fixed values.
