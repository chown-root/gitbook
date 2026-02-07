---
description: >-
  Interfaces are primarily used to connect  a device to a network, however some
  interfaces are used to provide a service or a specific function for the system
  on which it operates.
---

# Interfaces

* **Management Interfaces**
  * Management Interfaces are used to connect the device to the management network. The actual designation for this interface is platform specific
  * Examples **`fx0`** and **`me0`**
* **Internal Interfaces**
  * Internal interfaces are used tio connect the control and forwarding planes. The actual designation for these interfaces are platform-specific
  * Examples **`fxp1`** and **`em0`**
* **Network Interfaces**
  * Network interfaces are used to provide media specific network connectivity
  * Examples Ethernet, OTN, ATM, E3 etc. (These will be covered later)
* **Services Interfaces**
  * Services interfaces are used to provide one or more user configurable services such as encryption, tunnelling and link services. These can be provided through a Physical Interface Card (PIC) or through software.
  * Services provided through a PIC do not have ports or media associated with them, but have a 2 letter interface type designations as as shown in the list
    * `es`:  Encryption interface
    * `gr`:  Generic route encapsulation tunnel interface
    * `ip`:  IP-over-IP encapsulation tunnel interface
    * `ls`:  Link Service interface
    * `ml`: Multilink interface
    * `mo`:  Passive monitoring interface
    * `mt`:  Multicast tunnel interface
    * `sp`:  Adaptive services interface
    * `vt`:  Virtual loopback tunnel interface
* **Loopback Interfaces**
  * These interfaces provide a constant and reliable hardware-independent interface. They use the `lo0` designation. Use the `lo0` interface together with routing protocols to facilitate routing in a redundant environment that is independent of the physical links within that environment.
  * You can configure a single logical unit for the `lo0` interface for each routing instance. Each logical unit associated with a given routing instance can, however,  have multiple configured IP addresses

## Interface Naming

The Junos OS uses a standard naming convention. Interfaces have names based on the interface media type, the system slot number in which the interface card is installed.\
The CLI always refers to line cards as FPC (Flexible PIC Concentrators), however depending on the platform the names of these physical components will vary.\
There is also the PIM (Physical Interface Model - found in J Series - adaptor card for I/F's - T1, ADSL, Ethernet......)

As mentioned, the interfaces are named according to:

* Interface Media Type (ge, so, at, etc)
* Line Card (FPC) slot number: --r--
* Interface card (PIC) slot number (Physical Interface Card)
* Port number

![](<../../../.gitbook/assets/image (55).png>)

![](<../../../.gitbook/assets/image (19).png>)

ge = gigabit ethernet\
xe = 10 gig ethernet\
et = either 25/40 or 100 depending on models

![](<../../../.gitbook/assets/image (59).png>)

### Other Interface Name Designations

Other interfaces do not adhere to the naming configuration as listed above. These are:

* `lo0` for loopback 0
* `ae` for aggregated Ethernet
* `as` for aggregated SONET (not that we will ever use it as it applies only to N/America
* `vlan` for VLAN interface
* `irb` Integrated Routing and Bridging Interface

The Junos OS also creates a number of internal interfaces and are not configurable

* `gre`
* `mtun`
* `ipip`
* `tap` etc etc

### Logical Units

Logical units are, (as in Cisco) called sub-interfaces and a logical unit is ALWAYS required in Junos OS

Point-to-Point Protocol (PPP) and Cisco HDLC (High-Level Data Link Control) support only ONE logical Interface

![](<../../../.gitbook/assets/image (143).png>)

### Logical Unit Number vs Circuit Identifier

The circuit identifier identifies the logical tunnel or circuit, whereas the unit identifies the logical partition of a physical interface.

![](<../../../.gitbook/assets/image (14).png>)

Although NOT required, its also BEST practise to use the same number for the logical unit and circuit identifier. Easier to troubleshoot when there are lots of logical circuits

### Multiple Addresses

Junos can have more than one address per logical interface (sub-interface). Issuing a second IP does not overwrite the previous address, but adds a new one.\
The CLI rename command can fix this

![](<../../../.gitbook/assets/image (83).png>)

{% hint style="danger" %}
Remember, with Cisco the Interior Gateway Protocol (IGP) forms adjacencies over all subnets over the PRIMARY address on an interface, whereby with Junos OS it forms IGP adjacencies over all subnets with all IP addresses configured on the interfaces. Junos does not overwrite an IP address on a logical unit, but rather adds the additional IP address onto the logical unit!!
{% endhint %}

### Interface Properties

There are 2 types of Interface properties

* Physical Properties - These are the properties configured directly under the **`physical interface`** name
* Logical Properties - These are configured under the '**`unit-number`**'
  * inet
  * inet6
  * iso
  * mpls
  * bridge

The inets above, iso and mpls are mutually interchangeable BUT bridge has to be its OWN interface

![](<../../../.gitbook/assets/image (140).png>)

![](<../../../.gitbook/assets/image (61).png>)

![](<../../../.gitbook/assets/image (144).png>)

The **`preferred`** option is used when you have multiple IP addresses belonging to the same subnet on the same interface.\
This enables you to select an interface which will be used as the **SOURCE** address for packets _**sent by the local system**_ to hosts on the **directly connected subnet**. \
By default, the numerically **LOWER** address is chosen

The primary address on an interface is the interface that packets go out from when you do a ping for example. For the ge-0/0/2 interface the primary address is 10.1.1.1/24 because it has the lowest numerically configured IP on that interface. With the loopback interfaces 100.1/32 is the lowest but the 200.1/32 has been specifically nominated as the primary\
&#xNAN;**`user@router> show interfaces ge-0/0/2.0 | find addresses`**

### **Tracking Interface State**

To quickly verify the state of an interface use the\
&#xNAN;**`user@router> show interface terse`**\
**`user@router> show interface ge-0/0/2 terse`**

{% tabs %}
{% tab title="Global Terse" %}
```
root# run show interfaces terse
Interface               Admin Link Proto    Local                 Remote
ge-0/0/0                up    up
ge-0/0/0.0              up    up   inet     10.1.1.1/24
gr-0/0/0                up    up
ip-0/0/0                up    up
lsq-0/0/0               up    up
lt-0/0/0                up    up
mt-0/0/0                up    up
sp-0/0/0                up    up
sp-0/0/0.0              up    up   inet
                                   inet6
sp-0/0/0.16383          up    up   inet     10.0.0.1            --> 10.0.0.16
                                            10.0.0.6            --> 0/0
                                            128.0.0.1           --> 128.0.1.16
                                            128.0.0.6           --> 0/0
ge-0/0/1                up    up
ge-0/0/2                up    up
ge-0/0/2.0              up    up   inet     172.19.102.1/24
                                            172.19.102.2/24
                                   inet6    3001::1/64
                                            fe80::5200:ff:fe02:2/64
ge-0/0/3                up    up
ge-0/0/4                up    up

```
{% endtab %}

{% tab title="Interface Terse" %}
```
[edit interfaces]
root# run show interfaces ge-0/0/2 terse
Interface               Admin Link Proto    Local                 Remote
ge-0/0/2                up    up
ge-0/0/2.0              up    up   inet     172.19.102.1/24
                                            172.19.102.2/24
                                   inet6    3001::1/64
                                            fe80::5200:ff:fe02:2/64

[edit interfaces]
```
{% endtab %}
{% endtabs %}

![](<../../../.gitbook/assets/image (42).png>)

![](<../../../.gitbook/assets/image (5).png>)

## LAB SECTION - CLI

![](<../../../.gitbook/assets/image (62).png>)

![](<../../../.gitbook/assets/image (138).png>)

![](<../../../.gitbook/assets/image (114).png>)

### LAB1a: Loading a Factory Default Config + Initial Config

1. Load factory default
2. Set Hostname and time

### LAB2a: Rescue Configuration

In this lab, you save, display, load and delete a rescue configuration using the Junos CLI

1. f
2. Return to config mode and delete the `[edit system services]` hierarchy level and activate using `commit`

### LAB3a: Configure Interfaces and Verifying Operational State

Refer to the LAB diagram for IP's, VLANs etc

1. Use logical unit 0 on all specified interfaces except ge-0/0/4 which is to be in VLAN 300 tied to VLAN-ID 300. After commitingm return to operational mode

{% tabs %}
{% tab title="LAB1:Factory Default" %}
```
[edit]
root# load factory-default
warning: activating factory configuration
root# set system root-authentication plain-text-password
New password:
Retype new password:

[edit]
root# commit
commit complete
```
{% endtab %}

{% tab title="LAB1:Name & Time" %}
```
root@% cli
root> configure
Entering configuration mode
[edit]
root# set system host-name vSRX-1

[edit]
root# set system time-zone ?
Possible completions:
  <time-zone>          Time zone name or POSIX-compliant time zone string
  Africa/Abidjan
  Africa/Accra
  
[edit]
root# set system time-zone Africa/Johannesburg
[edit]
root# run set date ?
Possible completions:
  <time>               New date and time (YYYYMMDDhhmm.ss)
  ntp                  Set system date and time using Network Time Protocol servers


[edit]
root# run set date 202008201121.00
Thu Aug 20 11:21:00 UTC 2020

[edit]
root# commit
```
{% endtab %}

{% tab title="LAB 2:Rescue" %}
```
root@vSRX-1# run request system configuration rescue save

[edit]
root@vSRX-1#

root@vSRX-1# run file show /config/rescue.conf.gz
## Last changed: 2020-08-20 11:21:14 UTC
version 12.1X47-D15.4;
system {
    host-name vSRX-1;
    time-zone Africa/Johannesburg;
    root-authentication {
        encrypted-password "$1$rSZhCv96$nKyeCbp.wCDaNQQdEq.3x1";
    }
    services {
        ssh;
        web-management {
            http {
                interface ge-0/0/0.0;
            
        
  <........snipped .................>
  
  root@vSRX-1# delete system services

[edit]
root@vSRX-1# commit
commit complete

[edit]
root@vSRX-1#

[edit]
root@vSRX-1# show system services

[edit]
root@vSRX-1# rollback rescue
load complete

[edit]
root@vSRX-1# show system services
ssh;
web-management {
    http {
        interface ge-0/0/0.0;
    }
}

[edit]
root@vSRX-1#commit

[edit]
root@vSRX-1# run request system configuration rescue delete

```
{% endtab %}

{% tab title="LAB3: Interface Config" %}
```
[edit]
root@vSRX-1# set system host-name R1

[edit]
root@vSRX-1# set interfaces lo0 unit 0 family inet address 192.168.1.1/32

[edit]
root@R1# set interfaces fxp0 unit 0 family inet address 172.25.11.1/24
  
 [edit]
root@R1# set interfaces ge-0/0/2 unit 0 family inet address 172.20.77.1/30

[edit]
root@R1# set interfaces ge-0/0/3 unit 0 family inet address 172.20.66.1/30

[edit]
root@R1# set interfaces ge-0/0/4 vlan-tagging

[edit]
root@R1# set interfaces ge-0/0/4.300 vlan-id 300 family inet address 172.18.1.2/30

```
{% endtab %}
{% endtabs %}



## LAB SECTION - JWEB

![](<../../../.gitbook/assets/image (16).png>)

### LAB1b: Loading a Factory Default Config + Initial Config

![](<../../../.gitbook/assets/image (103).png>)

### LAB2b: Rescue Configuration

![](<../../../.gitbook/assets/image (39).png>)

* Navigate to **Administration >Devices >Config Management >Rescue**
  * Click Set rescue configuration
  * Click OK
* View contents of recently saved rescue configuration
  * Click View Rescue configuration
* Navigate to **Administration >Tools >CLI Editor**
  * Highlight the syslog stanza and delete it
  * Commit changes
  * Navigate to Administrator > Tools > CLI. Verify that the stanza us no longer there

Switch to the CLI, enter configuration, load rescue configuration, `rollback rescue` commit and quit

![](<../../../.gitbook/assets/image (47).png>)

### LAB3b: Configure Interfaces and Verifying Operational State

![](<../../../.gitbook/assets/image (34).png>)

![](../../../.gitbook/assets/image.png)

![](<../../../.gitbook/assets/image (104).png>)

![](<../../../.gitbook/assets/image (53).png>)

