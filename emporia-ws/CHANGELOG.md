# Changelog

All notable changes to the Emporia Vue Websocket Add-on will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.0] - 2026-12-26

### Added

- Watchdog support. If **Watchdog** is on, Home Assistant restarts the app when
  it stops responding or a poll hangs for more than an hour. An outage of Emporia
  or a rejected login does not cause a restart
- `/healthz` answers 503 if polling is stuck

### Changed

- The app accepts connections while it logs in with the stored credentials

### Fixed

- Requests to Emporia and logins have a time limit of 30 seconds; a connection
  that hangs stopped the updates until the app was restarted
- A client that doesn't read its messages no longer blocks the others

## [1.2.0] - 2026-12-26

### Added

- Snapshots contain the energy used since midnight (`usage_day`), so that
  clients can count energy whatever the poll interval is
- New state is pushed right after an outlet or EV charger is switched
- `api_token` option: clients must send it as `Authorization: Bearer <token>`.
  The integration needs a version newer than 1.0.0 for it
- New icon and logo

### Changed

- A failed login replies `unavailable` instead of `unauthorized` unless Emporia
  rejected the credentials
- Migrated CI to the new Home Assistant builder actions

### Fixed

- A failed usage call no longer broadcasts a snapshot without usage
- The Emporia password is no longer written to the debug log
- A command for an outlet or EV charger that Emporia did not confirm replies with
  an error; it was acknowledged as if it had succeeded
- Switching an EV charger no longer turns off its off-peak schedule
- A wrong Emporia password is no longer accepted while an earlier login is still
  cached. The app logs in to Emporia once more after the update
- An expired session is renewed with the stored password

## [1.1.0] - 2026-06-10

### Added

- Cross-site WebSocket hijacking protection: browser connections must be
  same-origin or listed in the new `WS_ALLOWED_ORIGINS` setting (native
  clients without an `Origin` header are unaffected)
- Build-time version injection so the binary self-reports the add-on version
- Unit and concurrency (`-race`) tests for the WebSocket server

### Changed

- Updated `go-emporia-vue` to a concurrency-safe release. The upstream client
  is now safe for concurrent use, honors `EMPORIA_CREDENTIALS_FILE` at runtime,
  and no longer ignores the configured EV charging rate
- In-flight Emporia API calls are now cancelled on shutdown
- Aligned build tooling on Go 1.26

### Fixed

- Data races in the WebSocket hub (client auth flag, client count, auth status)
- A slow client could block broadcasts and new connections; network writes no
  longer happen while holding the hub lock
- Poll failures no longer broadcast stale/empty snapshots
- EV charger toggles now apply the requested charging rate
- Token cache now persists to `/data` across restarts
- Corrected the `poll_interval_seconds` fallback default (was 10, now 60)

## [1.0.1] - 2026-01-12

### Changed

- Migrated to hassio-addons/base:19.0.0 base image
- Restructured rootfs to use modern s6-overlay v3 (s6-rc.d) service management
- Binary path changed from /usr/bin to /usr/local/bin
- Updated AppArmor profile with simplified single-profile design

### Removed

- Deprecated services.d and cont-init.d directories

## [1.0.0] - 2026-01-12

### Added

- Translations for 8 languages (English, German, Spanish, French, Dutch, Portuguese, Italian, Polish)
- AppArmor security profile
- Initial release
- WebSocket server exposing Emporia Vue energy data
- Push-based updates with configurable poll interval
- Persistent authentication across restarts
- Device and channel data support
- Outlet/EVSE control functionality
- Health endpoint for monitoring
- Configurable log level
