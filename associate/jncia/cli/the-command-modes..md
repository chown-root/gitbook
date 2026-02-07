# The Command Modes.

The Junos CLI has 2 command (Operational and Configuration Modes) and they are both structured into their respective hierarchies.\
This hierarchical approach makes it easier by logically grouping activities and making it easier to know where you are, finding what you want, moving around the interface and entering commands.

![Figure 1:Top of the Configuration Mode Tree](<../../../.gitbook/assets/image (9).png>)

{% hint style="success" %}
The configuration statement hierarchy below includes two **TYPES** of statements

* **Container Statements:** These contain configurations with further sub-configurations and they start and end with curly braces { }
* **Leaf Statements**: They do not contain other statements and are at the end of a particular hierarchical path and are identified by ending with a semi-colon ;
{% endhint %}

```
[edit]
system {
    services {
        ftp;
    }
}
```

* The **\[edit]** banner indicates the STARTING hierarchy level of the listing and by looking at the configuration command banner shows where you are. As you go deeper, the configuration command banner displays the _ENTIRE_ hierarchical path as shown below and can be seen in Fig1 above.

```
[edit system services]
ftp;
```

* The indentation of each configuration statement (system and servicers) shows the hierarchy of each lower level and are called "Cascading Container Statements"
* The Leaf Statement (ftp), is shown here by the use of the semicolon **;**

## Looking at Operational Mode

Operational Mode provides commands for **M**onitoring, **M**anaging and **M**aintaining the device.\
You can find out the STATUS of the device, carry out diagnostics, update the software as well as other operational tasks \
It also provides extensive set of tools for gathering critical operational statistics such as event tracking and severity, system logging and trace-options as well as sending notifications, and collecting and storing operational data into files to help understand how the device is operating in normal conditions.

**Managing Basic Operations:** Junos supports standard network utilities and remote access for management, for example, ping, traceroute, SSH, telnet etc.

* **Using the "file" Commands**
  * The "file" commands let you view and copy files from one location to another (local->local) and (local->remote) and vise-versa. Useful for backups, archiving, sharing configuration files etc.
  * To view a file use the _**"file show"**_ command

```
user@juniper-router> file show <filename>
```

* **Using the "file copy" Commands**
  * Can manually archive files using the the **"file copy"** command
  * file copy /\<target-directory>/\<target-filename>    /\<destination-directory>/destination-filename
  * Can also use the remote server syntax "user@\<IP>:/\<directory> **\[DON'T FORGET COLON!!]** see below.

```
user@R1> file copy /config/juniper.conf.gz /var/home/user/backup.gz
user@R1> file copy username@10.3.1.1:/config/juniper.config.gz /var/home/user/juniper.config.gz  
```

* **Using the "file list" Command**
  * Use the file list command to verify that the file arrived in your **home** directory
  * or, you can specify to check in a different directory ( with permission of course)

{% tabs %}
{% tab title="Home Directory" %}
```
HOME DIRECTORY
----------------
user@juniper-router> file list

/var/home/user/:
.ssh/
juniper.conf.gz-20090123
```
{% endtab %}

{% tab title="Specify a Directory" %}
```
SPECIFY A DIRECTORY
---------------------
user@juniper-router> file list /var/tmp

/var/tmp/:
.ssh/
juniper.conf.gz-20090123
```
{% endtab %}
{% endtabs %}

**Managing the Operating System Software:** Here we can manage the software bu=y upgrading it as well as rebooting the system etc. **Restarting** individual processes is also done here as these processes run as individual daemons in their own protected memory

* **Using the "restart" command (Usually preceded by the "request" command)**
  * This is used to restart the individual daemons&#x20;
  * The request commands perform system-wide functions such as rebooting, upgrading, and shutting down the device
  * user@juniper-router> **request chassis fpc slot 0 restart**

```
user@juniper-router> request chassis fpc slot 0 restart
Restart initiated, use “show chassis fpc” to verify
user@host> show chassis fpc
    Temp 		CPU Utilization (%) 		Memory Utilization (%)
Slot State 		    (C)    Total Interrupt 		DRAM (MB)   Heap   Buffer
0 Starting 		    32           0 			  0          0        0        0
1 Online 		      30           0        0          8        11       14
2 Empty
3 Empty
```

{% hint style="danger" %}
Remember restarting for example the SNMP daemon will only affect the SNMP service, **BUT** a restart of the routing daemon could have drastic consequences !!\
In this case, to restart a **specific** routing protocol (eg BGP)., its bets to deactivate and then reactivate in **CONFIGURATION MODE** . This is better than restarting the entire routing daemon!
{% endhint %}

{% tabs %}
{% tab title="Deactivate" %}
```
user@R1# deactivate protocols ospf
```
{% endtab %}

{% tab title="Reactivate" %}
```
user@R1# reactivate protocols ospf
```
{% endtab %}
{% endtabs %}

## Discovering Configuration Mode

As the name implies, this is the mode to configure the device from setting up user accounts to configuring routing and switching protocols, specifying the security measures to protect the device etc.\
Configuration is a **multistep** process designed to protect the device and the network by checking the integrity of the commands as well as averting difficulties caused by unexpected  mistakes. The worst case scenario being able to roll back to a previous known-good configuration. Once all is OK the "commit" command can be used to merge the "candidate config" into the "active running-config" . **REMEMBER THE ACTIVE CONFIGURATION FILE IS 'ROLLBACK 0'** \[To reset the candidate configuration to the currently active configuration use the rollback (or rollback 0) command.] - **\*\*\*DONT FORGET TO `commit` TO ROLLBACK TO WHICHEVER FILE CHOSEN\*\*\***

{% hint style="success" %}
Remember, there is no actual 'candidate configuration file'  - its actually held in the system memory. When you configure a device running the Junos OS , the software creates a candidate configuration and initially populates it with the active configuration running on that device.Once the "commit" or "commit confirmed" statement is issued, checks are done and validated and then the candidate configuration file becomes the new active configuration file.

The new active configuration file is saved as **/config/juniper.conf.gz** and the previous one now gets renamed as /config/juniper.conf.**1**.gz. Junos saves up to 50 previous active configurations and a rollback <0-49> can be issued o restore a particular active configuration.

The active running config as well as the last 3 config files are saved in the _**/config**_ directory and the remainder of the archived config files are stored in the _**/var/db/config**_ directory.
{% endhint %}

* **Entering the Configuration Mode**
  * &#x20;Junos offers the capability to manage the changes made by various users. There are 3 options available for entering configuration mode
    * _**STANDARD**_: This allows any amount of users to edit the candidate configuration file simultaneously, and changes made by a single user are visibly shared seen by all users.
    * _**EXCLUSIVE**_: This LOCKS all other users out of configuration mode until the exclusive user exits from exclusive mode.&#x20;
    * _**PRIVATE**_: This provides a private configuration file where the device keeps a separate candidate copy, holding only the changes made by the **user.** Here if a user commit a change, Junos ONLY integrates the users changes and no one else's into the active configuration file. \
      It does not include other users configuration changes. If a private user issues a **rollback 0 command**, the device discards only the users changes in the configuration file.

{% hint style="danger" %}
- When you exit from _standard configuration mode_, all **UNCOMMITTED** changes you made during the session **REMAIN** in the candidate configuration file, unless you explicitly **DELETE** or issue a  **rollback 0 command**
- When you exit from the _exclusive configuration mode_, all non-committed changes will be **DISCARDED.**
- When a user exits from private configuration mode, all non-uncommitted changes will also be **discarded.**

If a session expired and the exclusive user was still locked in, you will get a  warning\
**root@R2> configure exclusive error: configuration database locked by: root terminal d0 (pid 1854) on since 2019-11-21 08:45:48 UTC, idle 02:25:22 exclusive \[edit]**

* An option to force the other users (or yours) connection closed is to use either:
  * **request system logout terminal \<terminal user ID> and start from scratch.**
{% endhint %}

{% hint style="success" %}
**Best Practices -** Ensure either 'exclusive or 'private' configuration modes when MULTIPLE accounts have access to the configuration of the device. This protects everyone from making mistakes as rolling back a configuration will only remove that users configuration.
{% endhint %}

![Saves 50 configurations - \[Rollback 0-49\]](<../../../.gitbook/assets/image (95).png>)

* **Checking and Verifying Configurations**
  * The 'show' command in the operational and configuration modes are different and independent of each other hence it represents different actions in each mode
  * When the 'show' command is entered at the top of the config hierarchy. the CLI displays the entire candidate configuration Deeper in the hierarchy, the 'show' command displays the current configuration hierarchy and everything else below it.&#x20;

![The 'show' command in the current hierarchy and all below it (see above)](<../../../.gitbook/assets/image (44).png>)

{% hint style="info" %}
TIP: Its easier to navigate  to the respective hierarchy level and only then add the commands instead of being in the upper levels and then typing out the full path and only then the command see below
{% endhint %}

![Easier to be at the correct hierarchy !](<../../../.gitbook/assets/image (90).png>)

* **Navigating the Configuration**
  * The 'edit' command - Here you can 'jump' to the correct hierarchy and you don't have to issue the 'edit' command form the top level directory. For example to navigate to the _**system syslog host log**_ hierarchy you could issue the following command
  * When issuing the 'edit' command from the hierarchy. issue the relative path based on your location in the hierarchy.

![](../../../.gitbook/assets/edit_command.jpg)

{% hint style="danger" %}
If you navigate to a hierarchy level that doesn't exist, the CLI will create the hierarchy level!\
To create hierarchy levels explicitly, its best to use the **'set'** command as it helps you to know exactly what you created.
{% endhint %}

* **The 'up' Command**
  * Allows you to move up levels, by default, 1 level at time.
    * You can add a number after the 'up' command to specify how many to move up.
* **The 'top' Command**
  * As it implies - move to the first hierarchy level of the candidate configuration file.
  * You can use 'top' and 'edit' together to move between hierarchies.

## Editing the Configuration

* **The 'set' Command**
  * Adds in configuration statements

```
THE 'SET' COMMAND
-------------------
[edit]
ser@juniper-router# set system host-name ROUTER_1

The following lines will be added into the candidate config file:

system {
    host-name juniper1;
}
```

* **The 'delete' Command**
  * Removes statements from the candidate configuration file. The command returns the device, protocol or service to an un-configured state. Deleting a 'container' statement removes everything under that level of hierarchy.

{% hint style="danger" %}
The delete command REMOVES all subordinate statements and identifiers. For example the following simple line would remove all the protocol configuration data in your candidate

**\[edit]** \
**user@juniper-router# delete protocols**
{% endhint %}

{% hint style="success" %}
**BEST PRACTISE!** Know where you are in the hierarchy by checking the **\[edit]** banner and everything your 'delete' command will remove.\
If a config statement is empty after you delete the config elements, the CLI removes that config statement from the candidate config file.
{% endhint %}

```
Add Interface
--------------

[edit]
user@juniper-router# set interfaces ge-1/0/0 unit 0 family inet address 10.210.1.0/24

showuer@juniper-router# show
[edit]
user@juniper-router# show
interfaces {
    ge-1/0/0 {
        unit 0 {
      family inet {
            address 10.210.1.0/24;}
    
------------------------------------
Delete Interface
----------------
            
[edit]
user@juniper-router# delete interfaces ge-1/0/0
```

* **The 'annotate' Command**
  * The CLI lets you leave comments about the configuration from the top of whichever hierarchy section you choose. In this case we added in the annotation at the top of the 'interfaces' hierarchy. Remember if you traverse to the hierarchy and then issue the 'annotate' command and then do a 'show' command, you won't see the annotation as the show command succeeds the annotation command.
  * To delete the annotate command, just leave the string empty.

```
To add an annotation
---------------------
[edit]
root@R2# annotate interfaces "Interfaces 1-4 used for MX960 Connections"

To delete an annotation
-----------------------
[edit]
root@R2# annotate interfaces ""
```

* **The 'compare' Command**
  * To see the differences between the candidate config file and the active config file, use the\
    &#x20;**'show | compare'** command

```
[edit system services]
user@juniper-router# show | compare
-  ssh;
+ telnet;
-  web-management {
-    http {
-      port 8080;
•    }
•  }
```

* **The Commit Command:**
  * `configure private` mode the user is required to return to the **top** hierarchy level
  * On devices with redundant routing engines you can perform `commit synchronize` which activates and synchronises the configuration on both routing engines. You could issue the command  `set system commit synchronize` to synchronise the routing engines automatically when you enter the '`commit'` command
* **'commit check' Command**
  * The CLI can also be used to check that the system can process the candidate configuration OK by validating the logic without actually changing anything&#x20;

```
[edit]
user@juniper-router# commit check
[edit interfaces lo0 unit 0 family inet]
    ‘address 192.168.69.1/24’
    Commit can be applied from any hierarchical level - EXCEPT when in Loopback addresses’ prefix must be 32 bits
error: configuration check-out failed
```

{% hint style="success" %}
BEST HABITS !!!Always proof your work and check expected commands etc will be removed or added as expected etc. Use the following;-

* **$ show | compare**
* **$ commit check**
* **$ commit confirmed 3 -**&#x77;aits 3 minutes before it expects another 'commit' command. If no commit command is received it does a `rollback 1, commit` sequence on your behalf. After the automatic rollback, you can load the `rollback 1` file to look for your mistake
* **$ commit**
* **---------------------------------YOU CAN ALSO USE THESE---------------------**
* **commit at \<time> \[To view and clear pending commits, use the `show system commit` and the `clear system commit` commands**
{% endhint %}

* **Rolling Back the Configuration**
  * As mentioned above, 49 versions can be stored, with version 'rollback 0' being the current active configuration.
  * Don't forget - you have to commit the candidate file in order to actually activate the selected rollback file.
  * Use the show | compare 2 for example to see the difference between the active (running) config and a particular rollback file (in this case being 2)

```
[edit interfaces]
user@juniper-router# show | compare rollback 2
[edit interfaces]
•  fe-3/0/1 {
•    vlan-tagging;
•    unit 240 {
•      vlan-id 240;
•      family inet {
•        address 10.14.250.1/28;
•        address 10.14.250.17/28 {
•          preferred;
•        }
•        address 10.14.250.33/28;
•        address 10.14.250.49/28;
•        address 10.14.250.65/28;
•      }
•    }
•  }
------------------------------------------------------
Comparison between different rollback versions:
-----------------------------------------------
[edit interfaces]
user@juniper-router# show system rollback compare 4 8
```

{% hint style="success" %}
**TIP** **1**: Use the question mark ( ? ) with the rollback command to list the full archive:\
**TIP 2:** To reset the candidate configuration to the currently active configuration use the rollback, or rollback 0 command.( ie discard uncommitted changes)
{% endhint %}

```
[edit]
user@juniper-router# rollback ?
Possible completions:
<[Enter]> Execute this command
0 2009-01-31 04:34:56 UTC by walter via cli
1 2009-01-31 04:30:03 UTC by walter via cli
2 2009-01-30 06:23:44 UTC by walter via cli
<snip>
48 2008-11-03 08:00:03 UTC by walter via cli
49 2008-11-03 07:45:21 UTC by walter via cli
| Pipe through a command
```



## **Preparing System Changes in Advance**

* **Making System Changes in Advance**
  * Junos ignores any configurations that are irrelevant to the existing HARDWARE installation and so one can add configurations in anticipation of hardware being installed at a future date.
  * If you need to clear the future commit

```
[edit]
user@juniper-router# commit at <yyyy-mm-dd hh:mm[:ss]>

user@juniper-router> clear system commit
Pending commit cleared
```

* **The 'deactivate' Command**
  * Make configuration changes but mark them as inactive. Junos ignores these as if they were not even defined.
  * In this example, a new BGP neighbor at 192.168.1.1 is configured but left deactivated until the session is ready to be introduced:
  * When ready issue the "activate' command - see last command below:

```
[edit]
user@juniper-router# edit protocols bgp group internal

[edit protocols bgp group internal]
user@juniper-router# set neighbor 192.168.1.1

[edit protocols bgp group internal]
user@juniper-router# deactivate neighbor 192.168.1.1

----------
[edit protocols bgp group internal]
user@juniper-router# show
<snip>
inactive: neighbor 192.168.1.1;

-----------
[edit protocols bgp group internal]
user@juniper-router# activate neighbor 192.168.1.1
```

## Using 'copy', 'rename' and Switching Ports

* **The 'copy' Command**
  * This duplicates the configuration statement (stanza), along with all subordinate statements beneath it. For example copy the ge-0/0/1 interface to ge-0/0/2 interface an then replace/delete/rename correct address for the new interface.

```
[edit interfaces]
user@juniper-router# copy ge-0/0/1 to ge-0/0/2

[edit interfaces]
user@juniper-router# delete ge-0/0/2 unit 0 family inet address 10.0.24.13/30

[edit interfaces]
user@juniper-router# set ge-0/0/2 unit 0 family inet address 10.0.36.2/30
```

* **The 'rename' Command**
  * From the above example, instead of deleting the whole line and then resetting the interface with the correct address - just do a rename:

```
[edit interfaces]
user@juniper-router# rename ge-0/0/2 unit 0 family inet address 10.0.24.13/30 to address 10.0.36.2/30   
```

* **Switching Ports - using the 'rename' Command**
  * If you want to move a port to a testing port,its easy just by renaming the port interface for example moving a port and its configuration from ge-0/0/1 to ge-0/0/6

```
[edit]
user@juniper-router# show interfaces
ge-0/0/1 {
    vlan-tagging;
    unit 240 {
        vlan-id 240;
        family inet {
            address 10.14.243.238/28;
        }
    }
}
-------------
[edit]
user@juniper-router# rename interfaces ge-0/0/1 to ge-0/0/6

-------------
[edit]
mike@juniper.net# show interfaces
ge-0/0/6 {
    vlan-tagging;
    unit 240 {
        vlan-id 240;
        family inet {
            address 10.14.243.238/28;
        }
    }
}
```
