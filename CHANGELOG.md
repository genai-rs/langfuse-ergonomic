# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.17.4](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.17.3...v0.17.4) - 2026-12-21

### Other

- *(deps)* Update Rust crate trybuild to 1.0.128
- *(deps)* Update pre-1.0 Rust updates

## [0.17.3](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.17.2...v0.17.3) - 2026-12-20

### Other

- *(deps)* Update Rust crate langfuse-client-base to 0.28.0
- *(deps)* Update Rust crate langfuse-client-base to 0.27.0
- *(deps)* Update rust patch updates
- *(deps)* Update pre-1.0 Rust updates

## [0.17.2](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.17.1...v0.17.2) - 2026-12-07

### Other

- *(deps)* Update docker.io/postgres Docker tag to v19
- *(deps)* Update docker.io/redis Docker tag to v8
- *(deps)* Update langfuse live-test images to v4.94.0
- *(deps)* Update docker.io/clickhouse/clickhouse-server Docker tag to v26.11.12.3
- *(deps)* Lock file maintenance
- *(deps)* Update cgr.dev/chainguard/minio:latest Docker digest to b76ffa2

## [0.17.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.17.0...v0.17.1) - 2026-12-07

### Other

- *(deps)* bump serde_json to 1.0.157 (RUSTSEC-2026-0649/0650), replace yanked pin-project-lite and sha2
- *(deps)* Update rust patch updates
- *(deps)* Update Rust crate sha2 to 0.11.2
- *(deps)* Update rust patch updates
- *(deps)* Update pre-1.0 Rust updates

## [0.17.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.16.2...v0.17.0) - 2026-11-19

### Other

- *(deps)* [**breaking**] sha2 0.11, base64 0.23, gloo-timers 0.4, syn 3, uuid 1.29 (Rust 1.89)

## [0.16.2](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.16.1...v0.16.2) - 2026-11-18

### Other

- let the shared CI workflow report a red main as an issue

## [0.16.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.16.0...v0.16.1) - 2026-11-18

### Other

- let the release workflow request an OIDC token

## [0.16.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.15.2...v0.16.0) - 2026-11-18

### Added

- [**breaking**] jiff instead of chrono for dates

### Other

- release with the shared release-plz workflow

## [0.15.2](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.15.1...v0.15.2) - 2026-11-17

### Other

- *(deps)* Update cgr.dev/chainguard/minio:latest Docker digest to 68aab27
- *(deps)* Update docker.io/redis Docker tag to v7.4.12

## [0.15.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.15.0...v0.15.1) - 2026-11-14

### Fixed

- send agent, tool and the other new observation types as <type>-create events with API v3

### Other

- settings.yml lists the required checks that are actually enforced
- audit markdown against the current code

## [0.15.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.14.0...v0.15.0) - 2026-11-14

### Added

- [**breaking**] langfuse-client-base 0.25 and timvw-rust-runtime 0.4
- *(experiments)* the run() future is Send natively
- experiments over datasets with evaluators
- media uploads, downloads and reference strings
- #[observe] attribute and the observation context
- observation types, generation details, masking, prompt cache, Batcher::try_add

### Fixed

- update_generation sends the new optional fields only when set

### Other

- lock langfuse-client-base 0.25.0 and timvw-rust-runtime 0.4.0
- *(wasm)* an experiment end to end, the prompt cache and a media upload in Node.js
- inline format arguments in the observe example (MSRV clippy)
- live #[observe] nesting test; map caller ids of manual child observations for v4
- short README with live badges, guides under docs/, new examples, release both crates
- disambiguate links to the observe module
- *(wasm)* observation context, cancellation and #[observe] in Node.js; CI for the workspace
- observation types, generation details, masking, try_add, 5xx backoff and prompt cache
- run the WebAssembly suite (clippy + wasm-bindgen-test in Node.js)
- allow auto-merge (as in the client-base repos)
- release version 0.14.0

## [0.14.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.13.0...v0.14.0) - 2026-11-13

### Added

- build for WebAssembly (wasm32-unknown-unknown)
- [**breaking**] langfuse-client-base 0.22 / runtime 0.2: SecretString secret key, 0.14.0

### Other

- depend on langfuse-client-base 0.23 and timvw-rust-runtime 0.3 from crates.io
- use the reusable workflows from genai-rs/.github@main
- gate heavy jobs on local-ci attestation

## [0.13.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.12.0...v0.13.0) - 2026-11-13

### Added

- [**breaking**] send through timvw-rust-runtime (tower) with langfuse-client-base 0.21

### Other

- depend on langfuse-client-base 0.21 from crates.io
- give the live-test job read-only repository access
- check scores, the own trace and the API version in the live tests
- pin the live-test images by tag and digest
- allowlist the live-test keys in a gitleaks config
- keep the live-test keys out of the gitleaks curl rule
- run the live tests against a self-hosted Langfuse v4
- run the live tests for both Langfuse API versions

## [0.12.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.11.0...v0.12.0) - 2026-11-10

### Added

- [**breaking**] upgrade to langfuse-client-base 0.20

### Other

- lock langfuse-client-base 0.20.0

## [0.11.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.10.0...v0.11.0) - 2026-11-10

### Added

- [**breaking**] add the Langfuse v4 read path and deprecate v3-only reads
- [**breaking**] add ApiVersion and the Langfuse v4 (OpenTelemetry) write path
- [**breaking**] upgrade to langfuse-client-base 0.19

### Fixed

- skip unknown level and map invalid observation bodies to serialization errors
- align v4 reads with the observations API limits
- harden the v4 write state
- keep v4 spans complete and propagate trace attributes

### Other

- drop ineffective allow(deprecated) on trace_list call
- note list_traces behaviour changes with client-base 0.19
- assert Retry-After and x-request-id on rate-limit errors
- lock langfuse-client-base 0.19.0

## [0.10.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.9.0...v0.10.0) - 2026-11-07

### Added

- [**breaking**] upgrade to langfuse-client-base 0.18

## [0.9.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.8.2...v0.9.0) - 2026-11-06

### Added

- [**breaking**] upgrade to langfuse-client-base 0.17

### Other

- lock langfuse-client-base 0.17.0

## [0.8.2](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.8.1...v0.8.2) - 2026-11-05

### Other

- *(deps)* Lock file maintenance
- *(deps)* Update Rust crate tokio to ^1.54.1
- *(deps)* Update Rust crate bon to ^3.10.3

## [0.8.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.8.0...v0.8.1) - 2026-10-28

### Other

- *(deps)* bump langfuse-client-base to 0.16.1
- adopt common lint baseline
- grant actions read to the shared security workflow
- inline format args (clippy 1.88 uninlined_format_args)
- switch to shared genai-rs workflows
- fail on rustdoc warnings, add docs.rs metadata and Renovate lockfile maintenance

## [0.8.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.7.1...v0.8.0) - 2026-10-27

### Added

- [**breaking**] migrate to langfuse-client-base 0.16

### Other

- *(renovate)* move security-update settings into vulnerabilityAlerts

## [0.7.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.7.0...v0.7.1) - 2026-10-27

### Fixed

- surface HTTP client build errors instead of falling back silently
- preserve dataset schemas across client models
- bound shutdown result tracking
- reconcile ordered batcher flush results
- drain batcher shutdown retries
- drain bounded retries during shutdown
- reject invalid chat prompt messages before HTTP
- *(deps)* keep Renovate updates within Rust 1.88
- patch locked security dependencies and audit committed lockfile

### Other

- extract batcher helpers and register comprehensive_batch_test example
- move API methods into their domain modules
- add cargo-semver-checks job
- dedupe 0.7.0 changelog headings
- *(deps)* update webpki-root-certs to clear RUSTSEC-2026-0383
- *(deps)* update lockfile to clear RUSTSEC-2026-0382
- support optional observation metadata model
- gate Langfuse release publication
- characterize shutdown retry loss on partial failures
- *(deps)* Update rust minor updates
- *(deps)* Update rust patch updates

## [0.7.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.6.4...v0.7.0) - 2026-10-03

### Fixed

- preserve explicit null dataset schemas
- [**breaking**] migrate ergonomic client to client-base 0.15
- Adapt score values, dataset schemas, batch handling, and examples to client-base 0.15.0 while preserving ingestion payloads and generation token usage.
- Keep trace date filters in RFC3339 format despite the base client's datetime query serialization.

### Changed

- **Breaking:** Upgrade `langfuse-client-base` to 0.15.0. Re-exported models now use typed timestamps and updated ingestion variants such as `TraceEvent1`; the SDK-log ingestion variant is no longer available.
- **Breaking:** `get_observation` returns the re-exported `ObservationsViewSingle`, with `Option<String>` trace IDs and typed timestamps. Observation lists retain the `ObservationsViews` alias.
- Preserve the ergonomic builders' UTC datetime and string timestamp-filter inputs, converting them to the base client's typed dates. Invalid RFC3339 filters and non-object, non-null dataset schemas return validation errors before sending a request.

## [0.6.4](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.6.3...v0.6.4) - 2026-10-03

### Fixed

- *(deps)* replace yanked chacha20 lockfile version
- prepare compatible crate release with rendered notes
- *(deps)* update rustls for RUSTSEC-2026-0285
- *(deps)* update locked h2 to patched 0.4.16
- send generation token usage to Langfuse
- adapt to langfuse-client-base 0.12.0 breaking API changes
- update rustls-webpki to fix security advisory
- *(deps)* Update rustls-webpki to 0.103.12
- *(deps)* Update vulnerable dependencies
- add OpenSSL to allowed licenses and clean up stale deny.toml skip entries
- *(deps)* update dependencies with reqwest 0.13 feature rename fix

### Other

- *(deps)* Update Rust crate reqwest to ^0.13.5
- verify generation usage against live Langfuse
- *(deps)* Update Rust crate thiserror to ^2.0.20
- *(deps)* Update rust patch updates
- *(deps)* Update rust patch updates
- *(deps)* Update actions/cache action to v6
- *(deps)* Update rust patch updates
- *(deps)* Update rust patch updates
- *(deps)* Update github-actions to v7
- *(deps)* Update rust patch updates
- *(deps)* Update rust patch updates
- rename deprecated app-id to client-id in create-github-app-token
- *(deps)* Update Rust crate tokio to ^1.52.3
- *(deps)* Update Rust crate reqwest to ^0.13.3
- fix import ordering
- *(deps)* Update rust minor updates
- automerge core dependency updates
- *(deps)* Update Rust crate rand to ^0.10.1
- *(deps)* Update codecov/codecov-action action to v6
- *(deps)* Update rust patch updates
- *(deps)* Update actions/create-github-app-token action to v3
- *(deps)* Update Rust crate chrono to ^0.4.44
- *(deps)* Update Rust crate anyhow to ^1.0.102
- *(deps)* Update rust minor updates
- remove Gitleaks secret scanning ([#91](https://github.com/genai-rs/langfuse-ergonomic/pull/91))
- add MSRV status checks to branch protection
- *(deps)* Update rust patch updates
- bump MSRV to 1.88

### Changed

- Minimum supported Rust version is now 1.88 (previously 1.83).

### Fixed

- Preserve the public `ObservationsViews` response name after the base client renamed the legacy API type to `LegacyObservationsViews`.
- Generate GitHub release notes using supported release-plz template variables and link to the tagged changelog.
- Update locked `chacha20` from the yanked 0.10.0 release to 0.10.2.
- Send generation token counts as `usageDetails` instead of silently dropping them, preserving partial counts and explicit totals. Thanks to @sdtnjung for reporting [#115](https://github.com/genai-rs/langfuse-ergonomic/issues/115).

## [0.6.3](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.6.2...v0.6.3) - 2026-01-19

### Other

- *(deps)* Update Rust crate thiserror to ^2.0.18
- *(deps)* Update rust patch updates
- *(deps)* Update Rust crate serde_json to ^1.0.148

## [0.6.2](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.6.1...v0.6.2) - 2025-12-23

### Other

- install latest cargo-deny
- *(deps)* Update rust patch updates
- *(deps)* Update actions/cache action to v5
- *(deps)* Update Rust crate reqwest to ^0.12.25
- *(deps)* Update rust minor updates
- *(deps)* Update Rust crate reqwest-retry to ^0.8.0
- *(deps)* Update rust patch updates

## [0.6.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.6.0...v0.6.1) - 2025-11-24

### Added

- support queue ids and new ingestion variants

### Other

- *(deps)* Update actions/checkout action to v6
- *(deps)* Update Rust crate langfuse-client-base to ^0.6.1
- allow Cargo.lock tracking for release automation
- unblock security workflow by aligning dataset schema
- *(deps)* Update rust minor updates
- *(deps)* Update rust patch updates
- remove RENOVATE_ANALYSIS.md
- Update MSRV badge from 1.82 to 1.83
- Update MSRV from 1.82 to 1.83
- Add issues:write permission to cargo-audit workflow (genai-rs-41)
- fix Renovate strategy and improve version clarity (genai-rs-11)

## [0.6.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.5.0...v0.6.0) - 2025-10-12

### Other

- Remove emojis from example code
- Add reqwest-middleware support to langfuse-ergonomic
- *(deps)* Update github/codeql-action action to v4

## [0.5.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.4.0...v0.5.0) - 2025-10-03

### Changed

- **BREAKING**: replace JSON values with strongly-typed API responses for all read methods
  - `list_traces()` now returns `langfuse_client_base::models::Traces`
  - `get_trace()` now returns `langfuse_client_base::models::TraceWithFullDetails`
  - `get_observations()` now returns `langfuse_client_base::models::ObservationsViews`
  - `get_observation()` now returns `langfuse_client_base::models::ObservationsView`
  - `create_dataset()`, `get_dataset()`, `list_datasets()` now return typed `Dataset` structs
  - `get_dataset_run()`, `get_dataset_runs()` now return typed dataset run structs
  - `create_dataset_item()`, `get_dataset_item()`, `list_dataset_items()` now return typed item structs
  - `get_prompt()`, `list_prompts()` now return typed prompt structs

### Fixed

- update README to use comments for equivalent imports example
- mark duplicate import example as ignored in doc test

### Other

- run cargo fmt

## [0.4.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.3.0...v0.4.0) - 2025-10-03

### Added

- expose env builder and client batcher helper

### Fixed

- align example formatting for CI
- update jitter rng for rand 0.9

### Other

- let release-plz retrigger CI runs
- mark codecov statuses as informational
- remove emojis from documentation and scripts
- migrate to dedicated client builder
- introduce dedicated client builder
- adopt langfuse-client-base builders
- *(deps)* Update Rust crate thiserror to v2
- *(deps)* Update Rust crate rand to 0.9
- *(deps)* migrate config renovate.json5
- replace README emoji with plain text
- *(deps)* Update github-actions to v5
- align renovate config with library defaults
- rename***REMOVED*** to ***REMOVED*** guide

## [0.3.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.2.1...v0.3.0) - 2025-08-30

### Added

- improve CI/CD and tooling
- improve error handling with better status mapping
- improve public API ergonomics
- improve batcher with better documentation and metrics
- add stricter branch protection with quality checks
- harden CI with comprehensive testing and checks
- add dependency management with cargo-deny
- add comprehensive batch test example
- add security workflows for secrets and vulnerability scanning
- add optional compression support via feature flag
- add final polish to batch processing
- enhance batching with comprehensive improvements
- implement batching with 207 Multi-Status and auto-chunking
- add Trace URLs and BYO IDs support

### Fixed

- suppress false positive security alerts for session_id/user_id
- resolve compilation error in delete_multiple_traces
- improve error messages with context
- documentation inconsistencies and code cleanup
- remove missing_docs lint to fix CI
- remove clippy pedantic lints to fix CI
- remove deprecated unmaintained key from cargo-deny config
- add CDLA-Permissive-2.0 to allowed licenses
- resolve clippy pedantic warnings
- update rate limit test to match new error format
- resolve clippy warnings
- formatting issues
- resolve clippy unused variable warning in test
- apply cargo fmt
- resolve clippy bool_assert_comparison warning
- resolve clippy redundant_closure warning
- apply cargo fmt
- implement validate method and improve correctness
- align TLS features with reqwest dependencies
- apply cargo fmt
- clean up dependencies and use tracing instead of eprintln
- update branch protection check names to match CI output
- remove problematic MSRV and minimal-versions tests
- correct doctest compilation errors
- remove unused pretty_assertions dependency
- format code to pass CI checks
- resolve flaky test_shutdown_idempotency test
- production-ready batching improvements
- apply cargo fmt formatting
- address production-readiness feedback
- resolve clippy warnings
- apply cargo fmt formatting

### Other

- add comprehensive mock tests for API endpoints
- improve crate-level documentation
- add Renovate configuration for automated dependency updates
- add comprehensive batch processing documentation
- fix formatting issues for CI
- fix formatting issues

## [0.2.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.2.0...v0.2.1) - 2025-08-29

### Added

- update release-plz config to match langfuse-client-base
- add MSRV label for minimum supported Rust version tracking
- enforce linear history with rebase-only merge strategy ([#12](https://github.com/genai-rs/langfuse-ergonomic/pull/12))

### Fixed

- critical security and CI improvements
- update documentation and add missing files
- add comparison links section to PR body template
- add PR body and release body templates to release-plz config ([#11](https://github.com/genai-rs/langfuse-ergonomic/pull/11))
- update branch protection rules to include beta rust checks ([#10](https://github.com/genai-rs/langfuse-ergonomic/pull/10))

### Other

- add repository settings configuration and branch management docs

## [0.2.0](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.1.1...v0.2.0) - 2025-08-29

### Added

- Add production-ready features for batch processing ([#8](https://github.com/genai-rs/langfuse-ergonomic/pull/8))

### Other

- migrate to Bon builder pattern ([#6](https://github.com/genai-rs/langfuse-ergonomic/pull/6))

## [0.1.1](https://github.com/genai-rs/langfuse-ergonomic/compare/v0.1.0...v0.1.1) - 2025-08-29

### Added

- implement observations and scores APIs ([#5](https://github.com/genai-rs/langfuse-ergonomic/pull/5))
- Add comprehensive examples and update README
- Add working example for trace creation

### Fixed

- correct release-plz configuration syntax
- remove workspace configuration from release-plz ([#2](https://github.com/genai-rs/langfuse-ergonomic/pull/2))
- Make codecov checks informational only

### Other

- add migration context to ***REMOVED*** guide ([#4](https://github.com/genai-rs/langfuse-ergonomic/pull/4))
- convert to standalone langfuse-ergonomic repository
- Merge pull request #7 from timvw/docs/improve-readme-badges
- Merge pull request #6 from timvw/chore/configure-renovate-comprehensive
- Configure comprehensive Renovate ***REMOVED***
- Remove unused top-level docs and examples

## [0.1.0](https://github.com/timvw/langfuse-rs/releases/tag/langfuse-ergonomic-v0.1.0) - 2025-08-28

### Added

- Add automatic formatting to CI pipeline for generated code
- add code coverage with Codecov integration
- add CI/CD with release-plz and GitHub Actions
- initial implementation of langfuse-rs

### Fixed

- resolve clippy warnings in generated and ergonomic code
- update ergonomic crate to work with generated OpenAPI client
- resolve all build warnings and add from_env constructor

### Other

- add pre-commit hooks and development workflow
- enhance API documentation and references
