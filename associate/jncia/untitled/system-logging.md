# System Logging

## System Logging Overview

System logging uses a UNIX style mechanism to  record system wide, high level operations, such as interface changes (up/down), users logging into the device etc. These logs are placed into the **`/var/log`** directory and the primary syslog file is the **`/var/log/messages`** file.

Junos supports several facilities and severity levels.

* The facility is listed first and defines the class of log messages
* The severity is listed second and determines the level of detail to be logged

Remote logging is recommended in troubleshooting etc.&#x20;

![](<../../../.gitbook/assets/image (2).png>)



### Syslog Configuration Example

Syslog can be enabled/modified at the&#x20;

* **`[edit system syslog]`**
* **`[edit routing-options options syslog]`**

{% tabs %}
{% tab title="Factory Default" %}
{% code title="SYSLOG" %}
```
[edit]
root@R1# edit system syslog

[edit system syslog]
root@R1# show
user * {
    any emergency;
}
file messages {
    any any;
    authorization info;
}
file interactive-commands {
    interactive-commands any;
}

[edit system syslog]

```
{% endcode %}
{% endtab %}

{% tab title="Added in " %}
```
[edit system syslog]
root@R1# show
user * {
    any emergency;
}
host 10.210.14.174 {      -------------------ADDED IN
    any notice;           -------------------ADDED IN
    authorization info;   -------------------ADDED IN
}
file messages {
    any any;
    authorization info;
}
file interactive-commands {
    interactive-commands any;
}
file config-changes {     ------------------ADDED IN (config-changes = custom name)
    change-log info;      ------------------ADDED IN
}

[edit system syslog]
root@R1#

```
{% endtab %}

{% tab title="SET COMMANDS" %}
```
set system syslog host 10.210.14.174 any notice
set system syslog host 10.210.14.174 authorization info

set system syslog file config-changes change-log info

```
{% endtab %}
{% endtabs %}

_**FACTORY DEFAULT SETTINGS ARE INDICATED WITH AN ASTERISK**_

![](<../../../.gitbook/assets/image (76).png>)

### General Syslog Configuration Options are:

* `host name` or `IP address` : sends syslog messages to remote host, usually a syslog server (ELK etc)
* `archive` : Configures how to archive system logging files (default is to keep 10 archive files with a maximum size of 128K each
* `console`: Configures the types of syslog messages to log to the console
* `facility`: Displays the class of log messages
* `severity`: Displays the severity  level of log messages
* `file filename` _:_ Configures the name of the log file
* `files number`_:_ Displays the maximum number of system log files

### Interpreting Syslog Messages

Standard Syslog Output consists of different fields:

![](<../../../.gitbook/assets/image (82).png>)

1. **`timestamp`**: Indicates when the message was logged
2. **`name`**: Displays the configured system name
3. **`process name (PID)`**: Displays the name of the process (or process ID if name is not available) that generated the log entry
4. **`message code`**: provides a code that identifies the general nature and process of the message. In this case the message code is **`UI_DBASE_LOGOUT_EVENT`**
5. **`message-text`**: provides additional information related to the message code

{% hint style="success" %}
When you add the **`explicit-priority`** statement, Junos OS alters the syslog mesage format to include a numeric priority value from 0 (most significant and urgent message) to 7 (indicates debug level messages
{% endhint %}

### Syslog Help

Use the **`help syslog`** command to help interpret message codes

![](<../../../.gitbook/assets/image (89).png>)

![](<../../../.gitbook/assets/image (65).png>)

