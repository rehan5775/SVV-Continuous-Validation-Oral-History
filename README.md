# SVV - Continuous Validation: Digital Oral History Archive

## Lab overview
This repository contains the three tasks for the lab **Continuous Validation Evidence in CI Pipelines**. The scenario is a Digital Oral History Archive used to store interviews, manage interviewee permissions, and publish approved recordings.

## Objectives
- Define measurable software quality criteria.
- Design automated checks that can run on every code change.
- Identify evidence that a CI pipeline should retain for each execution.

## Repository contents
| File | Description |
|---|---|
| `Task1_Validation_Criteria.md` | Measurable quality attributes and acceptance criteria |
| `Task2_Automated_Validation_Checks.md` | Automated checks and an illustrative results table |
| `Task3_Continuous_Validation_Evidence.md` | Evidence to capture and preserve in CI |

## Suggested CI execution
On every pull request and push to the main branch, the pipeline should:
1. Check out the submitted commit.
2. Install the required dependencies.
3. Run unit and integration tests for permissions, privacy, and required fields.
4. Run reliability/regression tests.
5. Run performance tests against a defined test dataset.
6. Run static analysis and maintainability checks.
7. Publish test reports, logs, performance results, and the commit identifier as pipeline artifacts.

## Important note about results
The Task 2 actual-result column contains **illustrative sample results** to demonstrate how a completed validation report may look. They are not results from a real deployed archive or an executed CI pipeline. Replace them with measured results when the actual application and automated test suite are available.

## Acceptance principle
A pipeline should pass only when all mandatory checks meet their thresholds. A failed security, permission, or privacy check must fail the pipeline and block the affected change from release.
