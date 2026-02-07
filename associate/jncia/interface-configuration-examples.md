# 7-Interface Configuration Examples

## Review of Interfaces

{% hint style="info" %}
**Interfaces MUST be configured to show up !!!**
{% endhint %}

## Physical vs Logical

Each interface of Juniper devices has 2 types of properties assigned to it:

* Physical
  * Data Link Layer protocol and keep-alives.
    * You can change the DLL protocol for different media types such as PPP to Cisco HDLC (High-Level Data Link Control - which is Cisco's PPP setup. HDLC is a L2 protocol used to transmit synchronous data packets between point-to-point Serial links - DTE/DTC)

Types:&#x20;

* management interfaces (fxp0 or me0 - depends on platform
* internal interfaces (connect data plane (control plane) with forwarding plane - fxp1 or em0)
* network interfaces, Ethernet, SONET, Serial, ATM , T1 DS3 etc
* services interfaces - provide one or more configurable services like encryption, tunneling,&#x20;
