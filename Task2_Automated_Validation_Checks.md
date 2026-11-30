# Task 2: Automated Validation Checks

The checks below are designed to run automatically in the CI pipeline after every push or pull request. The actual-result values are **illustrative sample results only**, not measurements from a real application execution.

| Quality attribute | Automated validation check | Expected result | Actual result (sample) | Pass/Fail |
|---|---|---|---|---|
| Functional correctness | Automated integration test attempts to publish an interview with permission status `missing` and `denied`. | Both attempts are rejected; no public publication record is created. | Both attempts were rejected; no public record was created. | Pass |
| Functional correctness | API test submits an interview without a required title and recording date. | API returns a validation error and does not save the incomplete record. | API returned a validation error; record was not saved. | Pass |
| Security / Privacy | Public-search test creates a private interview with a unique keyword and searches for that keyword without authentication. | Private interview is absent from search results and response payload. | Private interview did not appear in public results. | Pass |
| Reliability | Automated test repeats valid save, permission-check, and search operations 100 times. | 100/100 operations complete without an unexpected error or data inconsistency. | 100/100 operations completed successfully. | Pass |
| Performance | Load test searches 10,000 interview records for 100 queries and measures response time. | At least 95% of queries finish within 2 seconds. | 96/100 queries finished within 2 seconds (96%). | Pass |
| Maintainability | CI runs the configured linter and static analyzer on changed source files. | No critical/high-severity findings; lint checks pass. | No critical/high-severity findings; lint checks passed. | Pass |
| Usability | UI test submits the interview form with required fields empty and checks the displayed validation messages. | Each missing field is identified with a clear message; form is not submitted. | Missing title and date were identified; form submission was blocked. | Pass |

## How these checks run in CI
1. **Build stage:** Install dependencies and build the application.
2. **Functional stage:** Run permission and required-field unit/integration tests.
3. **Privacy stage:** Run public-search access-control tests.
4. **Reliability stage:** Run repeated-operation and regression tests.
5. **Performance stage:** Run the search benchmark against a fixed 10,000-record test dataset.
6. **Maintainability stage:** Run linting and static code analysis.
7. **Usability stage:** Run automated browser tests for form validation.
8. **Report stage:** Collect test output and publish the validation evidence.

## Pipeline decision
- **Pass:** All mandatory checks meet their expected results.
- **Fail:** Any mandatory check fails, a threshold is missed, or a required test/report is missing.
- A privacy or permission failure must always fail the pipeline; it must not be treated as a warning.

> Replace the sample actual results and statuses with real test-run output when the application and CI pipeline are available.
