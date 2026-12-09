# Changelog

All notable changes follow [Keep a Changelog](https://keepachangelog.com/) and
this project uses semantic versioning.

## [Unreleased]

### Fixed

- Give each Redis benchmark its own expiring keys so previous runs cannot affect results.

- Keep the concurrency example deterministic at window boundaries.

- Clean up only the keys created by each Redis integration test.

- Run synchronous backend checks on a worker thread in async decorators.

- Avoid evaluating user display names when a primary key is available.

- Support configuring a key function directly as a Python callable.

- Accept single strings as well as lists for exempt paths and rule methods.

- Use injected backends and clocks even when they evaluate as false.

- Apply the same string and length checks to quota consumption and reset.

- Validate integer quotas and finite window durations at construction.

- Corrected the minimum setuptools version for the package’s license metadata.
- Documented direct installation from GitHub and added a runnable first example.

### Planned

- ASGI-native middleware adapter
- Prometheus metrics hooks
- Redis Cluster key-tag guidance

## [0.1.0] - 2026-07-23

### Added

- Fixed-window, sliding-window-counter, and token-bucket algorithms
- Thread-safe in-memory backend with striped locks and lazy cleanup
- Distributed Redis backend with atomic Lua scripts
- Sync and async function decorators
- Django middleware and per-view decorator
- HTTP rate-limit response headers
- Deterministic clocks for testing
- Concurrency, integration, benchmark, and memory-measurement suites
- GitHub Actions CI and trusted PyPI publishing workflow
