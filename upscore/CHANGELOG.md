# Changelog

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
