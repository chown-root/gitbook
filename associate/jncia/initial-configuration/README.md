---
description: >-
  All platforms running Junos OS are shipped with a factory-default
  configuration and uses the root account without a password set.
---

# 4-Initial Configuration

## Root Password

Before activating any changes on the device, a root password has to be set. On the CLI a `set system root-authentication plain-text-password`

![](<../../../.gitbook/assets/image (40).png>)

## System Logging

All factory default configurations include system logging which tracks system events and writes those events to pre-defied logfiles.

![](<../../../.gitbook/assets/image (64).png>)

## Return Device to Factory Default

![root# load factory-default](<../../../.gitbook/assets/image (72).png>)

## Powering on a Device

Once a device running Junos OS is powered on and if power to that system is interrupted, the device automatically powers on when power is restored\
No manual intervention is required for the system to reboot in this situation

## Gracefully Shut Down the Junos OS

All Junos OS devices should be gracefully shutdown to avoid possible corruption leaving the device unable to boot up.\
Use the `request system halt` command followed by other options if required such as when to shutdown, or in x number of minutes or which media the next boot up will use etc

```
root> request system halt ?
Possible completions:
  <[Enter]>            Execute this command
  at                   Time at which to perform the operation
  in                   Number of minutes to delay before operation
  message              Message to display to all users
  power-off            Power-off FRUs before shutting down RE
  |                    Pipe through a command
root> request system halt
```

For routers that have redundnat Routing Engines (RE's), you can halt both simultaneously using the r`equest system halt both-routing-engines` command\
In switches that have multi chassis lag (MLAG), all members can be halt using the `request system halt all-members`

## Initial Configuration

As detailed under the Junos CLI heading -> Basic Configs, this will show how each step is done.

![](<../../../.gitbook/assets/image (93).png>)

### Log in as Root

When configured, the console login displays the hostname of the device, when no hostname has been configured as in the case of a factory-default config, `Amnesiac` is displayed in place of the hostname

![](<../../../.gitbook/assets/image (57).png>)

### Start CLI

![](<../../../.gitbook/assets/image (94).png>)

### Enter Configuration Mode

![](<../../../.gitbook/assets/image (129).png>)

### Set Identification Parameters

![](<../../../.gitbook/assets/image (88).png>)

![](<../../../.gitbook/assets/image (137).png>)

### Set Time Parameters

![](<../../../.gitbook/assets/image (74).png>)

![](<../../../.gitbook/assets/image (12).png>)

### Set Management Access Parameters

![](<../../../.gitbook/assets/image (86).png>)

![](<../../../.gitbook/assets/image (92).png>)

![](<../../../.gitbook/assets/image (120).png>)

![](<../../../.gitbook/assets/image (45).png>)



### Set Management Network Parameters

The example shows how to use the CLI to configure a management interface and a static route for management traffic\
Note that using a default static route for management traffic is highly discouraged. You should be specific as possible.\
You can also use the `no-readvertise` option for the static route which marks the route ineligible for re-advertisement through the routing policy

Note that the static route defined for management traffic or any other traffic is only available when the systems routing protocol process (rpd) is running.\
When Junos devices boot, the routing process is not running, therefore the system has no static or default routes. To enable the device to boot and to ensure that it is reachable over the network if the routing process fails to start properly, you configure a BACKUP router, which is a router or gateway device that is DIRECTLY connected to the local system, that is on the **same subnet**<br>

![](<../../../.gitbook/assets/image (26).png>)

To configure a backup router running IPv4 include the `backup-router` statement

![](<../../../.gitbook/assets/image (141).png>)

In this example, hosts on the 10.0.15.0/24 subnet are reachable through the backup router. If the destination statement is omitted, then ALL hosts are reachable through the backup router.

To eliminate the RISK of installing a default route in the forwarding table, ALWAYS include the destination option specifying an address that is reachable through the backup router

When the routing process (rpd) starts, the address of the backup router is removed from the local forwarding tables. To have the address remain in these tables, configure a STATIC route for the desired destination prefix with the backup router as the next hop and the retain option as as shown in the example below:

![](<../../../.gitbook/assets/image (15).png>)

### Activate Configuration

Once initial configuration has been completed use the `commit` command to apply the changes. You can apply the `-and quit` option to return to Operational command\
\[PLEASE SEE OTHER OPTIONS FOR THE 'COMMIT' COMMAND ABOVE :) ]

## The Rescue Configuration

The rescue configuration file is a "known good" configuration that is used to restore basic connectivity in the event of any configuration problems. This file should at least have the minimum elements necessary to restore network connectivity. It should also have a 'root' password configured.

* Use the `>request system configuration rescue save` command to save the active config
* Use the `>request system configuration rescue delete` to manually delete the rescue configuration.
* Use the `#rollback rescue` configuration mode command to load the rescue configuration
* Use the `commit` to activate

![](<../../../.gitbook/assets/image (50).png>)





