# LAB1:User Interface Options

## User Interface Options

This lab introduces you to the Junos operating system command-line interface (CLI). In this lab, you will familiarize yourself with various CLI operational mode and configuration mode features. By completing this lab, you will perform the following tasks:

Log in to your assigned SRX device and explore the Junos CLI using both operational and configuration modes.

### Operational Mode / Configuration Mode

#### Going through some commands

`root> clear log <log-filename>`\
`root> show route`\
`root> show system users`\
&#x20;\
`Ctrl+p  = previous commands = UP arrow`\
`Ctrl+n  = next commands     = DOWM arrow`\
\
`When a command (like show interface extensive) displays lots of information, a page at a time, hit the 'h' (help) key and see a lot of information on navigating !!<good>`\
\
`MATCH / PIPE COMMAND:`\
`root> show interfaces | match down`\
`root> show interfaces | match down | match Physical | count`\
\
`OS DOCUMENTATION AVAILABLE FROM CLI:`\
`root> help references?`\
&#x20;               `system/host-name`\
`root> configure`\
`[edit]` \
`root#  ----------------->at the root of the configuration tree`\
`[edit]` \
\
`root# edit interfaces`\
`[edit interfaces]` \
`root# show -------------------------> Cool that "show" command shows config UNDER the current hierarchy - in this case its the INTERFACES hierarchy` \
`ge-0/0/0 {` \
&#x20;   `unit 0;` \
`}` \
`ge-0/0/1 {` \
&#x20;   `unit 0 {` \
&#x20;       `family inet {` \
&#x20;           `address 192.168.1.1/24;`\
&#x20;`}` \
\
`[edit interfaces]` \
`root# top edit protocols ospf ------------> move to the TOP hierarchy and then down to protocols/ospf, see below. To also get to the top, we can UP command twice, or EXIT, or the TOP command`\
\
`[edit protocols ospf]` \
`root#`\
\
\
\
`[edit]`\
`root# run show chassis hardware  ----- Using the RUN command gets us back to OPERATIONAL MODE and runs it from there (Something like the 'do' command in Cisco`\
\
`[edit]` \
`root# show | compare rollback 0 ---> shows DIFFERENCES between CANDIDATE and ACTIVE configurations. If you issue a "rollabck 0" you replace the CANDIATE configuration with a NEW COPY of the ACTIVE configuration. You can now exit config mode without being watrned of uncomitted changes`\
\
<br>
