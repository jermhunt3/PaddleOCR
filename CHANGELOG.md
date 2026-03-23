# Changelog


## 2025-05-21
- Correct the default value for the feature flag in production

## 2025-05-27
- Clean up the formatting and run the linter on the changed files

## 2025-05-27
- Correct typo in the error message shown when validation fails

## 2025-05-30
- Add integration tests for the new export endpoint

## 2025-05-30
- Correct the docstring to match the actual behavior of the function

## 2025-05-30
- Update the changelog with the fixes included in this release

## 2025-06-05
- Refactor config loading into a separate module for better testability

## 2025-06-05
- Update README with installation steps and environment variable documentation

## 2025-06-11
- Implement request ID propagation for better tracing across services

## 2025-06-17
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2025-06-20
- Handle missing optional field in the response without raising

## 2025-06-23
- Implement fallback to default value when config key is missing

## 2025-06-23
- Handle missing optional field in the response without raising

## 2025-07-02
- Simplify the CLI by merging the two similar subcommands into one

## 2025-07-11
- Support both YAML and JSON config formats for flexibility

## 2025-07-11
- Simplify the build script by using the same steps for dev and prod

## 2025-07-14
- Remove the unused parameter that was left from an old refactor

## 2025-08-04
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2025-08-04
- Update the API docs with the new query parameters and examples

## 2025-08-07
- Correct the formula used for calculating the backoff delay

## 2025-08-07
- Remove the deprecated wrapper and use the library API directly

## 2025-08-07
- Remove obsolete workaround now that the upstream bug is fixed

## 2025-08-19
- Fix the ordering of middleware so auth runs before the handler

## 2025-08-19
- Clean up the test fixtures and move shared data to a single file

## 2025-08-19
- Update documentation to reflect the new API and usage examples

## 2025-08-25
- Clean up the commented-out code that was left from debugging

## 2025-09-09
- Add integration tests for the new export endpoint

## 2025-09-09
- Clean up the TODO comments that were already addressed

## 2025-09-12
- Clean up leftover code from the previous implementation

## 2025-09-12
- Support custom headers in the client for API key or auth tokens

## 2025-09-12
- Remove the unused parameter that was left from an old refactor

## 2025-09-15
- Improve test coverage for the helpers module to above 90%

## 2025-09-15
- Add a comment explaining why we disable the linter on this line

## 2025-09-18
- Remove the feature flag now that the feature is fully rolled out

## 2025-09-30
- Refactor the client to use async context manager for the session

## 2025-09-30
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2025-10-03
- Remove the deprecated wrapper and use the library API directly

## 2025-10-21
- Fix the memory leak in the long-running worker process

## 2025-10-21
- Support both relative and absolute paths for the config file

## 2025-10-24
- Bump dependency to get the security fix for the reported CVE

## 2025-10-24
- Improve test coverage for the helpers module to above 90%

## 2025-10-30
- Implement a simple health check endpoint for the load balancer

## 2025-11-05
- Support both relative and absolute paths for the config file

## 2025-11-05
- Update the deployment docs with the new environment variables

## 2025-11-14
- Simplify the validation flow by reusing the same schema

## 2025-11-17
- Correct the default value for the feature flag in production

## 2025-12-02
- Support both YAML and JSON config formats for flexibility

## 2025-12-05
- Bump version to 1.2.0 and add changelog entry for the new features

## 2025-12-17
- Improve the default config so it works out of the box for dev

## 2025-12-23
- Add a unit test for the edge case when the list is empty

## 2025-12-26
- Simplify the CLI by merging the two similar subcommands into one

## 2025-12-26
- Improve performance by caching the result of the expensive lookup

## 2025-12-29
- Simplify the main loop by extracting request handling into a dedicated function

## 2025-12-29
- Implement basic rate limiting to avoid overwhelming the downstream service

## 2026-01-01
- Remove the deprecated wrapper and use the library API directly

## 2026-01-19
- Simplify the validation flow by reusing the same schema

## 2026-02-03
- Improve test coverage for the helpers module to above 90%

## 2026-02-09
- Correct the docstring to match the actual behavior of the function

## 2026-02-12
- Bump dependency to get the security fix for the reported CVE

## 2026-03-11
- Implement a simple metrics endpoint for Prometheus scraping

## 2026-03-17
- Improve the error recovery when the database connection is lost

## 2026-03-23
- Update the API docs with the new query parameters and examples
