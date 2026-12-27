# RTLAMR WebSocket Add-on

This add-on reads utility meters (water, gas, electric) using an RTL-SDR dongle and broadcasts readings over WebSocket for integration with Home Assistant.

## How it Works

The add-on uses three components working together:

1. **rtl_tcp** - Provides network access to your RTL-SDR dongle
2. **rtlamr** - Decodes AMR (Automatic Meter Reading) radio signals
3. **rtlamr-ws** - Broadcasts decoded readings via WebSocket

## Requirements

- RTL-SDR USB dongle (RTL2832U-based)
- Utility meters using AMR technology
- Home Assistant OS or Supervised installation

## Configuration

### General Settings

| Option | Default | Description |
|--------|---------|-------------|
| `sleep_for` | `60` | Seconds between reading cycles |
| `verbosity` | `info` | Log level: `debug`, `info`, `warn`, `error` |
| `device_id` | `"0"` | RTL-SDR device index |
| `rtltcp_host` | `""` | External rtl_tcp server (optional) |
| `watchdog_timeout` | `1800` | Seconds without a message from the meters after which the receiver is restarted; `0` turns this off |

### Watchdog

The app restarts rtl_tcp and rtlamr by itself when one of them stops, or when no
message from the meters arrives for `watchdog_timeout` seconds.

Turn on **Watchdog** on the app's **Info** page as well. Home Assistant then
restarts the whole app when it stops, or when for about five minutes it does not
answer or cannot get the receiver to run.

### Custom Parameters

| Option | Description |
|--------|-------------|
| `rtltcp` | Additional rtl_tcp command-line arguments |
| `rtlamr` | Additional rtlamr command-line arguments |

### Meter Configuration

Each meter requires:

| Option | Required | Description |
|--------|----------|-------------|
| `id` | Yes | Meter ID number |
| `protocol` | Yes | Protocol type (see below) |
| `name` | Yes | Friendly name |
| `format` | No | Reading format (e.g., `"######.###"`) |
| `unit_of_measurement` | No | Unit: `gal`, `kWh`, `CCF`, etc. |
| `device_class` | No | HA class: `water`, `energy`, `gas` |
| `state_class` | No | HA state: `total_increasing` |
| `expire_after` | No | Seconds without a reading after which the sensor becomes unavailable |
| `force_update` | No | Record every reading, even when the value has not changed |

### Supported Protocols

| Protocol | Description |
|----------|-------------|
| `idm` | Interval Data Message |
| `netidm` | Network IDM |
| `r900` | Badger Orion (water meters) |
| `r900bcd` | R900 with BCD encoding |
| `scm` | Standard Consumption Message |
| `scm+` | Enhanced SCM |

## Example Configuration

```yaml
general:
  sleep_for: 60
  verbosity: info
  device_id: "0"

meters:
  - id: 12345678
    protocol: r900
    name: water
    format: "######.###"
    unit_of_measurement: "gal"
    device_class: water
    state_class: total_increasing
```

## Finding Your Meter ID

To discover meters in range, check the add-on logs after starting. The rtlamr tool will output all detected meters. Look for your meter's ID (usually printed on the meter itself) and note the protocol type.

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `/ws` | WebSocket for real-time readings |
| `/health` | The service runs (returns 200 OK) |
| `/healthz` | The receiver runs (returns 200 OK, or 503 while it is down) |
| `/status` | Service status information |

## WebSocket Messages

Readings are broadcast as JSON:

```json
{
  "meter_id": "12345678",
  "reading": "1234.567",
  "last_seen": "2026-01-12T10:30:00Z",
  "attributes": {
    "meter_name": "water",
    "protocol": "r900",
    "unit_of_measurement": "gal",
    "device_class": "water",
    "state_class": "total_increasing"
  }
}
```

## Troubleshooting

### No Readings
- Verify RTL-SDR is connected and visible in Hardware settings
- Check meter ID and protocol are correct
- Ensure you're within range of the meter (100-500m typical)
- Try a fixed gain: `custom_parameters.rtlamr: "-gainbyindex=28"` (the highest of the 29 steps of most dongles, which count from 0). Without a gain option the gain is automatic

### USB Device Not Found
- Go to **Settings** → **System** → **Hardware**
- Verify the RTL-SDR device is listed
- Restart the add-on after plugging in the device

### Permission Issues
The add-on requires USB, UART, and udev access which are configured automatically.

## Support

- [Documentation](https://github.com/alex-savin/hassio-app-rtlamr-ws/tree/main/docs)
- [Report Issues](https://github.com/alex-savin/hassio-app-rtlamr-ws/issues)
- [Discussions](https://github.com/alex-savin/hassio-app-rtlamr-ws/discussions)
