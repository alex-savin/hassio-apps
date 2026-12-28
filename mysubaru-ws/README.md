# MySubaru Websocket App

Home Assistant app (formerly called add-on) that logs in to MySubaru and provides the state and the remote control of your vehicles to the [MySubaru integration](https://github.com/alex-savin/hassio-integration-mysubaru). It runs on amd64 and aarch64.

## Installation

1. Add the repository to Home Assistant:

   [![Add the repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Falex-savin%2Fhassio-apps)

   Or open the app store in the settings, click the three dots (⋮) → **Repositories**, and add `https://github.com/alex-savin/hassio-apps`.
2. Install **MySubaru Websocket** and start it.
3. Install the [MySubaru integration](https://github.com/alex-savin/hassio-integration-mysubaru), and enter your MySubaru credentials there. The app itself needs no configuration.

The app stores the credentials, so it logs in by itself after a restart. The log says so if MySubaru rejects them or asks for a verification code.

Turn on **Watchdog** on the app's page to have Home Assistant restart the app if it crashes, stops responding, or gets stuck. It is not restarted because MySubaru is unavailable or rejects the login.

## Features

- Vehicle status via websocket, sent to the integration after every poll and command
- Configurable polling intervals for vehicle and location data
- Full vehicle control: lock/unlock, remote start/stop, horn, lights, EV charge
- Safety alerts: geofence, speed fence, curfew with activate/deactivate controls
- Valet mode management
- Trip tracking: start/stop logging, retrieve history
- POI/destination management: send to vehicle nav, manage favorites
- EV charge schedule management
- Climate preset management
- Vehicle information: recalls, warning lights, model info
- Roadside assistance requests
- Cancel any pending command
- AppArmor security profile for hardened container security
- s6-overlay service management

## Configuration

| Option | Description | Default |
|--------|-------------|---------|
| `log_level` | Log verbosity (debug, info, warn, error) | `info` |
| `poll_interval_seconds` | How often to fetch the state that MySubaru has stored. This doesn't contact the vehicle | `300` (5 min) |
| `location_poll_interval_seconds` | How often to ask the vehicle for its position and current state (0 to never ask). Each request wakes up the vehicle and uses its battery | `3600` (1 hour) |
| `api_token` | If set, clients must send `Authorization: Bearer <token>`. Enter the same token in the integration, which needs version 1.3.0 or newer | - |

### How current is the data?

MySubaru only stores what the vehicle last sent. The vehicle sends its state on
some events, such as the end of a trip, but not every time it is locked or
unlocked. So the state from the end of a trip can be wrong a moment later,
however often MySubaru is polled: the car is shown as locked although it was
unlocked to get out, or as unlocked although it was locked with the key.

Only a location request makes the vehicle send its current state. The app sends
one every `location_poll_interval_seconds`, and one three minutes after every new
report. A door that is locked or unlocked with the key after that can still go
unnoticed until the next one. `ReportedAt` in the vehicle data is when the vehicle
last sent a report by itself, which a location request doesn't change; `timestamp`
is only when the app fetched the data.

## Endpoints

### Authentication & Configuration

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/healthz` | GET | Liveness check: `ok`, or 503 if updates from MySubaru are stuck. Used by the watchdog |
| `/ws` | GET | WebSocket vehicle status stream |
| `/auth/config` | POST | Set credentials |
| `/auth/status` | GET | Check auth state |
| `/auth/send_code` | POST | Request verification code (`?method=phone` for a text message) |
| `/auth/verify` | POST | Verify code (`?code=123456`) |
| `/auth/refresh_vehicles` | POST | Force refresh vehicle list |

### Vehicle Commands (`POST /vehicle/{vin}/{action}`)

| Area | Actions |
|------|---------|
| Locks | `lock`, `unlock`, `lock_cancel`, `unlock_cancel` |
| Engine | `remote_start`, `remote_stop`, `engine_start_cancel` |
| Horn and lights | `horn_start`, `horn_stop`, `lights_start`, `lights_stop`, `lights_cancel`, `horn_lights_cancel` |
| EV charging | `ev_charge`, `save_ev_charge_settings`, `delete_ev_charge_schedule` |
| Valet mode | `valet_start`, `valet_stop`, `save_valet_settings` |
| Geofence | `geofence_activate`, `geofence_deactivate`, `set_geofence`, `update_geofence`, `delete_geofence`, `save_geofence_settings` |
| Speed fence | `speedfence_activate`, `speedfence_deactivate`, `set_speedfence`, `save_speedfence_settings` |
| Curfew | `curfew_activate`, `curfew_deactivate`, `set_curfew`, `save_curfew_settings` |
| Trips | `triplog_start`, `triplog_stop`, `delete_trip` |
| Destinations | `send_poi`, `save_favorite_poi` |
| Climate presets | `save_climate_presets`, `delete_climate_preset` |
| Roadside assistance | `request_roadside_assistance` |
| Location | `poll`: ask the vehicle for its position and current state |

The answer to a command comes when the vehicle has confirmed it, or after 75 seconds at the latest. Its `status` is `finished`, `error`, `scheduled` (a remote start with a delay) or `timeout`; after a `timeout` the vehicle may still carry it out. Saving or deleting settings is answered with `ok`.

### Vehicle Data (`GET /vehicle/{vin}/{action}`)

`trips`, `valet_status`, `valet_settings`, `geofence_settings`, `speedfence_settings`, `curfew_settings`, `ev_charge_settings`, `recalls`, `warning_lights`, `roadside_assistance`, `favorite_pois`, `model_info`

## Port Configuration

The app listens on port `8080` inside the Home Assistant network, where the integration reaches it at `ws://a06ed963-mysubaru-ws:8080/ws`. The port is not published on the host by default.

To connect from another machine, set a host port in the app's network settings and use `ws://<ha-host>:<host_port>/ws`. **Anyone who can reach the port can unlock and start the car**, so set an `api_token` too, unless the integration connects through that port. Requests from other web sites are always rejected.

## Documentation

- [CHANGELOG.md](CHANGELOG.md): what changed in each version
- [DOCS.md](DOCS.md): development setup and building
- `docs/ARCHITECTURE.md` in the source repository: request bodies, message formats and architecture

## License

[MIT](LICENSE)
