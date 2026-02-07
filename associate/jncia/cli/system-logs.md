# System Logs

Syslog messages are categorised by a facility (**source)** of the the event and a level to indicate its **severity**.\
Junos can respond to each event with a variety of actions based upon the combination of the facility and level reported in the message. This can either be:

* Displaying events locally
* Storing the messages locally
* Forwarding messages to a remote syslog server for real time analysis

### Syslog Configuration Options

You can find out what syslog config options are supported by the version of Juno you are running

```
root@R2> help reference system syslog
```

### &#x20;Syslog Destination Details

Syslog messages can be forwarded to a combination of all 4 destinations (see table below) as we will see in a few examples

| Destination | Description                                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------- |
| Console     | Display log messages on devices console                                                         |
| File        | Store log messages . Typically at /var/log/syslog                                               |
| Host        | Forward log messages to a centralised syslog server for additional processing                   |
| User        | Display log messages to a user on whichever pty (pseudo-teletype) terminal thay are logged into |

* When setting up system logging, you can choose
  * which messages to log
  * which facilities (sources) to use
  * which levels (severity) are important to log
* Each facility can generate different messages of different levels. Depending on the syslog level you choose, anything in its class and **higher** will be logged

![SYSLOG TABLE](<../../../.gitbook/assets/image (1).png>)

### The Four Destinations

* **Directing messages to a Console**
  * When messages are important and require immediate intervention, and if the operator is logged a message will be displayed onto the screen.
  * The 1st command forwards any emergency log messages to ALL users as indicated by the wildcard character < \* >
  * The second command forwards any critical level log message and above to the screen on which the user jadmin is logged in. This is an effective way of forwarding important messages to admins who are remote
  * Another option is to forward log messages to the screen attached to the devices console.This example sends from any facility at the level of _**error and above**_ to the console

```
jadmin@juniper1# set system syslog user * any emergency
jadmin@juniper1# set system syslog user jadmin any critical
jadmin@juniper1# set system syslog user * any emergency
jadmin@juniper1# set system syslog user jadmin any critical
```

* **Directing Messages to a File**
  * Here we will create a file called '**all-messages**' which in the backend gets created in the /var/log/ location.These logs within the system gets rotated and archived as they get bigger and older.
    * You can customise the archive behaviour by altering the **\[system syslog archive]** settings if you wanted to,
  * This will store authorisation messages (user logins etc) at the level of '**notice**' and above
  * After you have committed the commands you can view the log files in 'operational mode'
    * Here the last 10 most recent events shown

{% tabs %}
{% tab title="Set" %}
```
jadmin@juniper1# edit system syslog file all-messages

[edit system syslog file all-messages]
jadmin@juniper1# set any warning
jadmin@juniper1# set authorization notice
```
{% endtab %}

{% tab title="View" %}
```
jadmin@juniper1> show log all-messages | last 10
```
{% endtab %}
{% endtabs %}

* **Directing Messages to a Host (Syslog Server)**
  * Here we will forward our log messages to a syslog server
  * Here all messages from **all facilities** at the level of notice and above to the remote host at 172.26.27.6

```
jadmin@juniper1# set system syslog 172.26.27.6  any notice
```

### Customising Log Message Formats

Log **files** can be customised in several ways. In this example using a regular expression < **!** >  to **exclude** the 'RSVP\_INCORECT\_FLOWSPEC' condition

```
syslog {
    file messages {
        any warning;
        authorization notice;
        cron error;
        daemon info;
        kernel error;
        pfe info;
        match “!(.*RSVP_INCORRECT_FLOWSPEC.*)”;
        archive size 1m files 20 world-readable;
        explicit-priority;
    }
}
```

Junos helps making integration into 3rd party fault monitoring systems very easy by reducing the amount of configuration and processing at the receiving end.

* **Prefixed Strings** **-** By prefixing Juniper device logs with a prefix string, makes it easier to match and parse those messages amongst hundreds of other syslog messages. Using the prefix "JUNOS" to each syslog message before its forwarded to the remote device makes it easier to identify and process by the remote syslog server.
* **Priority Information -** An events facility and severity level are referred to as its _**priority**_ and while the priority is known to the syslog servers, it's not often visible in the message text itself, so it can be difficult to determine the priority of a given message. You can insert the event priority into the message text by including the **'explicit-priority'** statement in the _\[system syslog host]_ or _\[system syslog file]_ hierarchy:
* **Facility Override** - Some 3rd party syslog monitoring applications "listen" to messages arriving with a specific facility. Since Junos can generate messages from many different facilities (sources) some of which could be unknown to the remote system, ists sometimes useful to override the original value to ease integration. This is done using the `facility-override` statement when configuring the syslog host

{% tabs %}
{% tab title="PREFIX" %}
```
jadmin@juniper1# set system syslog host 172.26.27.6 log-prefix JUNOS
```
{% endtab %}

{% tab title="PRIORITY" %}
```
jadmin@juniper1# set explicit-priority
```
{% endtab %}

{% tab title="FACILITY OVERRIDE" %}
```
[edit system syslog host loghost]
jadmin@juniper1# set facility-override local7
```
{% endtab %}
{% endtabs %}

Syslog is one of several mechanisms that log network events. A common tool is trace logging (also known as trace-options)
