# Changelog

All notable changes to this add-on are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-12-26

### Added

- `map.json` endpoint: the map as shapes, with the outline of every room, the
  robot, its track, and how much of every room it has covered. The map card of the
  integration draws the map with it.
- `last_cleaned` for every room. The app works it out from the robot's track at the
  end of a job, and keeps it across restarts. This needs
  `map_poll_interval_seconds` above 0.
- The room that the robot is in.

### Fixed

- Start after a pause cleaned everything, instead of continuing with the rest of
  the chosen rooms or zones.

## [1.1.0] - 2026-12-26

### Added

- Watchdog support. If **Watchdog** is on, Home Assistant restarts the app when
  it stops responding or a poll hangs for more than an hour. An outage of the
  Xiaomi cloud or a rejected login does not cause a restart.
- `/healthz` answers 503 if polling is stuck.
- `api_token` option: clients must send this token. The integration needs a
  version newer than 1.3.0 for it.
- `auth_status` websocket message, so that Home Assistant can ask for a new login.

### Changed

- New icon and logo.
- While cleaning, the status is updated together with the live map, not only every
  `poll_interval_seconds`. It is also checked several times after a command.

### Fixed

- Other web sites could control the vacuum through the browser of someone on the
  same network. Their requests are now rejected.
- The `rpc` endpoint reached every device of the Mi account, not only vacuums.
- An expired login was never renewed: the re-authentication did nothing.
- A failed login replaced the working one, and a wrong password was accepted if
  the device ID matched the stored session.
- After a restart of Home Assistant, entities could be missing until the next poll.
- Websocket messages could be corrupted when a client connected during an update.
- Commands waited for map downloads, up to about ten seconds.
- The live map could stop right after the start of a cleaning, or never stop while
  the vacuum was unreachable.
- Rooms stayed without names if loading the names failed once.
- `build.sh` works with a local `go.work` file.

## [1.0.0] - 2026-06-22

Initial release. Bridges the Xiaomi Home (MIoT) cloud to Home Assistant via
[`go-xiaomi-home`][lib].

### Added

- Mi account authentication with email/phone 2FA and persistent sessions
  (`/data/session.json`), so verification is a one-time step per device id.
- Robot-vacuum discovery and periodic status polling, broadcast as JSON
  snapshots over a websocket (`/ws`).
- Live map streaming while cleaning: the map is downloaded, parsed, and rendered
  to a labelled PNG server-side, with lightweight `map_frame` events on the
  socket and the image served at `GET /device/{did}/map.png`.
- HTTP command surface: `start`, `stop`, `pause`, `dock`, `locate`,
  `set_fan_speed`, `clean_rooms`, `refresh_map`, `poll`, and raw `rpc`.
- `command_status` events for command progress.
- Exponential backoff with jitter on cloud calls and silent re-authentication on
  session expiry.
- Multi-arch (amd64, aarch64) packaging on `ghcr.io/hassio-addons/base:19.0.0`
  with s6-overlay v3, an AppArmor profile, and keyless-signed GHCR images.

### Notes

- The upstream `go-xiaomi-home` client is not goroutine-safe; all cloud access is
  serialized through a single mutex, including the live-map renderer.
- `go-xiaomi-home` is a private module pinned by version in `go.mod`; CI fetches
  it with a short-lived GitHub App token and the container build vendors it
  ephemerally so no credential enters a Docker layer (see `DOCS.md`).

[lib]: https://github.com/alex-savin/go-xiaomi-home
