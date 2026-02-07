---
description: >-
  The primary audience is for people responsible for planning and
  co-coordinating cloud enabled networks in data center, private/hybrid cloud,
  service provider and enterprise WAN environments
---

# Cloud Exam

## CLOUD CONCEPTS

![](<../../.gitbook/assets/image (112).png>)

### What is a Cloud?

Its a MODEL - it enables businesses to access resources (servers, storage, networks, software apps etc) on demand with lower cost and operational overhead.\
The benefits are:

* Data Loss Prevention - data in the cloud is better than on premises due to better redundancy, access and availability as well as helps against attacks (virus, theft and malfunction etc)
* Cost Savings - Reduce H/Ware, S/Ware capital investment including power and cooling. Only pay as you use.
* Flexibility
* Scalability
* Data Analytics
* Security
* Collaboration
* Data Recovery
* Mobile Access

### Cloud Networking

The components necessary to provide the flexibility in a cloud network environment are:

* **Underlay Network** - which provides the PHYSICAL connectivity. If physical infrastructure is changed, it could affect the services offered, so to reduce this risk a simple, robust and fixed infrastructure is configured that does not need to be modified to add or remove these services.\
  The underlay network is usually comprised of L2 or L2/L3 switching devices. They are unaware of customers, clients or applications deployed within the cloud environment
  * Key characteristics are:
    * Redundancy - limiting singe points of failure via multiple up-links (link aggregation) from servers to TOR (top-of-rack) switches, Multi-Chassis LAG (MC-LAG).&#x20;
      * A common design is based on the Clos architecture (Spine-Leaf Topology). LEAF switches installed in TOR or EOR (end of row switches), connect to multiple high capacity SPINE switches. A redundant high capacity SPINE of 2 or more switches provide one hop connectivity between all LEAF devices. For scalability a SUPER SPINE can be deployed above the SPINE level.
    * Availability - Remember, redundancy eliminates SPOF (single point of failure). Availability refers to an end-user's ability to access resources through the network. A common cause of service interruption is network congestion, where a path to a resource may exist but capacity on the path can be insufficient.
    * Predictability - a properly designed underlay network has pedictable latency and should have a consistent hop count between all edge devices. Physical and virtual load balancing between server and network should be implemented

<div align="center"><img src="../../.gitbook/assets/image (30).png" alt=""></div>



*   **Overlay Network** - provides LOGICAL connectivity using tunnels, such as VXLAN,(Virtual eXtensible LAN's) EVPN's (Ethernet VPN's)  and MPLS over generic routing encapsulation between tenants hosted on physical devices (MPLSoGRE). As these tunnels can be moved and changed via programming (defined in software), there is no need to modify the physical architecture.

    * Uses standard Layer2 loop prevention mechanisms (STP, ERPS \[G.8032]) - don't get confused with Ethernet testing (CFM connectivity fault management Y.1731(non intrusive) and Y.1564 (intrusive) see [here](https://www.isemag.com/2016/05/carrier-ethernet-validation/)).
    * With these loop prevention technologies, the L2 network relies on ARP and MAC address tables for reachability
    * A limiting factor is that these can get quite large and difficult to manage as the broadcast domain grows - a few thousand hosts

    For L3 fabric- loop prevention is already built in as they use routing protocols and use IP addressing for reachability as well as these protocols support equal cost multi-path load balancing.\
    L3 can scale to hundreds of thousands of host devices.

### Cloud Architecture

* Public Cloud - the hyperscalers such as AWS, MS-Azure, IBM Cloud, Google Cloud etc is a cloud service that is available to the public over a shared network, generally the internet. Resources are shared and a "slice' of these resources are used on a pay-per-use basis
* Private Cloud - same as a public cloud resource perspective but access is through a private connection (L2/L3)1
* Hybrid Cloud - a combination of both

#### Public Cloud Concepts Example - AWS

To access AWS - 2 interfaces created that face the Internet Gateway, management and  production traffic. Elastic IP (which implements a NAT service) is used between the security groups and gateway.\
Traffic (mgmnt and production) passes through a security device - in this example a vSRX.\
The different subnets are configured into different security zones which provides all the security services such as intrusion prevention system (IPS), IPSec encryption, traffic analysis etc.\
The cloud nature enables resources to be added and removed where necessary - customer does not need to worry about the underlying infrastructure

![](<../../.gitbook/assets/image (24).png>)

#### Pubic Cloud Licensing

* Bring your own license (BYOL)
* Pay as You Go (PAYG) - End user pays a subscription to the SP (Service Provider)
* Both BYOL and PAYG

#### Private Cloud & Private Cloud Deployment

Private Cloud is operated for a single organisation, and uses dedicated resources and typically hosted in the customers Data Centers (can be co-located or hosted on customer premises).\
Can be connected through A VPN to remote location and only secure authorised access is available\
The organisation retains control of the data and applications\
The key differences between Public and Private Clouds are:

* Access Control
* Location of the resources and services being provided

#### Hybrid Cloud

![](<../../.gitbook/assets/image (63).png>)

![](<../../.gitbook/assets/image (70).png>)

### XaaS

![](<../../.gitbook/assets/image (36).png>)

![](<../../.gitbook/assets/image (46).png>)

![](<../../.gitbook/assets/image (99).png>)



![](<../../.gitbook/assets/image (71).png>)

![](<../../.gitbook/assets/image (28).png>)

## VIRTUALISED PLATFORMS

![](<../../.gitbook/assets/image (84).png>)

### Virtualisation Overview - Hypervisors

Hypervisors (VMWare, KVM, HyperV etc) provide levels of abstraction between the OS and the physical hardware. The OS that is installed on virtual hardware is able to communicate with it as if it was on a physical device.&#x20;
