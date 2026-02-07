---
description: >-
  Use NTP to synchronise clocking on all devices for correlated timestamps on
  log files etc for troubleshooting etc.
---

# NTP Clock Synchronisation

## NTP

The Junos OS supports the following modes of NTP operation

* client
* server
* symmetric modes

Junos also supports NTP broadcast and authentication. Authentication should be used to ensure an attacker cannot compromise synchronisation on a system

![](<../../../.gitbook/assets/image (111).png>)

NTP is based on a series of timing hierarchies with Stratum 1 (atomic) timing source at the very top. While accuracy is important - no need to synchronise to a Stratum 1&#x20;

Machines can synchronise if their times are relatively close. If the time difference is more than 128 milliseconds, the clocks are slowly stepped into synchronisation. BUT if more than 1000 seconds (approx 16.6 minutes) then they WONT synchronise.

![](<../../../.gitbook/assets/image (107).png>)

A boot server is used to initially set the system clock close enough to later synchronise to the configured time server. Issue the `set date ntp <address>` as a substitute for a boot server

### Monitoring NTP Clock Synchronisation

`show ntp associations`\
`show ntp status`

![](<../../../.gitbook/assets/image (128).png>)

![](<../../../.gitbook/assets/image (56).png>)

## Archiving Config Files

In case of failure, its best to save the config files to a FTP or SCP server. To do this automatically configure the  **`[edit system archival]`** hierarchy level.

![](<../../../.gitbook/assets/image (78).png>)

Backups occur at regular intervals with the use of the transfer-interval statement. The frequency at which the file transfer occurs can be from **15 to 2880 minutes**, and you can define this frequency. Alternatively, the configuration file can be transferred every time a new configuration becomes active with the use of the **`transfer-on-commit`** statement.

### How it Works

![](<../../../.gitbook/assets/image (22).png>)







