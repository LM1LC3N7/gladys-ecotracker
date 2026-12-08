# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.6] - 2026-12-08

### Fixed

- French trademark notice: elision ("d'") before the owner's name

## [0.1.5] - 2026-12-08

### Changed

- Cover: the official logo of everHome (with its trademark notice)

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-11-24

### Changed

- Integration SDK 0.16.1 (no change for the device). The device now says
  `should_poll: false` (the integration reads the EcoTracker on its own
  schedule).

## [0.1.2] - 2026-10-29

### Fixed

- The counter guard keeps the value you accepted as a floor: after an
  accepted drop, a reading lower still is held (never counted without
  a new click) and the real value that follows is taken instead of being
  held as a jump; a reading back under an accepted jump is now held too and
  needs a new click.

## [0.1.1] - 2026-10-24

### Added

- First version: an EcoTracker (everHome) read through its local API
  (`/v1/json`) every 10 seconds, one device per reader, keyed by its serial
  number when it gives one.
- Net power as the energy-sensor power; the consumption index
  (`energyCounterIn`, Wh converted to kWh) as the only energy index,
  published once a minute and checked by a guard (never 0, a drop or a jump
  held until "Accept the held index" in two clicks, kept in `/data`).
- Tariff counters, injection, average power, power per phase and Wi-Fi
  signal as plain sensors (the injection is never billed).
- Old readings are not sent as live values: `agePower` above a minute,
  values unchanged for 15 minutes, a reading frozen before a restart.
- Status notes: no serial number, another reader at the address, an answer
  without serial after a reader with one, no power (PIN-locked meter),
  unusable counter, index held back.
- Unit check of the counters (index rise against the power, T1 + T2 against
  the index) and, for a reader without serial number, the shape of its
  answer checked after an outage; a fixed address is required for such a
  reader.
- Test button that never reads faster than the 10-second pace; pace and
  429/5xx pauses kept across restarts, pauses on a monotonic clock.

[Unreleased]: https://github.com/LM1LC3N7/gladys-ecotracker/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/LM1LC3N7/gladys-ecotracker/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/LM1LC3N7/gladys-ecotracker/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-ecotracker/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-ecotracker/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-ecotracker/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-ecotracker/releases/tag/v0.1.1
