# Emporia Vue Websocket App

Home Assistant app (formerly called add-on) that logs in to Emporia's cloud and provides the energy data of your Emporia Vue monitors, and the control of your smart outlets and EV chargers, to the [Emporia Vue integration](https://github.com/alex-savin/hassio-integration-emporia-vue). It runs on amd64 and aarch64.

## Installation

1. Add the repository to Home Assistant:

   [![Add the repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Falex-savin%2Fhassio-apps)

   Or open the app store in the settings, click the three dots (⋮) → **Repositories**, and add `https://github.com/alex-savin/hassio-apps`.
2. Install **Emporia Vue Websocket** and start it.
3. Install the [Emporia Vue integration](https://github.com/alex-savin/hassio-integration-emporia-vue), and enter your Emporia account there. The app itself needs no configuration.

The app stores the credentials, so it logs in by itself after a restart.

Turn on **Watchdog** on the app's page to have Home Assistant restart the app if it crashes, stops responding, or gets stuck. It is not restarted because Emporia is unavailable or rejects the login.

## Features

- Usage of every device and circuit of the account via websocket, pushed to all clients after each poll
- Energy used since midnight, so that clients count energy correctly whatever the poll interval is
- Switching of smart outlets and EV chargers. A command is only confirmed once Emporia has confirmed it, and the new state is pushed right away
- Optional API token
- Watchdog support

## Configuration

| Option | Description | Default |
|--------|-------------|---------|
| `log_level` | Log verbosity (`debug`, `info`, `warn`, `error`) | `info` |
| `poll_interval_seconds` | How often to fetch the data from Emporia. It is also fetched right after an outlet or EV charger is switched | `60` |
| `api_token` | If set, clients must send `Authorization: Bearer <token>`. Enter the same token in the integration, which needs version 1.1.0 or newer | - |

The Emporia account is not an option of the app: the integration sends it during its setup. The app stores it, with its password, in `/data/user_credentials.yaml`, and the login session in `/data/credentials.yaml`. Backups of the app contain both files.

The app uses one Emporia account at a time. If a client logs in with another one, the app switches to it for all clients.

## Port Configuration

The app listens on port `8080` inside the Home Assistant network, where the integration reaches it at `ws://a06ed963-emporia-vue-ws:8080/ws`. The port is not published on the host by default, and the integration doesn't need it if it runs on the same Home Assistant.

To connect from another machine, set a host port in the app's network settings, and use `ws://<ha-host>:<host_port>/ws`. Set an `api_token` too, and only do this in a network that you trust: the connection is not encrypted, and clients send the Emporia password over it. Requests from other web sites are always rejected.

## Endpoints

| Endpoint | Description |
|----------|-------------|
| `/ws` | WebSocket: usage, devices and commands. Needs the token if `api_token` is set |
| `/healthz` | Liveness check: `ok`, or 503 if polling is stuck. Used by the watchdog |
| `/auth/status` | Whether the app is logged in to Emporia, as JSON |
| `/metrics` | Number of connections and messages, as plain text |

To use the websocket without the integration, connect to `/ws` and log in with your Emporia account:

```json
{"type": "authenticate", "username": "your-emporia-email", "password": "your-emporia-password"}
```

The app replies with `auth_ok`, and then sends a `snapshot` with the devices and their usage after each poll. All messages are described in [DOCS.md](DOCS.md).

## Documentation

- [CHANGELOG.md](CHANGELOG.md): what changed in each version
- [DOCS.md](DOCS.md): the websocket messages
- `docs/ARCHITECTURE.md` in the source repository: how the app works

## Building

Run these in the source repository. The build uses Docker:

```bash
# Only the binary
./build.sh

# The container image
BUILD_IMAGE=1 TARGETARCH=amd64 ./build.sh
```

## Support

[Open an issue](https://github.com/alex-savin/hassio-apps/issues) if something doesn't work. To get a more detailed log, set `log_level` to `debug`, and remove personal data from the log before you post it.

## License

[MIT](LICENSE)
