# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Cover: the official logo of Roth (with its trademark notice)

## [0.1.3] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-20

### Added

- Roth Touchline SL underfloor heating through the public Roth Touchline SL
  API: one device per zone switched on, with its temperature, humidity,
  setpoint, heating state (idle, heating, cooling), program, mode, status,
  window flag and battery.
- Setpoint commands and program commands, each behind its own option, off
  by default; setpoints from 5 °C to a ceiling of 24 °C by default (16 to
  30 °C, never above 30 °C); a program only when all its temperatures stay
  within the same bounds; no command on a zone that cools or is switched
  off. Decided on a fresh read, sent within 3.5 s or refused unsent, "sent,
  without confirmation" when Roth stays silent.
- The token renewed by a new sign-in, never in a loop: never two sign-ins
  within a minute, a stop after a refused sign-in, spaced 15 min, 1 h, 6 h,
  24 h, kept in `/data` with the pauses after HTTP 429 or 5xx (never a
  secret in `/data`).
- "Test the connection" button, guides in English and French, cover image.

### Fixed

- A ceiling lowered while a program or "constant temperature" command was
  connecting is checked again right before it leaves: nothing is sent.
- The program list of a created zone never shrinks to "constant" when the
  programs could not be read (restart, controller missing once).
- Saving only the refresh interval keeps the connection; after a sign-in
  blocked by the minute between two, the next try comes when the minute is
  over.
- A program with a half-empty interval, or a module with a zone whose mode
  cannot be read, is never sent back.
- A zone on its own program or a temporary setpoint can be put on a program
  from the list.
- Program and zone names cut at 60 characters no longer end with a space.
- The status after refused credentials asks to save other credentials.

[Unreleased]: https://github.com/LM1LC3N7/gladys-touchline-sl/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-touchline-sl/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-touchline-sl/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-touchline-sl/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-touchline-sl/releases/tag/v0.1.1
