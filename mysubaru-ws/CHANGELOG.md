# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [1.6.0] - 2026-12-28

### Fixed

- `run_time` of a remote start is no longer replaced by the time of the climate
  profile. Without it, the time of the profile is still used (go-mysubaru v2.3.0).

## [1.5.2] - 2026-12-28

### Fixed

- **An unlocked car could be shown as locked for up to an hour after a trip.** The
  report at the end of a trip can still say that the doors are locked, although
  they are unlocked to get out. The app now asks the car again 3 minutes after
  every new report, not only if it says that the car is unlocked. This is about
  one more request per trip, and none if `location_poll_interval_seconds` is 0.
- After locking or unlocking from Home Assistant, the state that a location request
  returned could be ignored until the next trip.

## [1.5.1] - 2026-12-26

### Fixed

- After unlocking from Home Assistant, a vehicle locked with the key was shown as
  unlocked until the app restarted or locked it again. The app had marked the hood
  as unlocked, too, which no report corrects (go-mysubaru v2.2.1).

## [1.5.0] - 2026-12-26

These changes need version 1.4.0 of the MySubaru integration.

### Added

- Home Assistant finds the app by itself and offers to set up the integration.
- Verification codes can be sent by text message, too.
- `/auth/status` tells why a login was rejected (`reason`), if MySubaru rejected
  the PIN (`pin_rejected`), and where a verification code can be sent
  (`contact_methods`).

### Changed

- A new PIN can be set without logging in to MySubaru again.
- Failed requests to `/auth/*` answer with JSON, which has a `reason` that the
  integration can translate (go-mysubaru v2.2.0).

## [1.4.0] - 2026-12-26

### Added

- Watchdog support. If **Watchdog** is on, Home Assistant restarts the app when
  it stops responding or an update from MySubaru hangs for more than an hour. An
  outage of MySubaru or a rejected login does not cause a restart.
- `/healthz` answers 503 if updates are stuck.

## [1.3.1] - 2026-12-26

### Changed

- New icon and logo.

### Fixed

- Climate presets defined by Subaru, such as "Full Cool", are available again.
  They were missing in 1.3.0 (go-mysubaru v2.1.1).

## [1.3.0] - 2026-12-26

### Changed

- Upgraded to go-mysubaru v2.1.0. A remote command is sent only once, and is
  `finished` only if the vehicle confirmed it.

- **The API port is no longer published on the host by default.** The MySubaru
  integration does not need it, but anyone on the network could use it to unlock
  the car. If you connect from another machine, set the host port in the app's
  network settings, and preferably an `api_token` as well.
- Location polling defaults to once per hour instead of every 5 minutes, because
  each request wakes up the vehicle and uses its battery. Configured values are
  kept.
- `POST /auth/config` and `/auth/verify` answer after the login. The vehicles are
  loaded in the background, which previously could exceed the 10 seconds that the
  integration waits.
- `remote_start` with a delay answers `scheduled` as soon as it is accepted. The
  final status follows on the websocket.

### Added

- `api_token` option: clients must send it as `Authorization: Bearer <token>`.
  This needs version 1.3.0 of the integration.
- `/auth/status` reports `state` and, if the login does not work, `error`.
- Failed commands include the reason in `message`, and `ev_charge_settings`
  returns the settings.
- `ReportedAt` in the vehicle data: when the vehicle sent its state, which can be
  long before it was fetched.

### Fixed

- **A locked car could be shown as unlocked for up to an hour.** Vehicles often
  report that they are unlocked when parked, but not that they are locked a moment
  later. The app now asks once more after 3 minutes, unless
  `location_poll_interval_seconds` is 0.
- A state that the vehicle reported before a confirmed lock or unlock command no
  longer replaces the new state after 2 minutes.
- **Requests from other web sites are rejected.** Any page open in a browser on
  the same network could unlock or start the car.
- The app no longer gives up on MySubaru after an outage at startup, and its API
  is available during an outage.
- Rejected credentials are not sent again for an hour, to avoid locking the
  account, and a pending 2FA verification can be completed after a restart.
- Crash with `concurrent write to websocket connection`.
- New websocket clients get the state of all vehicles, not the last message.
- Old data is no longer sent as new when MySubaru can't be reached, and the
  failure is logged.
- `poll_interval_seconds` sent to `/auth/config` is used again after a restart.
- A failed location request no longer causes a new login.

## [1.2.1] - 2026-06-22

### Fixed

- **Valet status errors for vehicles without valet mode** (via go-mysubaru
  v2.0.1): `GET /vehicle/{vin}/valet_status` no longer logs
  `error parsing response` / `get valet status failed` on every dashboard
  reconnect. The MySubaru backend returns the valet `data` field as a plain
  string for vehicles that don't have valet mode provisioned; the library now
  treats that as a disabled configuration instead of a JSON unmarshal error.

## [1.2.0] - 2026-06-12

### Changed

- **Upgraded to go-mysubaru v2.0.0** (`github.com/alex-savin/go-mysubaru/v2`):
  - All library calls are now context-aware; in-flight vehicle commands are
    detached from the HTTP request so a disconnecting caller cannot abort them,
    while read endpoints cancel with the request
  - Session validity is cached library-side for 4 minutes after any successful
    response, removing up to 3 MySubaru round-trips per command — remote
    commands and polls issued in bursts respond noticeably faster
  - HTML error pages from the MySubaru backend are now detected uniformly for
    every endpoint
- WebSocket/HTTP API of the add-on is unchanged; no Home Assistant
  integration update is required

## [1.1.0] - 2026-03-05

### Added

- **Horn & Lights**: `horn_start`, `horn_stop`, `lights_start`, `lights_stop` endpoints
- **Cancel Commands**: `lock_cancel`, `unlock_cancel`, `engine_start_cancel`, `lights_cancel`, `horn_lights_cancel`
- **Valet Mode**: `valet_start`, `valet_stop`, `valet_status` (GET), `valet_settings` (GET), `save_valet_settings`
- **GeoFence Alerts**: `geofence_activate`, `geofence_deactivate`, `set_geofence`, `update_geofence`, `delete_geofence`, `geofence_settings` (GET), `save_geofence_settings`
- **Speed Fence Alerts**: `speedfence_activate`, `speedfence_deactivate`, `set_speedfence`, `speedfence_settings` (GET), `save_speedfence_settings`
- **Curfew Alerts**: `curfew_activate`, `curfew_deactivate`, `set_curfew`, `curfew_settings` (GET), `save_curfew_settings`
- **Trip Tracker**: `triplog_start`, `triplog_stop`, `trips` (GET), `delete_trip`
- **POI/Destinations**: `send_poi`, `favorite_pois` (GET), `save_favorite_poi`
- **EV Charge Management**: `ev_charge_settings` (GET), `save_ev_charge_settings`, `delete_ev_charge_schedule`
- **Climate Presets**: `save_climate_presets`, `delete_climate_preset`
- **Vehicle Info**: `recalls` (GET), `warning_lights` (GET), `model_info` (GET)
- **Roadside Assistance**: `roadside_assistance` (GET), `request_roadside_assistance`
- **Auth**: `POST /auth/refresh_vehicles` to force-refresh vehicle list
- **Integration**: Switch entities for Valet Mode, GeoFence, Speed Fence, Curfew toggles
- **Integration**: 11 new button entities (horn, lights, cancel ops, trip log)
- **Integration**: 22 HA services for parameterized commands and data queries
- **Integration**: `services.yaml` with full field schemas for HA UI

### Changed

- Updated go-mysubaru to v0.0.0-20260223102448-f886644cd93f
- Updated Go to 1.26, golang.org/x/net to 0.51.0
- Vehicle handler now accepts GET for data retrieval endpoints (previously POST-only)
- Integration manifest version bumped to 1.1.0

## [1.0.2] - 2026-01-13

### Fixed

- Added automatic session re-authentication when `InvalidToken` errors occur during polling
- Location polling now detects session expiration and recovers automatically
- Vehicle status polling now handles session expiration gracefully

## [1.0.1] - 2026-01-12

### Changed

- Updated base image from `ghcr.io/home-assistant/base:latest` to `ghcr.io/hassio-addons/base:19.0.0`
- Migrated from s6-overlay v2 to v3 service structure
- Moved binary location from `/usr/bin/ws-server` to `/usr/local/bin/ws-server`
- Replaced `services.d` and `cont-init.d` with modern `s6-rc.d` structure
- Consolidated configuration loading into the service run script
- Updated AppArmor profile for s6-overlay v3 compatibility

## [1.0.0] - 2026-01-11

### Added

- Initial release
- WebSocket server for real-time vehicle status
- Health endpoint at `/health`
- Authentication endpoints (`/auth/config`, `/auth/status`, `/auth/send_code`, `/auth/verify`)
- Configurable options:
  - `log_level`: Log verbosity (debug, info, warn, error)
  - `poll_interval_seconds`: Vehicle status polling interval
  - `location_poll_interval_seconds`: GPS location update interval
- AppArmor security profile
- s6-overlay service management
- Multi-architecture support (amd64, aarch64)
