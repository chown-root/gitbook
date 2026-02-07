# Lab2:Initial System Configuration

## Loading a Factory-Default Configuration and Performing Initial Configuration

`[edit]`\
`root# load factory default`\
\
`[edit]`\
`root# edit system root-authentication`\
\
`[edit system root-authentication]`\
`root# set plain-text password`\
\
`[edit system root-authentication]`\
`root# commit and-quit -------> If we were logged in as another user, by issung the factory default, that user would have been removed. We will add a user later.`\
\
`root> request system reboot`\
\
`root> configure`\
\
`[edit]`\
`root# set system host-name vSRX1`\
`root# set system time-zone Africa/Johannesburg`\
`root# run set date YYYYMMDDhhmm.ss -------->sometimes you get"can't assign requested address" This can be diregarded and the date WILL set correctly if you input the above command correctly.`\
`root# commit`\
\
`[edit]`\
`root# load override /var/home/lab/past.config  -----> fictious, just wanted to show how to load up a saved config file.`\
\
`[edit]`\
`root# commit and-quit`

### Saving a RESCUE Configuration and Rollback

Save the active configuration as the rescue configuration.\
`root# request system configuration rescue save`\
\
`root# file show /config/rescue.conf.gz`\
\
`TO COMPARE THE ACTIVE AND RESCUE CONFIGURATION?`\
`root# file compare files /config/juniper.conf.gz  /config/rescue.conf/gz`\
\
`[edit]`\
`root# rollback rescue`\
`[edit]`\
`root# commit and-quit`

### 2 Modes ??

Junos security devices **support two data forwarding modes: packet-based mode and flow-based mode**. When a device is set to **flow-based mode, it behaves like a firewall**, while when it is in **packet-based mode it behaves like Junos switching and routing** products. \
By default, all Junos security devices are set to flow-based mode and unless traffic is explicitly allowed, it is denied.

{% hint style="success" %}
`root> show security flow status`

```
root> show security flow status
Flow forwarding mode:
Inet forwarding mode: flow based 
Inet6 forwarding mode: drop
```

`[edit]` \
`root# delete security`\
\
`[edit]` \
`root# set security forwarding-options family mpls mode packet-based`\
\
`[edit]` \
`root# run request system reboot` \
`Reboot the system ? [yes,no] (no) yes`

`Verification:`\
`root> show security flow status`
{% endhint %}

### Interface Configuration

`root> configure` \
`Entering configuration mode` \
\
`[edit] root# edit interfaces` \
\
`[edit interfaces]` \
`root# set ge-0/0/4 vlan-tagging` \
\
`[edit interfaces]` \
`root# set ge-0/0/4 unit 300 vlan-id 300 family inet address 172.18.1.2/30` \
\
`[edit interfaces]` \
`root# set ge-0/0/3 unit 0 family inet address 172.20.66.1/30` \
\
`[edit interfaces]` \
`root# set ge-0/0/2 unit 0 family inet address 172.20.77.1/30` \
\
`[edit interfaces]` \
`root# set lo0 unit 0 family inet address 192.168.1.1/32` \
\
`[edit interfaces]` \
`root# set lo0 unit 0 description "loopback for main routing instance of vSRX-1"` \
\
`[edit interfaces]` \
`root# commit and-quit commit`\
\
\
`root> show intefaces terse`\
`root> exit`

