# Traceoptions

## Traceoptions Overview

### Hear Tracing, Think Debug

Tracing is the Junos term what other vendors call debug. In most cases, when you enable tracing (through configuration) you create a 'trace file' that is used to store information sent or received by the routing engine. These results are stored in the **`/var /log/<filename>`**&#x64;irectory or remote syslog server/

{% hint style="info" %}
To enable remote syslog, you have to specify a syslog server at the **`[edit system tracing]`**&#x68;ierarchy level - A warning might be seen when using the remote syslog server option but can be ignored if correctly setup.
{% endhint %}

**`[edit system tracing]`** \
**`root@R1# show`** \
**`destination-override syslog host 1.1.1.1`**

**`[edit]`** \
**`user@router# commit`** \
**`[edit protocols ospf]`** \
&#x20;   **`'traceoptions' warning: No file specified.`** \
**`commit complete`**

Trace the operations of a specific protocol by including the traceoptions statement at the **`[edit protocols <protocol-name>`** hierarchy.\
Do not select the 'all' keyword - too much details

### Example 1

Include the `traceotpions` statement at the `[edit protocols <protocol-name>]` hierarchy to trace the operations of a specific protocol

**`[edit protocols ospf]`**\
**`user@router# show`**\
**`traceoptions {`**\
&#x20;      **`file ospf-trace replace size 128k files 10 no-world-readable;`**\
&#x20;      **`file event detail,`**\
&#x20;      **`file error detail;`**\
**`{`**

In the above the tracing configuration, it reflects details about OSPF events and errors. In many cases you will want to use the **detail** switch with a given protocol flag for the added information often needed in troubleshooting scenarios.\
The output will be written to the **`/var/log/ospf-trace`** file.

### Trace Configuration Options

The following are configuration options for tracing files:

| Configuration Options | Description                                                                                                                                                                                                                                                                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `file <filename>`     | Specifies the chosen name of the file                                                                                                                                                                                                                                                                                                         |
| `size <size>`         | Species size of tracefile in KB, MB or GB. Once file limit reached, renamed \<filename>.0 Once the second filename size reached, it becomes \<filename>.0 and the 1st becomes \<filename>.1 If a maximum file size is specified, then a maximum number of tracefiles will also be specified with the files option. Default files size = 128KB |
| `files <number>`      | See above - default is 10 files.                                                                                                                                                                                                                                                                                                              |
| `no-stamp`            | Prevents timestamp info from being placed at the beginning of each line                                                                                                                                                                                                                                                                       |
| `replace`             | Replace an existing file if one exists. By default if you omit this option, the output will be appended to an existing file                                                                                                                                                                                                                   |
| `world-readable`      | Any user able to read file                                                                                                                                                                                                                                                                                                                    |
| `no-world-readable`   | Only the user who configured the file is able to read it.                                                                                                                                                                                                                                                                                     |

### Example 2

![](<../../../.gitbook/assets/image (49).png>)

By default timestamp information is placed at the beginning of each line of tracing output. If you dont want to have the timestamp on each line - use the hidden **`no-stamp`** trace fie option in the **`traceoptions`** command

Traceoptions are also available at other configuration hierarchies.\
The trace-options statement at the `[edit interfaces <interface_name>]` hierarchy level enables you to debug individual interfaces as well as interface processes or the device-control processes (dcd).

When tracing (debugging) a specific interface - the specification of the trace file is NOT supported. The Junos kernel does the logging in this case and placed in the systems `messages` file.\
In contrast, global interface tracing supports an archive file, by default. `/var/log/dcd` is used for global interface tracing

### Analysing Log and Trace Files

Log and trace files stored by default in the /var/log directory and to view the logs use the `show log <file-name>` command\
When displaying the results of the `show log` command the cli automatically pauses when more than one screen of information exists.\
AT this 'more' prompt you can eneter 'h' to see what available commands are at your diposal or you can use the / (forward slash) to search for info you need.

You can also use the pipe | command or multiple instances of the pipe command to search what you want to invioke a logical AND or use quotes to invoke a logial OR search

![](<../../../.gitbook/assets/image (123).png>)

![Invoking a logical "AND" search](<../../../.gitbook/assets/image (106).png>)

![Invoking a logical "OR" search](<../../../.gitbook/assets/image (98).png>)

### Miscellaneous Log File Commands

* `monitor start <filename>` - to view REAL TIME log information. You can monitor several log files as a single time.\
  The messages from each log are identified by the `<filename>` where `<filename>` is the name of the file from which entries are being displayed. The Junos OS displays this line initially and when the CLI switches between log files. To determine which log files are being monitored you can use the `monitor list` command

![](<../../../.gitbook/assets/image (33).png>)

{% hint style="info" %}
The user needs the relevant access pemissions to view the referenced log file.
{% endhint %}

* Use the pipe | functionality with `monitor start` command the to filter the files being monitored for example the "match" command to display only the entries that macth your search criteria

![](<../../../.gitbook/assets/image (27).png>)

* Use the **Esq+q** to halt and resume real-time output to screen
* Use the `monitor stop` command to cease all monitoring
* If no output sends to the screen after issuing the monitor start command, use the **Esc+q** to check if a previously initiated monitoring session has crashed (rather than stopped)
* Use the `delete traceoptions` at a particular hierarchy to disable all tracing at that hierarchy
* Use the `clear log <filename>` command to clear the CONTENTS of a specified log file
* Use the `file delete` command to delete log and trace files

{% hint style="info" %}
You can also use wildcards the file commands `delete, compare`. and `rename` operations
{% endhint %}

![](<../../../.gitbook/assets/image (73).png>)
