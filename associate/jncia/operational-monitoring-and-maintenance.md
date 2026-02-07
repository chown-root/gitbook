# 6-Operational Monitoring and Maintenance

## Monitoring Platform and Interface Operation

The Junos CLI is used to monitor the device using the **`show`** and **`monitor`** commands\
Other tools to monitor the device are:

* Junos Space
* J-Web
* SNMP
* Hardware LED's
* Front panel displays or LCD's

Using the **`show system ?`** command to monitor system level operations such as:

* alarms - shows current system alarms
* boot-messages - shows messages seen during the last reboot
* connections
* statistics
* storage

Using the **`show chassis ?`** command to monitor the chassis and obtain chassis information

* alarms&#x20;
* environment - component and environmental status + operating speeds of the cooling system
* hardware - installed inventory + serial numbers
* routing-engine - operational status and utilisation details for the routing engine

Using **`show interfaces`** command to verify interface status and interface details

* **`show interfaces terse`**
* **`show interface extensive`** - check for errors etc

![](<../../.gitbook/assets/image (116).png>)

### Monitor Interfaces (Terminal session is required to support VT100 emulation)

**`monitor interface ge-0/0/0`** - The monitor command provides real time packet and byte counters as well as displaying error and alarm conditions.\
For _**real time usage on ALL interfaces**_ , use the \
&#xNAN;**`monitor interface traffic`** command

## Network Utilities

Ping and Trace-route re used to test reachability and determine the forwarding path\
Can also use the  count or rapid count feature\
&#xNAN;**`ping 172.20.101.22 count 100`**\
**`ping 172.20.101.22 rapid count 100`**

The **`monitor traffic`** command provides access to the TCP DUMP utility

**`user@router> monitor traffic interface ge-0/0/2 layer2-headers no-resolve`** we can use the **`detail`** o&#x72;**`extensive`** option for complete decode. The layer2-headers is used to monitir and diagnose problems at the L2 level. We can also match packet fields using the "matching" command and save packet captures for analysis using wireshark using the **`WRITE-FILE`** option

{% hint style="info" %}
This tool monitors traffic that ORIGINATES or TERMINATES on the local Routing Engine. If you don't specify an interface , the MANAGEMENT interface is monitored.\
\
The _**WRITE-FILE**_ option is hidden and not displayed. If used incorrectly the command could fill the available storage space on the device!!&#x20;
{% endhint %}

### Telnet, SSH and FTP

To transfer files to and from Junos devices we use can use file-copy command. Here we are using it in conjunction with the FTP utility

**`user@router> file copy ftp://ftp:ftp@10.210.11.189/junos-jseries-domestic.tgz /var/ tmp/junos-jseries-domestic.tgz /`**

## Maintaining the Junos OS

### Determining the Juno OS:

* **`show version`** - current Junos OS release. Some other software included in the output are:
  * OS Kernel - operating system files as-well as network tools package
  * Network Stack and utilities - contains the Routing Engne software
  * Packet Forwarding Engine support which contains the PFE software
  * Online documentation and encryption software (domestic version)

#### Junos Naming Convention

PREFIX-RELEASE-EDITION

* prefix = name of the Junos OS package (eg jinstall for the MT, T and MX series, jinstall-ex for the switches, junos-install for the MX and EX devices with the upgraded FreeBSD. and junos-srx used on the SRX series)
* release = 2 integers that represent the major and minor releases,the release TYPE (R, B, I or X)
  * R = standard release software
  * X = for some platforms that require features to be introduced at a faster rate than normal releases
  * S = service releases
* edition = domestic or export

![](<../../.gitbook/assets/image (121).png>)

### Upgrading the Junos OS

* 3 ways to upgrade:
  * From software copied to the [SRX](https://kb.juniper.net/InfoCenter/index?page=content\&id=KB16652\&actp=METADATA#cli_copy)
  * From software of the [FTP server](https://kb.juniper.net/InfoCenter/index?page=content\&id=KB16652\&actp=METADATA#cli_tftp)
  * From Junos software copied to a[ USB stick](https://kb.juniper.net/InfoCenter/index?page=content\&id=KB16652\&actp=METADATA#cli_stick)

**`request system software add /var/tmp/image_name reboot`**

You can delete Junos images stored in the **`/var/tmp`** directory when you perform the file system cleanup operation using the **`request system storage cleanup`** CLI command. To determine which files are cleanup candidates, you can issue the request **`system storage cleanup dry-run`** command. Although plenty of storage space typically exists, it is a good practice to check available storage capacity before downloading a new Junos OS image. You can view compact-flash device storage details with the CLI **`show system storage`** command

### Unified ISSU

