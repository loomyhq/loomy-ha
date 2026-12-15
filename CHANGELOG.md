# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-15

### Changed

- Reduced polling interval from 1 second to 5 seconds, significantly reducing
  recorder database growth and network traffic.

## [1.0.1] - 2026-12-11

First public release.

### Added

- P1 telegram parser for the Belgian e-MUCs standard.
- Energy sensors: consumption and injection totals, day/night tariffs.
- Power sensors: current consumption, injection, average demand, peak demand,
  and peak demand history for the last 13 months.
- Per-phase sensors: power consumption, injection, voltage, and current for
  L1/L2/L3.
- Gas and water meter sensors via M-Bus sub-meters.
- Diagnostic sensors: equipment IDs, EANs, tariff, breaker state, virtual
  relays, limiter and fuse thresholds, grid configuration, meter time, and
  text message.
- Config flow with auto-discovery via Zeroconf.
- HACS compatibility.

### Fixed

- Sensors no longer write state on every poll when the value has not changed,
  reducing recorder database growth.

## [0.1.4] - 2026-10-24

Initial pre-release.

[1.1.0]: https://github.com/loomyhq/loomy-ha/compare/1.0.1...1.1.0
[1.0.1]: https://github.com/loomyhq/loomy-ha/compare/0.1.4...1.0.1
[0.1.4]: https://github.com/loomyhq/loomy-ha/releases/tag/0.1.4
