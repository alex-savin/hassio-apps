# Xiaomi Home Websocket App

Home Assistant app (formerly called add-on) that logs in to the Xiaomi Home cloud and provides the state, the live map and the control of your robot vacuums to the [Xiaomi Home Websocket integration](https://github.com/alex-savin/hassio-integration-xiaomi). It runs on amd64 and aarch64.

## Installation

1. Add the repository to Home Assistant:

   [![Add the repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Falex-savin%2Fhassio-apps)

   Or open the app store in the settings, click the three dots (⋮) → **Repositories**, and add `https://github.com/alex-savin/hassio-apps`.
2. Install **Xiaomi Home Websocket** and start it.
3. Install the [Xiaomi Home Websocket integration](https://github.com/alex-savin/hassio-integration-xiaomi), and enter your Mi account there. The app itself needs no configuration.

The app stores the credentials, so it logs in by itself after a restart. If Xiaomi rejects them or asks for a verification code, the app stops polling and Home Assistant asks you to log in again (needs integration version 1.4.0 or newer).

Turn on **Watchdog** on the app's page to have Home Assistant restart the app if it crashes, stops responding, or gets stuck. It is not restarted because the Xiaomi cloud is unavailable or rejects the login.

## Features

- State of every robot vacuum of the account via websocket: activity, battery, fan speed and rooms
- Live map while cleaning, as a PNG image with the names of the rooms, and as shapes for the integration's map card
- When each room was last cleaned
- Commands: start, stop, pause, return to the dock, locate, fan speed, and cleaning of single rooms
- Verification by email or phone, needed only once per device ID
- Watchdog support

Other devices of the account are ignored.

## Configuration

| Option | Description | Default |
|--------|-------------|---------|
| `log_level` | Log verbosity (`debug`, `info`, `warn`, `error`) | `info` |
| `poll_interval_seconds` | How often to fetch the state of the vacuums. It is also fetched a few seconds after each command | `300` (5 min) |
| `map_poll_interval_seconds` | How often to update the state and the live map while a vacuum is cleaning (at least 2). `0` turns this off, so that only `poll_interval_seconds` applies, and the app doesn't notice which rooms were cleaned | `5` |
| `api_token` | If set, clients must send `Authorization: Bearer <token>`. Enter the same token in the integration, which needs version 1.4.0 or newer | - |

Very short intervals can make Xiaomi limit your requests.

The Mi account is not an option of the app: the integration sends it during its setup. The app stores it, with its password, in `/data/credentials.json`, and the login session in `/data/session.json`. Backups of the app contain both files.

When the rooms were last cleaned is kept in `/data/rooms.json`. A room counts as cleaned if the robot has covered at least half of the floor that it can reach. If you chose rooms, only those count.

## Port Configuration

The app listens on port `8080` inside the Home Assistant network, where the integration reaches it at `ws://a06ed963-xiaomi-ws:8080/ws`.

The port is also published on the host by default. **Anyone who can reach it can control the vacuums and see their maps.** If nothing outside of Home Assistant uses it, clear the port in the app's network settings; the integration doesn't need it. Otherwise set an `api_token`. Requests from other web sites are always rejected.

To connect from another machine, use `ws://<ha-host>:<host_port>/ws`.

## Endpoints

### Status and Login

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/healthz` | GET | Liveness check: `ok`, or 503 if polling is stuck. Used by the watchdog, and needs no token |
| `/ws` | GET | WebSocket stream: state of the vacuums, `auth_status`, `command_status` and `map_frame` |
| `/auth/status` | GET | Check auth state |
| `/auth/config` | POST | Set credentials. Answers 422 if Xiaomi rejects them, or 502 if it can't be reached |
| `/auth/send_code` | POST | Request verification code |
| `/auth/verify` | POST | Verify code (`?code=123456`) |
| `/auth/refresh_devices` | POST | Fetch the list of vacuums again |

### Vacuum Commands (`POST /device/{did}/{action}`)

`{did}` is the Xiaomi device ID, which the websocket sends with each vacuum.

| Action | Body | Description |
|--------|------|-------------|
| `start`, `stop`, `pause`, `dock`, `locate` | - | Control the vacuum |
| `set_fan_speed` | `{"level": 102}` | Set the fan power, as a number of the vacuum's own scale |
| `clean_rooms` | `{"segments": [16, 17], "repeat": 2}` | Clean single rooms. `repeat` is optional |
| `poll` | - | Fetch the state now |
| `refresh_map` | - | Download the map now |
| `rpc` | `{"method": "get_status", "params": []}` | Send a raw command to the vacuum |

### Vacuum Data (`GET /device/{did}/{action}`)

`status` (the vacuum's own status data), `rooms` (segment IDs, names, and when each room was last cleaned), `map.png` (the latest map), `map.json` (the same map as shapes)

## Documentation

- [CHANGELOG.md](CHANGELOG.md): what changed in each version
- [DOCS.md](DOCS.md): development setup and building
- `docs/ARCHITECTURE.md` in the source repository: request bodies, message formats and architecture

## License

[MIT](LICENSE)
