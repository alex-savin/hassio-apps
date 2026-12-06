# Changelog

## 0.17.4

- A UPS plugged in is seen within a few tenths of a second, not a second
  late.

## 0.17.3

- Load and power for an APC Back-UPS RS, which keeps them where UPS Core did
  not look; its learned runtime can now be taught by a deep self-test.

## 0.17.2

- The web UI opens from the sidebar when Home Assistant is reached through
  a CDN and a reverse proxy (it was refused: too many header lines).

## 0.17.1

- The console's State flags show "No battery" for a UPS that reports none.

## 0.17.0

- The learned runtime counts down during an outage even when the UPS's
  charge reading stays high, as it does with LiFePO4 batteries.
- "New battery fitted…" on a UPS's Battery card: the new battery's wear
  and learned runtime start again.
- A UPS that reports no battery is judged "replace"; APC's 0xFFFF delay
  reads as none counting; padded serials no longer end the UPS's ID in
  dashes (such a UPS gets a new ID once).

## 0.16.0

- A runtime of its own for each UPS, learned from its battery's last deep
  discharge (a deep self-test, or an outage that ran it low): the UPS's
  own estimate assumes a new battery. Rules use the lower of the two; the
  console, MQTT and the integration (0.5.0) show it.
- The console shows each battery's verdict: a chip on the UPS's card, a
  Battery card on its page, and the overview says which battery needs
  watching or replacing, and why.

## 0.15.0

- Each UPS's battery gets a verdict, good, watch or replace, from its
  replace flag, its last self-test and the wear measured over outages;
  in the console's data, MQTT and the integration (0.4.0).

## 0.14.2

- The console here can run self-tests and the beeper, and show history,
  for the UPSes of the other members too (they need UPS Core 0.14.2).

## 0.14.1

- A node renamed (its name in the console's settings, or its host's name)
  is known by the new name across the cluster at once, without a restart.

## 0.14.0

- UPS Core 0.14.0 (Debian packages, armv7 builds): nothing changes in the
  app.

## 0.13.5

- Open Web UI opens the console inside Home Assistant (ingress), signed in
  as you are there; it can also sit in the sidebar.
- The options show their names and descriptions.
- A device the app may not open is mentioned once in the log, not every
  30 seconds.

## 0.13.4

- For aarch64 too: a Raspberry Pi, Home Assistant Green or Yellow.

## 0.13.3

The first published version (UPS Core 0.13.3).

- Each UPS is named by its brand and model ("CyberPower", "Back-UPS XS
  1500G", without APC's firmware), in the console and to Home Assistant.
- The console's Cluster page draws each node as a server and each UPS as
  a UPS under it.
- More UPS models read right: APC Back-UPS status, Eaton, MGE, Phoenixtec
  and Vertiv line values, the APC Smart-UPS "5G", openUPS and Powercom.

## 0.12.2

- The first version: a UPS Core node on the Home Assistant host, a full
  member of a cluster (its options, or the console's Cluster page), that
  tells Home Assistant where it is and shuts the host down through the
  Supervisor when a rule says so.
