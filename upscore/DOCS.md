# UPS Core

This app runs a UPS Core node on the Home Assistant host. The node is a full
member of a UPS Core cluster: it sees every UPS of the cluster and every
event, serves the same console and API as every other node, and lets the
cluster's rules shut this Home Assistant down, in order, with the other
hosts.

## Joining a cluster

Two ways, as on any node:

- **In the app's options:** the cluster's name and secret (the same on every
  member), and seeds if mDNS does not reach the others. They are put in
  force each time the app starts.
- **In the console** (Open Web UI, then Cluster): leave the cluster's name
  empty in the options, and join from the Cluster page as on any node.

Open Web UI shows the console inside Home Assistant (its ingress), with no
sign-in of its own: Home Assistant has signed you in, as an admin. To reach
the node from elsewhere (its address and port 8551, or the UPS Core
integration's own sign-in), claim it first: the log says its setup token,
and the console asks for it with the admin's user and password. Changes the
whole cluster shares (rules, API tokens) go to the cluster's leader, which
does not take Home Assistant's word: make them signed in, or on another
node.

## Options

| Option | What |
|---|---|
| Log level | error, warn, info or debug |
| Console and API port | the node's console and API (HTTP), 8551; Open Web UI reaches the console there, so keep it unless 8551 is taken |
| Read-only | never write to a UPS on this host (on by default) |
| Cluster name, Cluster secret | the cluster to join; empty: the console's settings |
| Seeds | addresses to find the cluster through (`192.0.2.10` or `192.0.2.10:7950`) |
| Advertised address | this host's LAN address for the others; empty: found |
| Gossip port, Peer port | the cluster's ports; empty: as they are (7950, 7951 at first) |

A wrong option stops the app; its log names the option and what it must
be, never the value.

## Home Assistant

The app tells Home Assistant where the node is (the Supervisor's
discovery), so the UPS Core integration offers itself. Every UPS of the
cluster can also reach Home Assistant through MQTT (the console's Settings,
MQTT).

## Shutting Home Assistant down

A rule's "shut this host down", run on this node, or "shut a host down"
naming it, asks the Supervisor to shut the Home Assistant host down. The
app's log and the audit say so.

## Limits in this version

- **No UPS on the Home Assistant host yet.** A UPS plugged in there is not
  mapped into the app; the node is a member that holds no UPS. The
  cluster's UPSes are all there.
- **No kill-power at the very end of this host's shutdown:** a container
  has no hook there. A rule arms the UPS's kill-power before (its
  `arm_kill_power` step) if it is needed.
- **No ipmitool in the image:** this node never wakes a host through its
  BMC nor reads its power, and it leads the cluster only when it is alone
  (the leader reads the hosts no UPS feeds).
- **Schedules in UTC:** the image has no time zones.
