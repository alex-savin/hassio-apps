# Alex Savin Home Assistant App Repository

A collection of Home Assistant apps for various integrations and services. Apps were called add-ons before Home Assistant 2026.2.

## Apps

| App | Description | Architectures |
|--------|-------------|---------------|
| [Emporia Vue Websocket](emporia-ws/) | Exposes Emporia Vue energy monitor data over websocket for Home Assistant integration | amd64, aarch64 |
| [Gmail Parcels](gmail-parcels/) | Track parcels from Gmail emails using AI | amd64 |
| [MySubaru Websocket](mysubaru-ws/) | Logs in to MySubaru, and provides vehicle state and remote control to the [MySubaru integration](https://github.com/alex-savin/hassio-integration-mysubaru) | amd64, aarch64 |
| [RTL-SDR AMR Receiver](rtlamr-ws/) | RTL-SDR Automatic Meter Reading Bridge | amd64, aarch64 |
| [UPS Monitor](ups-monitor/) | Expose UPS statuses via go-ups for Home Assistant | amd64, aarch64 |
| [UPS Core](upscore/) | A UPS Core cluster member on the Home Assistant host, which can shut Home Assistant down in order with the other hosts | amd64, aarch64 |
| [Xiaomi Home Websocket](xiaomi-ws/) | Exposes Xiaomi Home (MIoT) robot-vacuum state and live maps over websocket for Home Assistant integration | amd64, aarch64 |

## Installation

1. Add this repository to Home Assistant:

   [![Add the repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Falex-savin%2Fhassio-apps)

   Or open the app store in the settings, click **⋮ → Repositories**, and add `https://github.com/alex-savin/hassio-apps`.
2. Find and install the desired app from the list
3. Configure the app options and start it

## Documentation

Each app has its own documentation:

- [Emporia Vue Websocket Docs](emporia-ws/DOCS.md)
- [Gmail Parcels Docs](gmail-parcels/DOCS.md)
- [MySubaru Websocket Docs](mysubaru-ws/DOCS.md)
- [RTL-SDR AMR Receiver Docs](rtlamr-ws/DOCS.md)
- [UPS Monitor Docs](ups-monitor/DOCS.md)
- [UPS Core Docs](upscore/DOCS.md)
- [Xiaomi Home Websocket Docs](xiaomi-ws/DOCS.md)

## Notes

- The other apps listen on port 8080. Emporia Vue Websocket and MySubaru Websocket don't publish it on the host by default, because their integrations reach it inside Home Assistant's network; the host port is user-configurable
- They use `init: false` so s6 `/init` remains PID 1 and avoids `s6-overlay-suexec` errors
- UPS Core uses the host's network (its cluster's gossip, peer links and mDNS) and serves its console on port 8551, which Open Web UI shows inside Home Assistant (ingress); it has no s6, so Docker's init runs it

## Support

For issues or feature requests, please open an issue on the [GitHub repository](https://github.com/alex-savin/hassio-apps).
