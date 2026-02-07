# User Accounts

## Setting Up User Accounts

### Login Banners

Able to post messages and announcements to those that access the device. Lets create an initial login message before creating the user accounts.

* **Login Message** - displays to all users when they access the device **BEFORE** they login. The message can be split over multiple lines using the /n, or newline command

```
root@R2# set system login message "Warning \n unauthorised access \n is Prohibited and will be logged!! \n"
```

* **Login Announcement** - Once a user has logged in, you can create an announcement for example there is a maintenance window coming up.&#x20;

```
root@R2# set system login announcement "Maintenance scheduled 11:00pm to 02:00am tonight"
```

### Configuring Login Accounts

All users that logon to the device need a predefined account setup (local authentication).This access can also be limited to what they are able to do within the device.

* Local User and Password
  * The UID enforces user permissions and file access
  * If you try and commit the user configuration, you will get an error that you are missing a mandatory statement the **'user class'**

```
set system login user jadmin full-name "Juniper Network Administrator'  uid 1250 authentication plain-text-password
```

### Login Classes

All configured users must be associated to a 'user login class' .This defines what can be executed on the command line by the respective users. The Juos comes with 4 'pre-defined' user login classes

* **superuser:** all permissions'
* **operator:** clear, network, reset, trace and view permissions
* **read-only:** view permissions
* **unauthorized:** no permissions

```
[edit system login user jadmin]
root@R2# set class super-user
```

Custom **'user login classes'** can be created if additional permissions are required beyond the 4 predefined ones above:

* See [https://www.juniper.net/documentation/en\_US/junos/topics/topic-map/junos-os-login-class.html](https://www.juniper.net/documentation/en_US/junos/topics/topic-map/junos-os-login-class.html)

## Setting Up Remote Authentication

When using remote authentication servers (eg TACACS+, RADIUS) to authenticate users on the devices, one would have to configure access to the server, the authentication order and the local user accounts. \
Several options are available to map users authenticated by remote servers to the locally defined accounts.\
The best practise is to use the _**remote**_ template account. The username **remote** is a special term used by Junos and used for users authenticated by TACACS+ or RADIUS but do not have a locally configured user account on the device itself. Just remember, all users mapped to the _remote_ template are of the SAME login class.

### How to Authenticate Users Using RADIUS

* Configure device to use RADIUS with shared secret
* Include Port (if not using default 1812 for authentication and 1813 for accounting)
* Set authentication order to INCLUDE RADIUS. The 'password' is added on the end to ensure that the device will use the local password if the RADIUS server cannot authenticate the user. Without the 'password' if the RADIUS server cannot authenticate it will reject the user and will not attempt to use the local password **unless** the RADIUS server is 'unavailable' ( loss of service etc)
* Each user needs a locally defined username or establish the default _**remote**_ user. If a given authenticated user name is not found locally on the device, then it defaults to the settings of the **remote template.**

{% tabs %}
{% tab title="RADIUS" %}
```
root@R2# set system radius-server 172.26.27.5
root@R2# set system radius-server 172.26.27.5 port 1845
root@R2# set system radisu-server 172.26.27.5 secret Jun1p3r
root@R23 set system authentication-order radius password
```
{% endtab %}

{% tab title="Users" %}
```
root@R2# set system login user radius_admin class super-user
root@R2# set system login user remote class super-user
```
{% endtab %}

{% tab title="Verification" %}
```
root@R2> show log messages
Apr 22 13:38:58 root sshd[17859]: Accepted password for radius_user from 172.30.48.10 port 61729 ssh2

If the user has no login on the RADIUS server, the message 
logs include the error message:
---------------------------------
Apr 22 13:40:57 juniper1 sshd[17873]: Failed password for username from 172.30.48.10port 64844 ssh2

If there’s an issue on the RADIUS server, the messages file in Junos reports it. Here it’s seen after the issue was found, and the user authenticates locally(passing the login criteria)
---------------------------------
root@juniper1> file show /var/log/messages
Apr 22 13:44:39 juniper1 sshd: rad_send_request: No valid RADIUS responses received
Apr 22 13:44:39 juniper1 sshd: detected authentication server problem
Apr 22 13:44:39 juniper1 sshd: will attempt local password authentication
Apr 22 13:44:39 juniper1 sshd: local password authentication of user ‘jadmin’, succeeded
Apr 22 13:44:39 juniper1 sshd[17893]: Accepted password for jadmin from 172.30.48.10 port 54817 ssh2

```
{% endtab %}
{% endtabs %}

### How to Authenticate Users Using TACACS+

* Configure device to use TACACS+ with shared secret
* Include Port (if not using default 49)
* Set authentication order to INCLUDE TACACS. The 'password' is added on the end to ensure that the device will use the local password if the TACACS server cannot authenticate the user. Without the 'password' if the TACACS server cannot authenticate it will reject the user and will not attempt to use the local password **unless** the TACACS server is 'unavailable' ( loss of service etc)
* Each user needs a locally defined username or establish the default _**remote**_ user. If a given authenticated user name is not found locally on the device, then it defaults to the settings of the **remote template.**

{% tabs %}
{% tab title="TACACS+" %}
```
root@R2# set system tacplus-server 172.26.27.5
root@R2# set system tacplus-server 172.26.27.5 port 49
root@R2# set system tacplus-server 172.26.27.5 secret Jun1p3r
root@R23 set system authentication-order tacplus password
```
{% endtab %}

{% tab title="Users" %}
```
root@R2# set system login user tacplus_admin class super-user
root@R2# set system login user remote class super-user
```
{% endtab %}

{% tab title="Verification" %}
```
Verify if everything is correct on  the server
-----------------------------------------------
root@juniper1> show log messages
Apr 21 16:36:40 juniper1 sshd[22387]: Accepted password for adminjlk from 172.26.24.4 port 33445 ssh2

Verify and view the SSH session and TACACS+ connections:
---------------------------------------------------------
root@juniper1> show system connections
Active   Internet connections (including servers)
Proto   Recv-Q    Send-Q    Local Address         Foreign Address    (state)
tcp4     0          0       172.26.27.44.58234    172.26.27.4.49      TIME_WAIT
tcp4     0          0       172.26.27.44.22       172.26.24.4.33445   ESTABLISHED



```
{% endtab %}
{% endtabs %}

### How to Combine Login Methods

Typically you would want to combine multiple authentication methods and establish a sequential authentication order

```
root@R2# set system authentication-order [ radius tacplus password ]
```

In this example, when users login, they will perform these sequential steps

* Attempts to authenticate against the RADIUS server. If successful, the user is logged in.
* If the first step fails, the software attempts to authenticate with the TACACS+ server. If this is successful, the user is logged in
* If the second step also fails, the Junos OS attempts to authenticate with the local password configured on the device. If this is successful, the user is logged in. If not, the device rejects the user login attempt

### Enabling Remote Access

* Since both Telnet and FTP are legacy applications using cleartext, SSH and SCP are preferred ways of gaining access.

```
root@R2# set system servioces telnet
root@R2# set system services ftp
root@R2# set system services ssh 
```

