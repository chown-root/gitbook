# Basic Configs

## Base System Settings

### **Root (administrator) Password**

{% tabs %}
{% tab title="Root Passwd" %}
```
root@juniper1# set system root-authentication plain-text-password
```
{% endtab %}

{% tab title="Security" %}
```
Allow root access only from the console port
---------------------------------------------
root@juniper1# set system services ssh root-login deny
```
{% endtab %}
{% endtabs %}

### **Loopback Interfaces**

* The loopback interface must **ALWAYS** be configured with a /32 network address
* Only 'unit 0' is permitted as the master loopback interface. If you want to add more IP's to this, you must configure at least **ONE as 'preferred'.** The rest will be configured without the preferred option
* Depending on the network, you might also need an _**ISO address**_ for the IS-IS routing protocol



* On the **lo0.0** interface - its useful to have the IP address **127.0.0.1** configured as the certain processes such as **NTP and MPLS** ping use this default host address :white\_check\_mark:&#x20;
* The 127.0.0.1 is a _**Martian Address**_ (an address invalid for routing), so it's never advertised by the device

```
root@R2# set interfaces lo0 unit 0 family inet address 192.26.0.110/32 preferred  

root@R2# set interfaces lo0 unit 0 family inet address 192.168.1.1/32
root@R2# set interfaces lo0 unit 0 family inet address 192.168.2.1/32

root@R2# set interfaces lo0 unit 0 family inet address 49.0026.0000.0000.0110.00

root@R2# set interfaces lo0.0 unit 0 family inet address 127.0.0.1/32
```

### **Management Interface**

* OOB management interfaces **(a dedicated  management port)** provides complete physical separation from network traffic. This also limits access to the device and thereby the potential for problems. Some businesses prefer to use in-band management (ie having management traffic with network traffic) by using a network interface instead
* The dedicated ports have different names depending what device you are configuring

![](<../../../.gitbook/assets/image (41).png>)

### **Management over a Network Interface**

* The following example is how to configure a management interface on an **SRX** or **J Series** device **in flow-based mode.**
* When using these platform&#x73;**,** you have to assign the interface to a **zone** before it can carry traffic. The zones provide a virtual separation of traffic and acts as a **'policy enforcement point'.**

#### How to set up management on a DEDICATED NETWORK Interface

Please be aware, this is not the dedicated management ports as above, but rather using a normal network interface as a DEDICATED management interface for OOB traffic.

1. Configure the IP address on the interface
2. Before it can carry traffic, set up the ZONE. The **functional zone** "management" is a predefined one for OOB on these platforms. So add the **logical interface** to this zone
3. Where you have set up a 'functional zone' you have to specify which protocols the interface responds to. for example see step 3

```
root@R2# set interfaces ge-0/0/0 unit 0 family inet address 172.16.26.27.44/24
root@R2# set security zone functional-zone management interfaces ge-0/0/0.0
root@R2# set security zone functional-zone managemnet host-inbound-traffic system-services ssh 
```

#### How to set up management on a SHARED NETWORK Interface

Instead of using a dedicated OOB interface, we can use an interface that is also used for normal network traffic and will also carry management traffic.This setup is used to conserve network ports and not wasting a network interface just for management traffic as in the above scenario.

1. Configure the IP address on the interface
2. Before it can carry traffic, set up the ZONE. The _**`security-zone trust`**_ is a predefined security zone. Add the logical interface to this zone
3. Specify which protocols the interface in the 'trust zone. responds to for example see step 3

```
root@R2# set interfaces ge-0/0/0 unit 0 family inet address 172.26.27.44/24
root@R2# set security zone security-zone trust interfaces ge-0/0/0.0
root@R2# set security zone security-zone trust host-inbound-traffic system-services ssh 
```

### Backup Router

The Routing Protocol Daemon (RPD) is a process responsible (amongst others) for establishing routes in L3 devices. When a device is booting up the RPD daemon is not running and so no routes! \
Configuring a backup router allows the device to establish a L3 connection during boot time,thereby minimising the downtime of a device being **unavailable.** \
Its common practise to choose the backup router as being the default gateway of your device, as its already directly connected within the same network.

```
root@R2# set system backup-router 172.26.31.1 destination 172.16.0.0/12
```

### DNS

You are able to configure one or more domain names that resolves hostnames that are not FQDN (ie you don't have to use the  domain name as well), This is great as you can just use the hostname in your configs and commands instead of IP addresses.

1. Configure DNS to use 1 or more DNS servers
2. Its good practise to configure the domain name in which the device itself is located. The OS then uses this configured domain name as the default domain name to append to hostnames that are not fully qualified.
3. If your device can reach several different domain, these can be configured a sa list to be 'searched' . Junos uses this list to set an order in which it appends domain names when searching for the IP address of a host. In this case it will search for example.com and then department.example.com
4. If you have configured the DNS sever with the hostname and IP address for your device, make sure you have PTR records as well for IP to name resolution. (See Tab 2 - DNS Resolve 1)
5. Just remember - it doesn't matter which interface you use to assign your IP address to (could be the loopback interface, management interface a network interface or even configure multiples of the addresses on the DNS server - as long as it reaches the device!

{% tabs %}
{% tab title="DNS Setup" %}
```
root@R2# set system name-server 172.26.27.2
root@R2# set system name-server 172.26.27.3
root@R2# set system domain-name [enterprise.com department.enterprise.com]
```
{% endtab %}

{% tab title="DNS Resolve 1" %}
```
root@R2# show host 172.26.27.44
44.2.7.26.172.in-addr.arpa domain name pointer r2.enterprise.com.
```
{% endtab %}

{% tab title="DNS Resolve 2" %}
```
root@R2# show host R2
r2.enterprise.com has address 172.26.27.44
```
{% endtab %}
{% endtabs %}

### Date and Time

It's important to setup your time servers so that the syslog server has an accurate recording of events. You can let the device keep its own time however if you have devices in multiple time zones its best to keep all devices at **UTC** for troubleshooting events across the network (Its easier - trust me) :white\_check\_mark:&#x20;

There are 2 ways to set-up time on a device, namely through the device itself or using an external NTP server

1. **Setting Time Locally:** Use the date format `YYYYMMDDhhmm.ss`&#x20;
2. **Setting Time using NTP:**
   1. When it first boots up
   2. If already booted up and need to synchronise with a remote NTP server (in operational mode)
   3. Keep device synchronised - multiple NTP servers
3. **Setting TIME Zone -** Its the same as  the Linux format in the Continent/City .As mentioned, if your devices span multiple time zones, its best to keep the format as UTC (universal Time Coordinated)

{% tabs %}
{% tab title="NTP Config" %}
```
root@R2# set date 201912011223.00
root@R2# set system ntp boot-server 172.26.27.4
root@R2> set date ntp 72.26.27.4
root@R2# set system ntp server 172.26.27.4
root@R2# set system time-zone Africa/Johannesburg
```
{% endtab %}

{% tab title="NTP Verification" %}
```
root@R2> show system uptime
fpc0:
--------------------------------------------------------------------------
Current time: 2019-12-01 10:33:18 UTC
Time Source:  LOCAL CLOCK 
System booted: 2018-03-11 03:17:07 UTC (90w0d 07:16 ago)
Protocols started: 2019-05-09 19:27:48 UTC (29w2d 15:05 ago)
Last configured: 2019-11-13 06:53:09 UTC (2w4d 03:40 ago) by root
10:33AM  up 630 days,  7:16, 1 users, load averages: 0.16, 0.32, 0.32

fpc1:
--------------------------------------------------------------------------
Current time: 2019-12-01 10:33:18 UTC
Time Source:  LOCAL CLOCK 
System booted: 2019-05-09 19:29:18 UTC (29w2d 15:04 ago)
Last configured: 2019-11-13 06:53:01 UTC (2w4d 03:40 ago) by root
10:33AM  up 205 days, 15:04, 0 users, load averages: 0.19, 0.28, 0.30


```
{% endtab %}

{% tab title="NTP Associations" %}
```
root@R2> show ntp associations
   remote         refid           st t when poll reach   delay   offset  jitter
===============================================================================
 10.3.30.61       .INIT.          16 -  59d 1024    0    0.000    0.000 4000.00
 10.3.30.82       .STEP.          16 - 166d 1024    0    0.000    0.000 4000.00
```
{% endtab %}

{% tab title="NTP Status" %}
```
root@R2> show ntp status
status=00f4 leap_none, sync_unspec, 15 events, event_peer/strat_chg,
version="ntpd 4.2.0-a Thu Apr 13 10:55:48  2017 (1)", processor="arm",
system="FreeBSDJNPR-11.0-20170413.348470_build", leap=00, stratum=3,
precision=-18, rootdelay=12.603, rootdispersion=76815.941, peer=0,
refid=10.3.30.61,
reftime=e14000d4.a9920b81  Thu, Oct  3 2019  5:08:36.662, poll=4,
clock=e18e1687.875be1d7  Sun, Dec  1 2019 10:37:59.528, state=4,
offset=0.215, frequency=-21.993, jitter=1.708, stability=0.083

```
{% endtab %}
{% endtabs %}



## Router Interfaces

| Interface Type                  | Description                                                                                                                             |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| FPC (Flexible PIC Concentrator) | An interface concentrator on which physical interface cards (PIC's) are mounted. An FPC is inserted as a 'card' into a switch or router |
| DPC (Dense Port Concentrator    | 1st-generation high-density and high-speed Ethernet line                                                                                |
| MPC (Modular Port Concentrator) | 2nd-generation high-density and high-speed Ethernet line cards supporting modules                                                       |
| MIC (Module Interface Card)     | 2nd-generation Ethernet and optical modules that are inserted into MPC's                                                                |
| PIC (Physical Interface Card)   |                                                                                                                                         |

Interfaces include physical interfaces for moving traffic in and out of the device as well as special interfaces such as management and loopback interfaces

### Physical Interfaces

* **Interface Type** - The OS denotes the different types of interfaces with a TEXT identifier. For example the identifier for a Gigabit Ethernet is a string _**ge-**_
* **Interface Numbering -** The OS assigns interface NUMBERS corresponding to each interface location such as ge-0/0/1.&#x20;
  * slot: **the first number** corresponds to the slot location. On small platforms, fixed interfaces usually assigned slot 0. In high end platforms, physical slots exist to hold a FPC (Flexible PIC Concentrator) which is a large board that holds multiple interface cards
  * PIC: **the second number** corresponds to the PIC position within the slot
  * port: **the third number** corresponds to the port number on the PIC
    * So ge-0/0/1
      * The slot number is 0
      * The PIC number is 0
      * The Port number is 1 (TIP: the port number is written on the PIC itself which is useful when you're juggling FPC's and PIC's)

```
root@R2> show chassis hardware
Hardware inventory:
Item             Version  Part number  Serial number     Description
Chassis                                JZ0217340120      Virtual Chassis
Routing Engine 0          BUILTIN      BUILTIN           RE-EX2300-24T
Routing Engine 1          BUILTIN      BUILTIN           RE-EX2300-24T
FPC 0            REV 12   650-059979   JZ0217340120      EX2300-24T
  CPU                     BUILTIN      BUILTIN           FPC CPU
  PIC 0          REV 12   BUILTIN      BUILTIN           24x10/100/1000 Base-T
  PIC 1          REV 12   650-059979   JZ0217340120      4x10G SFP/SFP+
    Xcvr 0       -CKM-S   NON-JNPR     BNTM0941SY200236  SFP+-10G-LR
    Xcvr 1       CVR-S1   NON-JNPR     PR2053358809      SFP+-10G-LR
    Xcvr 3       REV 01   740-011613   STCO85S71500424   SFP+-10G-SR
  Power Supply 0                                         JPSU-65W-AC-AFO
  Fan Tray 0                                             Fan Module, Airflow Out (AFO)
FPC 1            REV 12   650-059979   JZ0217340184      EX2300-24T
  CPU                     BUILTIN      BUILTIN           FPC CPU
  PIC 0          REV 12   BUILTIN      BUILTIN           24x10/100/1000 Base-T
  PIC 1          REV 12   650-059979   JZ0217340184      4x10G SFP/SFP+
    Xcvr 0       -CKM-S   NON-JNPR     BNTM0941SY200252  SFP+-10G-LR
    Xcvr 1       -CKM-S   NON-JNPR     BNTM0941SY200247  SFP+-10G-LR
    Xcvr 3       REV 01   740-011613   STCO85S71500425   SFP+-10G-SR
  Power Supply 0                                         JPSU-65W-AC-AFO
  Fan Tray 0                                             Fan Module, Airflow Out (AFO)
```

### Logical Units

You can partition a PHYSICAL interface into multiple LOGICAL interfaces (subdividing it into multiple VLANs for instance). These logical instances are called UNITS. In the Cisco world these are called sub-interfaces. With Junos, **you have to create one** (or more) **units on EACH physical interface**



