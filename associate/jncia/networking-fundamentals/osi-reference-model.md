# OSI Reference Model

To understand how networks work, you have to think in Layers. \
The complex process of sending data from one computer to another was broken up into 7 layers and was called the ["Open Systems Interconnection" (OSI) Reference Model.](https://1drv.ms/u/s!Ah-1dyhzDaLDoxGYtC_524AT66FY?e=jWrIfc)

The seven layer model is a conceptual one and was developed by the International Standards Organisation (ISO).Each layer takes care of a very specific job and then passes the data onto the next layer starting from the top of the OSI Stack, the Application Layer.\
The data is passed down the 7 layers with each layer encapsulating its own bit of information, to the bottom Physical Layer, across the channel to the other computer and up the stack to the top 7th layer with each layer decapsulating its relevant section.

![](<../../../.gitbook/assets/tcpip_suite (1).jpg>)

The US DoD and IETF (Internet Engineering Task Force) developed a simpler 4 layer model called the TCP/IP Reference Model. \
This reference model incorporates multiple different protocols within the various layers and thus is also known as a "Protocol Stack" or protocol suite,  however as TCP and IP are the two "core" protocols, it is commonly known as the TCP/IP Protocol Suite.

In practise many people discuss TCP/IP based networks using a "5-Layer Model" which is a combination  of the four-layer TCP/IP model and the seven layer OSI model.

![5-Layer Model](../../../.gitbook/assets/5-layer.jpg)

#### Application Layer - 7 _\[\*Data\*]_

* Supports **application** and end user processes
* Everything at this layer is application specific. It provides application services for file transfers (FTP), Mail (SMTP, IMAP, POP3), Web (HTTP/S), DNS, DHCP etc

#### Presentation Layer - 6 _\[\*Data\*]_

* This layer presents data to the Application Layer. Basically a translator (ensures that the data is readable by receiving system) and provides coding and conversion functions
* It also formats and encrypts data to be sent across the network providing freedom from compatibility problems.
* Sometimes called the _**syntax layer.**_
  * Some examples include encryption, ASCII, TIFF, GIF, PICT, JPEG, MPEG etc

#### Session Layer -5 _\[\*Data\*]_

* This layer establishes, manages and terminates connections between _**applications**_
* It sets up, co-ordinates and terminates conversations. Examples include NetBIOS, PPTP (Point-to-Point Tunneling Protocol)

#### Transport Layer - 4 \[Data Segments]

* The fourth layer ensures complete and reliable delivery of **data segments**. It provides mechanisms such as error, flow and congestion control of the data segments. It also checks for errors and duplication and resends the information if delivery is unsuccessful
* The Transport Layer also specifies which Application Layer Protocol should be used to process the data once it arrives on the _**receiving**_ computer.
* Each Application Layer protocol is assigned a unique numerical identifier, called a PORT. Note, that this port is a software port, not a hardware port and some common ports used are 53 (DNS) HTTPS (443) ans SMTP (25)
* The _**sending**_ computer includes a random _**source port**_ number and identifies the connection on the sending side thus enabling the destination computer to have multiple sessions with the sending computer
* Two common protocols at the Layer 4 level are the TCP and UDP protocols. The first is a "Connection Orientated" protocol whilst the User Datagram Protocol (UDP) is "Connectionless" or "best effort" delivery service.

