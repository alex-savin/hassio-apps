# MySubaru Websocket App

Home Assistant app that exposes MySubaru vehicle state over a websocket for integration with Home Assistant.

## Features

- Real-time vehicle status via websocket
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
unlocked. So it can be shown as unlocked although it was locked with the key a
moment after parking, however often MySubaru is polled.

Only a location request makes the vehicle send its current state. The app sends
one every `location_poll_interval_seconds`, and one three minutes after the
vehicle was reported as unlocked. A door that is unlocked with the key can still
go unnoticed until the next one. `ReportedAt` in the vehicle data is when the
vehicle sent its state; `timestamp` is only when the app fetched it.

## Endpoints

### Authentication & Configuration

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/healthz` | GET | Liveness check |
| `/ws` | GET | WebSocket vehicle status stream |
| `/auth/config` | POST | Set credentials |
| `/auth/status` | GET | Check auth state |
| `/auth/send_code` | POST | Request verification code |
| `/auth/verify` | POST | Verify code (`?code=123456`) |
| `/auth/refresh_vehicles` | POST | Force refresh vehicle list |

### Vehicle Commands (`POST /vehicle/{vin}/{action}`)

Lock/Unlock, Remote Start/Stop, Horn, Lights, EV Charge, Valet Mode, GeoFence, Speed Fence, Curfew, Trip Log, POI, Climate Presets, Roadside Assistance, and Cancel operations.

### Vehicle Data (`GET /vehicle/{vin}/{action}`)

Trips, Valet Status/Settings, GeoFence/Speed Fence/Curfew Settings, EV Charge Settings, Recalls, Warning Lights, Roadside Assistance Info, Favorite POIs, Model Info.

See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for the complete endpoint reference.

## Port Configuration

The app listens on port `8080` inside the Home Assistant network, where the integration reaches it at `ws://a06ed963-mysubaru-ws:8080/ws`. The port is not published on the host by default.

To connect from another machine, set a host port in the app's network settings and use `ws://<ha-host>:<host_port>/ws`. **Anyone who can reach the port can unlock and start the car**, so set an `api_token` too, unless the integration connects through that port. Requests from other web sites are always rejected.

## Documentation

See [DOCS.md](DOCS.md) for development setup, building, and architecture details.
