# User Authentication

## Junos OS uses 3 types of authentication:

### Local Password Authentication:

Junos creates a user directory and this can be changed using the\
set `cli directory <diectory>` command\
Users can be authenticated via the device itself with the following password restrictions:

* Password must be at least 6 characters
* Can include character classes such as  alphabetic, numeric and special characters except for control characters
* Must have at least one change of case or character class.

### RADIUS and TACACS+

Both are distributed client and server solutions

### Authentication Order

The order is configurable

![](<../../../.gitbook/assets/image (118).png>)

`show system authentication-order`

![](<../../../.gitbook/assets/image (32).png>)

`show raduius-server`\
`show tacplus server`\
`show login user <user>`

### Components of Authentication

* Each command or configuration statement is subject to authorisation (applied to all non root users)
* Each activity is either authorised or denied based on the components of authorisation
* The different components of authorisations are:

![](<../../../.gitbook/assets/image (31).png>)

* Users - members of a single login class
* Class - named container grouped together a set of one or more permission flags. Login classes can also specify that permission flags be overridden for certain commands. You can configure custom login classes, but there are 4 predefined classes to handle most situations

| CLASS          | PERMISSION FLAG                                 |
| -------------- | ----------------------------------------------- |
| `super-user`   | All permissions                                 |
| `operator`     | Clear, network, reset, trace & view permissions |
| `read-only`    | View permissions                                |
| `unauthorized` | No permissions                                  |

* Permissions - Predefined sets of related commands

| CLASS                    | PERMISSION FLAG                                                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `access`                 | Allows the viewing of network access configuration                                                                                                |
| `access-control`         | Allows the modifying of network access configuration                                                                                              |
| `admin`                  | Allows the viewing of user accounts                                                                                                               |
| `admin-control`          | Allows the modifying of user accounts                                                                                                             |
| `all`                    | Enables all permission bits to be turned on                                                                                                       |
| `clear`                  | Allows the clearing of learned network information                                                                                                |
| `configure`              | Allows the entering of configuration mode                                                                                                         |
| `control`                | Allows the modifying of any configuration values (must be used in conjunction with the `configure` permission)                                    |
| `field`                  | Is reserved for field (debug permissions)                                                                                                         |
| `firewall`               | Allows the viewing of the firewall configuration                                                                                                  |
| `firewall-control`       | Allows the modifying of the firewall configuration                                                                                                |
| `floppy`                 | Allows reading & writing of info to the floppy drive                                                                                              |
| `flow-tap`               | Allows the viewing of flow-tap configuration                                                                                                      |
| `flow-tap-control`       | Allows the modifying of flow-tap configuration                                                                                                    |
| `flow-tap-operation`     | Enables the tapping of flows                                                                                                                      |
| `idp-profiler-operation` | Enables IDP profiler                                                                                                                              |
| `interface`              | Allows the viewing of interface configuration                                                                                                     |
| `interface-control`      | Allows the modifying of interface configuration                                                                                                   |
| `maintenance`            | Allows system maintenance, including starting a local shell on the device and becoming the superuser in the shell, Can halt and reboot the system |
| `network`                | Allow network access                                                                                                                              |
| `reset`                  | Allows the resetting and restarting of interface processes                                                                                        |
| `rollback`               | Allows the ability to roll back for a depth greater than zero                                                                                     |
| `routing`                | Allows the viewing of routing configuration                                                                                                       |
| `routing-control`        | Allows the modifying of routing configuration                                                                                                     |
| `secret`                 | Allows the viewing of secret configuration                                                                                                        |
| `secret-control`         | Allows the modifying of secret configuration                                                                                                      |
| `security`               | Allows the viewing of security configuration                                                                                                      |
| `security-control`       | Allows the modifying of security configuration                                                                                                    |
| `shell`                  | Allows the starting of a local shell                                                                                                              |
| `snmp`                   | Allows the viewing of SNMP configuration                                                                                                          |
| `snmp-control`           | Allows the modifying of SNMP configuration                                                                                                        |
| `system`                 | Allows the viewing of system configuration                                                                                                        |
| `system-control`         | Allows the modifying of system configuration                                                                                                      |
| `trace`                  | Allows the viewing of trace file settings                                                                                                         |
| `trace-control`          | Allows the modifying of trace file settings                                                                                                       |
| `view`                   | Allows the viewing or current values and statistics                                                                                               |
| `view-configuration`     | Allows the viewing of all configurations (not including secrets)                                                                                  |

* Allow and Deny Overrides - The **`allow`** and **`deny`** overrides define exceptions for commands and configuration statements that would otherwise be allowed or denied. Use the deny-commands, allow-commands, deny configuration and allow-configuration statements.\
  Matches are explicitly allowed or denied, **REGARDLESS** of whether you set the corresponding permission flags\
  Junos OS applies the **`deny-`** statements before the corresponding **`allow-`** statements, resulting in the authorisation of commands that match both.



![](<../../../.gitbook/assets/image (91).png>)

### Example:

![](<../../../.gitbook/assets/image (67).png>)

