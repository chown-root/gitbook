# LAB3: Secondary System Configuration

## Configuring User Authentication

### Create a Custom Login Class

`[edit]`\
`root# edit system login`\
\
`[edit system login]`\
`root# set class juniper permissions [view view-configuration reset] --this is what users in this class are allowed to do.`\
\
`[edit system login]`\
`root# show ------> shows config under the 'system / login' hierachy`\
\
\
`[edit system login]`\
`root# set user walter class juniper`\
\
`[edit system login]`\
`root# set user walter authentication plain-text-password`\
\
`[edit system login]`\
`root# set user nancy class read-only`\
\
`[edit system login]`\
`root# set user nancy authentication plain-text-password`\
\
`[edit system login]`\
`root# show`

Walter cant enter "configuration mode" but he can view it - these have been set to his class 'juniper'\
He can restart services (ie restart routing) for example as he has the 'reset' permissions but he cannot reboot the system

Nancy cant restart services and cannot view the configuration.

If we try to set permissions on pre-defined login classes, we wont be able to , however Junos creates a  ''local" version that's not associated with any user

\
`[edit system login]`\
`root# set class read-only-local permissions [clear]`\
\
\
`[edit system login]`\
`root# set user nancy class read-only-local`

#### Radius-Server and Rename

`[edit]`\
`root# set system radius-server 172.25.11.254 secret Juniper`\
\
`[edit system login]`\
`root# set system authentiction-order radius`\
\
`[edit system login]`\
`root# commit`\
\
`[edit]`\
`root# rename system radius-server 172.25.22.11.254 to 10.1.1.1`\
\
`[edit system login]`\
`root# commit`

### System Management Options

Configure and Monitor Syslog, NTP, SNMP and config archival

`[edit]`\
`root# show system syslog`
