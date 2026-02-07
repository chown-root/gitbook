---
description: This course is based on Junos OS Release 19.2R1.8
---

# 1-Junos OS Fundamentals

## The Junos OS

The power of one single Junos OS provides a common language across Junipers routing, switching and security devices reducing complexity in high performance networks increasing availability, lower TCO (total cost of ownership) by deploying services faster.

As the Junos OS is based on a hardened version of Linux FreeBSD\
The Junos OS runs all of its processes in their own areas of protected memory, unlike Cisco IOS which is a monolithic system. So, if a process in IOS crashes it affects the OS and results in having to reboot the device. With Junos OS running its processes in protected memory, a crashed process will not affect the system.

![](<../../.gitbook/assets/image (77).png>)

### Single Software Release

All platforms running the Junos OS use the same _**source code base**_ ensuring that CORE features work across all devices thereby the setup tasks, ongoing maintenance and operations within the network are made simpler and easier to manage

![](<../../.gitbook/assets/image (96).png>)

This means that its delivered as a single operating system with one software release track with one modular architecture.

* X-Releases
  * Some instances the code-base is updated at a slower pace so that certain features specific to the platform (like the security SRX series) can be released faster and be kept up to date with changes and enhancements within the security space. The current baseline code version for security X releases in 19.1, whilst the latest security release is 19.2
* R and F Releases&#x20;
  * Junos releases are numbered in the form m.nZb&#x20;
    * m.n = main and minor release (eg 12.1) ----->- 12 = 2012, 15= 2015 etc
    * Z= release type&#x20;
      * X release type (as above) for security platforms
      * R release type is for maintenance only - bug fixes, no new features
      * F release type is for new features. For example 19.1R2 will contain the same features as 19.1R1 but with new bug fixes. New features will only be introduced for example in 19.2R1. With a F release type, for example 15.1F2 will only become a R release at the earliest in 15.2R1
    * b= build number

![](<../../.gitbook/assets/image (122).png>)

### Separation of Control and Forwarding

Another aspect of the Junos modularity is the separation of the "Control Plane" and the "Data Plane" (Forwarding). The processes that control Routing and Switching are cleanly separated from those that forward frames, packets (or both). This is one of the key reasons why the Junos OS supports so many different platforms from a common code base.

![](<../../.gitbook/assets/image (52).png>)

### Routing Engine (RE) (Brain)

The routing engine performs the CONTROL PLANE functions of a Juniper Networks networking device. The routing engine (RE) is the brain of the platform and is responsible for performing protocol updates and system management

* The RE is based on an x86 architecture
* The RE maintains the routing tables, bridging tables and primary forwarding tables and&#x20;
* Connects to the Packet Forwarding Engine (PFE) via an internal link

![](<../../.gitbook/assets/image (142).png>)



### Packet Forwarding Engine (PFE) (The Muscles)

* The PFR usually runs on separate hardware and is responsible for forwarding _**transit traffic**_ through the device.&#x20;
* The PFE also uses ASIC's for increased performance
* The PFE receives the Forwarding Table (FT) from the RE via the internal link'
* FT updates are a high priority for the Junos OS kernel and are performed incrementally
* The PFE forwards frames, packets or both with a high degree of stability and deterministic performance

The PFE also maintains Layer2 bridging information and in addition to forwarding traffic it also implements a number of services such as :

1. Policiers - that provide rate limiting
2. Stateless firewall filters
3. Class of Service
4. Other services provided by special interface cards you can add to the PFE complex.

This architectural design also makes possible the incorporation of high availability (HA) features such as:

* Graceful Routing Engine Switchover (GRES)
* Non Stop Active Routing (NSR)
* Unified In Service Software Updates (ISSU)

![](<../../.gitbook/assets/image (97).png>)

![](<../../.gitbook/assets/image (3).png>)

### Transit Traffic Processing

Transit traffic consists of all traffic that enters an ingress port, compared to against the forwarding tables and forwarded out an egress interface towards its destination. Transit traffic never touches the Control Plane and as such can achieve high predictable performance rates

![Transit traffic can either be unicast or multicast traffic !](<../../.gitbook/assets/image (37).png>)

### Exception Traffic

Unlike transit traffic it does not pass through the local device and requires some form of special handling either by the routing engine (RE) OR the packet forwarding engine (PFE)

&#x20;Some examples of Exception Traffic:

* Packets **addressed to the local system** or chassis such as routing updates, telnet sessions, pings, trace-routes and replies etc handled by the RE
* IP packets with their 'Options Field' **bit** set is handled by the RE. The PFE was purposely designed NOT to handle IP options.
* Protocol and Management is passed directly to the RE, while traffic requiring ICMP error message responses is typically handled by the PFE (unreachable etc )
* Exception traffic is sent to the RE via the 'internal link' that connects the Control Plane to the Data (Forwarding) Plane. Junos OS rate limits exception traffic over this internal link and is NOT configurable. This is to protect the RE from DoS attacks, During times of congestion the Junos OS gives preference to the local and CONTROL traffic destined for the RE

![](<../../.gitbook/assets/image (131).png>)

### Overview of Junos Devices

Platforms running Junos OS come in many shapes and sizes for specific deployment scenarios for switching, routing and security but they all provide a consistent end-to-end IP infrastructure from small enterprises to the largest Service Providers (SP)

#### Junos Routing Devices

![](<../../.gitbook/assets/image (38).png>)

* **PTX Series**
  * The PTX series packet transport routers provide up to 460.8 Tbps throughput on a single chassis. Service providers 'super core'
* **MX Series**
  * The MX series provide up to 80Tbps of aggregate half duplex throughput. Designed for dense dedicated access aggregation and provider edge in medium and large POP's
* **ACX Series**
  * The ACX series products deliver simplified end-to-end provisioning and support for Layer 2 and Layer 3 functionality with IP/MPLS traffic engineering. The 1U ACX series supports hardened and passive cooling for **outdoor** environments



#### Junos Switching Devices

![](<../../.gitbook/assets/image (110).png>)

* **EX Series**
  * The EX series provides up to 13.2Tbps throughput. Desigbed for access, aggregation and core deployments.
* **QFX Series**
  * The QFX's provides a high performance, ultra low latency feature rich L2 /L3 device with wire speeds of 10 /25 /40 /100 GbE throughput and standards-based Fibre Channel I/O convergence

#### Junos Security Devices

![](<../../.gitbook/assets/image (6).png>)

* **SRX Series**
  * The SRX series gateways are the primary family of security devices that run the Juno OS of throughput up to 1Tbps full duplex
  * Provides network and security requirements for data centres, managed service deployments and aggregation of security devices in both enterprise and service provider environments

#### Juniper SDN Products

![](<../../.gitbook/assets/image (17).png>)

Junipers Software Defined Networking (SDN) do not all run on Junos OS. They are a group pf products designed to integrate Junos into Cloud Based Solutions.

* **NFX Series**
  * These are CPE devices and provide very fast customer service delivery on demand and can also support embedded vSRX security functionality.
* **Contrail Cloud (Open Soure - if require support, paid version)**
  * Is a suite of software products enabling SDN, NFV and orchestration in cloud environments. Use open technologies such as Openstack to orchestrate the provisioning of services  such as compute, network and storage resources
* **NorthStar Controller**
  * Brings SDN to the WAN. It automates the creation of traffic-engineering paths across the network.
* **WANDL IP/MPLS VIEW**
  * Is a traffic engineering, traffic management and network management system (NMS) for IP and MPLS networks. It can model and simulate large multi-vendor IP/MPLS networks and generate optimised network designs based on traffic patterns and design constraints. When in 'online' mode it can provide FCAPS (fault, configuration, accounting,performance and security) management services for the network

### vSRX Virtual Firewall & (cSRX - container)

The Junos OS can also run as a virtual machine (VM) either using VMWare or KVM (Kernel-based Virtual Machine.\
The virtual SRX resides on a VM whilst the containerised SRX (simplified version of the SRX)

### vMX Virtual Router (& the vQFX Virtual Switch)

The vMX is a full featured carrier grade router that offers the same quality and features of the physical MX series including the packet handling and forwarding. This has been achieved by compiling the microcode of forwarding ASIC's into x86 instructions!!
