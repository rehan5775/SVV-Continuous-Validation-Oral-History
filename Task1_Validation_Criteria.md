# Task 1: Software Quality Validation Criteria

The following criteria are measurable and can be checked automatically for the Digital Oral History Archive.

| Quality attribute | Validation criterion | Expected result |
|---|---|---|
| Functional correctness | Attempt to publish an interview when interviewee permission is missing or denied. | The system blocks publication and displays a clear permission error. |
| Functional correctness | Submit an interview record with a missing required field, such as title, interviewee name, recording date, or recording file. | The system rejects the incomplete record and identifies the missing field. |
| Security / Privacy | Search public records using a private interview title, interviewee name, or unique keyword. | Private interviews are not returned in public search results or public API responses. |
| Reliability | Run the same valid save, permission-check, and search operations repeatedly (for example, 100 cycles). | No unexpected application errors occur and saved data remains consistent in all cycles. |
| Performance | Search a test collection of 10,000 interviews using common keywords. | At least 95% of searches complete within 2 seconds under the defined test environment. |
| Maintainability | Run automated static code analysis on the changed code. | No critical or high-severity findings are reported; code meets the project's configured lint and complexity rules. |
| Usability | Submit an incomplete form and inspect the validation feedback. | The form clearly identifies each missing or invalid field and provides an understandable correction message. |

## Measurement notes
- Performance measurements must record the dataset size, test environment, number of runs, and response-time percentile.
- Reliability testing should record the number of successful operations and unexpected failures.
- Static analysis thresholds should be configured in the repository so the same rules apply to every build.
- Public search privacy must be tested through the same public-facing search endpoint used by ordinary visitors.
