# The Future is Changing

* 87% of attacks take minutes or less to compromise but months to discover
* 10 is the minimum number of security systems in an enterprise
* 73% enterprises use multi vendor for cloud data centre
* 80% of all network traffic will be encrypted as of 2020

### Detection and Containment Must Improve

1. Security personnel must make it a priority to ensure all levels of leadership are on board with a security plan
2. Maintaining enough trained staff members that understand the environment is important
3. Risk assessments must be made at many levels for different categories of data&#x20;

* 211 is the average number of days to detect and contain a breach and
* &#x20;1 number of times an attacker needs to succeed

### Evolving Malware

Malware or "malicious software" is a term to describe a program or piece of code that is harmful to a system. Malware continues to evolve and become more elusive

![](<../../../.gitbook/assets/image (29).png>)

### Phishing

The fraudulent practices of sending e-mails purporting to be fro reputable companies to induce individuals to reveal personal information or click on links to malware.

![](<../../../.gitbook/assets/image (10).png>)

### Threat Sophistication

Threats are becoming more sophisticated as bad actors are becoming more organised and better financed. These threats are categorised under the title of _**Advanced Persistent Threat (APT)**_ and are more associated with organised crime and nation states. The "persistence" part references the attackers resolve in keeping control of your network and will keep trying until successful. The analogy of APT is that of a shoplifter - the application you are running need to be open to allow customers to use that resource but the best practise to find an APT is to watch for any deviation from the norm.

### Security is Too Complex

As the network footprint increases so does the challenge of maintaining security increases. More devices, more policies for specialised for each situation like IoT devices that have literally no built-in-security. These get deployed without approval or oversight of security personnel.

Customer networks have become a blend of standalone or best-in-class security products which leads to:

* Operational Complexity for administrators
* Isolated functions leading to gaps in defense
* Multiple vendors and interfaces leading to console fatigue
* Separate uncorrelated threat intelligence leading to illicit behaviour not being detected
* Staff need to be well trained in maintaining these disparate devices from different vendors

Juniper Networks understands the importance of implementing "Standards Based Solutions" for improved operability with other vendors but some vendors use proprietary protocols that are not always compatible with standards-based devices

### Perimeter Oriented Security

Not too long ago a typical managed network had defined boundaries and edges. Network security was relatively simple involving mainly a firewall; between the network and internet, some basic user management credentials, permissions etc and perhaps an AV application.\
Everything was considered managed and a BYOD (bring your own device) mentality wasn't even an option. The problem with this approach is that once an attacker gains access to the network they have free reign over everything inside.

![](<../../../.gitbook/assets/image (132).png>)



### Defence In Depth Model

Defense in Depth builds upon the Perimeter Security Model by adding layers of security that must be breached. If one layer fails to stop an attack other layers are encountered to thwart an attack. This is called the "Castle Approach" as in a Medieval castle whereby you had to overcome the moat, ramparts, draw-bridge, towers, battlements and so on.\
Components of a Defense in Depth include:

* AV Software
* Firewalls
* Anti-Malware
* Intrusion Detection
* Biometric Verification
* Patch management
* Password strength
* Consistent Configuration Management
* Electronic Countermeasures
* Physical protection of business sites and ongoing personnel training enhances the security of vital data against compromise, theft or destruction

Defense in Depth has been very successful in the past and hindering and limiting attacks, however as attacks become more automated and focused, Defense in Depth does not always work as well.

The main problem is that the layers of defense do not communicate with each other. If an endpoint AV finds a virus, it does not signal IDP (Intrusion Detection and Prevention) or firewall defenses to stop further movement of the known threat.

![Security becomes too complex to be effective.](<../../../.gitbook/assets/image (139).png>)

### Zero Trust Model

This is a security model that requires strict identity verification for every user and device trying to access the resources on a private network regardless of whether they are sitting within or outside of the network perimeter. Its rooted in the principle of "Never Trust, Always Verify" and is designed to address "lateral" threat movement. This movement refers to attackers trying to move data through a network, trying to gain access to data and assets.
