---
description: Web based GUI via HTTP or HTTPS
---

# 3-Junos J-Web

To enable J-Web, you need to enable the http or https service under the `[edit system services]` hierarchy.\
HTTPS is the recommended protocol to use, therefore we need to use a system generated certificate.<br>

{% hint style="success" %}
The J-Web does not come pre-installed on all Junos systems, however it does come pre-installed on SRX and vSRX platforms.
{% endhint %}

The J-Web interfaceprovides several tabs that helps you monitor and maintain your system:

## Dashboard

The dashboard tab provides a quick view of the systems current status along with other system-specific details. Customisable widgets are also available so you can priortise what you would like toe see on the dashboard

![](<../../.gitbook/assets/image (58).png>)

## Network Monitoring

The packet capture diagnostic tool is used to capture router control plane traffic on a router. This means that traffic from and to the Routing Engine is captured. It does NOT capture Transit Traffic.\
Can use the CLI `monitor traffic` command to  capture and display packets matching a specific criteria

![](<../../.gitbook/assets/image (109).png>)

##
