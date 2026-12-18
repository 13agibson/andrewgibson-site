---
title: Abbreviations & Acronyms
date: 2026-12-17
draft: false
tags:
  - reference
  - networking
  - cybersecurity
---

A quick-reference glossary of acronyms and abbreviations for **CompTIA Network+ (N10-009)**, **Security+ (SY0-701)**, and **Cyber Threat Intelligence (CTI)**.

## Networking & Infrastructure

| Abbreviation | Full Term | Meaning / Context |
| :--- | :--- | :--- |
| **AP** | Access Point | Hardware device that allows wireless (Wi-Fi) devices to connect to a wired network. |
| **APIPA** | Automatic Private IP Addressing | Self-assigned IPv4 range (`169.254.0.0/16`) used when a DHCP server is unreachable. |
| **ARP** | Address Resolution Protocol | Resolves a known IPv4 address to its physical MAC address on a local network. |
| **ASIC** | Application-Specific Integrated Circuit | Specialized chip engineered for a single task (such as fast packet forwarding in network switches). |
| **ASN** | Autonomous System Number | Unique identifier assigned to a large network/ISP for BGP routing on the internet. |
| **BGP** | Border Gateway Protocol | Exterior routing protocol used to exchange routing information between autonomous systems across the internet. |
| **CDN** | Content Delivery Network | Globally distributed network of servers that caches and delivers web content from locations close to the user. |
| **CIDR** | Classless Inter-Domain Routing | IP addressing notation (e.g., `/24`) used to allocate IP ranges and subnet masks flexibly. |
| **DHCP** | Dynamic Host Configuration Protocol | Automatically assigns IP addresses and network settings to devices. |
| **DLC** | Data Link Control | Sublayer/protocol set at Layer 2 (Data Link) that handles framing, error control, and flow control across a physical link. |
| **DNS** | Domain Name System | Translates human-readable domain names into IP addresses. |
| **EIGRP** | Enhanced Interior Gateway Routing Protocol | Advanced distance-vector routing protocol (originally Cisco-proprietary) used within enterprise LANs. |
| **FQDN** | Fully Qualified Domain Name | Complete domain name specifying exact location in the DNS hierarchy (e.g., `blog.andrewgibson.me`). |
| **FTP** | File Transfer Protocol | Standard protocol used to transfer files between a client and a server over a network (unencrypted by default). |
| **GRE** | Generic Routing Encapsulation | Tunneling protocol that encapsulates packets over IP (often paired with IPsec for encryption). |
| **HTTP** | Hypertext Transfer Protocol | Protocol used for transferring web pages and data over the web in plaintext. |
| **HTTPS** | Hypertext Transfer Protocol Secure | Encrypted version of HTTP using TLS/SSL to protect web traffic in transit. |
| **IaaS / PaaS / SaaS** | Infrastructure / Platform / Software as a Service | Core cloud service delivery models defining shared responsibility. |
| **ICMP** | Internet Control Message Protocol | Network-layer protocol used for diagnostics and error reporting (such as `ping` and `traceroute`). |
| **IMAP** | Internet Message Access Protocol | Email retrieval protocol that keeps messages synced across multiple devices on the mail server (often compared to POP3). |
| **IP** | Internet Protocol | Layer 3 protocol responsible for logical addressing and routing packets between networks. |
| **LAN** | Local Area Network | Network connecting devices within a limited geographic area, such as a home or office. |
| **LDAP / LDAPS** | Lightweight Directory Access Protocol (Secure) | Protocol for querying and managing directory services like Active Directory (ports 389 / 636). |
| **LLDP / CDP** | Link Layer / Cisco Discovery Protocol | Layer 2 protocols used by network devices to advertise their identity and capabilities to neighbors. |
| **MAC** | Media Access Control | Unique hardware address burned into a network interface card (NIC) for Layer 2 communication. |
| **MTU** | Maximum Transmission Unit | Largest packet/frame size (typically 1500 bytes for Ethernet) allowed across a link without fragmentation. |
| **NAS** | Network-Attached Storage | File-level storage device connected to a network that lets multiple users/devices access shared folders. |
| **NAT** | Network Address Translation | Remaps one IP address space (usually private LAN IPs) to another (typically a public IP) when traffic crosses a router. |
| **NFS / SMB** | Network File System / Server Message Block | File-sharing protocols (NFS primarily for Linux/Unix; SMB for Windows/cross-platform). |
| **NTP** | Network Time Protocol | Synchronizes clocks across network devices—critical for accurate log correlation (UDP port 123). |
| **OSPF** | Open Shortest Path First | Link-state interior routing protocol used to find the fastest path within an enterprise network. |
| **PAT** | Port Address Translation | Form of NAT ("NAT Overload") that maps multiple private IPs to a single public IP using unique port numbers. |
| **PoE** | Power over Ethernet | Delivers both electrical power and data over a single Ethernet cable to devices like APs, cameras, and VoIP phones. |
| **POP3** | Post Office Protocol version 3 | Email retrieval protocol that downloads messages from a mail server to a local client. |
| **QoS** | Quality of Service | Traffic-prioritization mechanisms that manage bandwidth, latency, and packet loss for critical data (e.g., voice/video). |
| **RDP** | Remote Desktop Protocol | Microsoft protocol for graphical remote access to Windows systems (commonly targeted by attackers). |
| **SAN** | Storage Area Network | High-speed, block-level storage network typically used in enterprise environments to connect servers to storage arrays. |
| **SFTP / FTPS** | Secure File Transfer Protocol / FTP Secure | Encrypted file transfer protocols (SFTP runs over SSH on port 22). |
| **SIP / RTP** | Session Initiation / Real-time Transport Protocol | VoIP protocols for setting up/tearing down calls (SIP) and carrying audio/video media (RTP). |
| **SLAAC** | Stateless Address Autoconfiguration | Method allowing IPv6 devices to generate their own global IP address without a DHCPv6 server. |
| **SMTP** | Simple Mail Transfer Protocol | Protocol used for sending and relaying email between mail servers. |
| **SNMP** | Simple Network Management Protocol | Protocol for monitoring and managing network devices (switches, routers, servers) on ports 161/162. |
| **SSH** | Secure Shell | Encrypted command-line protocol for secure remote administration (replaces unencrypted Telnet). |
| **STP** | Spanning Tree Protocol | Layer 2 protocol that prevents switching loops in redundant Ethernet networks. |
| **TCP** | Transmission Control Protocol | Connection-oriented Layer 4 protocol that guarantees reliable, ordered delivery of data packets. |
| **TLS** | Transport Layer Security | Modern cryptographic protocol that encrypts web and network traffic (replaces legacy SSL). |
| **TTL** | Time to Live | Counter or timer in a packet/DNS record that limits how many hops a packet can take or how long a record stays cached. |
| **UDP** | User Datagram Protocol | Connectionless Layer 4 protocol optimized for low-latency, fast delivery without error-checking or retransmission. |
| **VLAN** | Virtual Local Area Network | Logically segments a physical network into isolated broadcast domains. |
| **VRRP / HSRP** | Virtual Router / Hot Standby Router Protocol | First-hop redundancy protocols providing automatic default gateway failover. |
| **WAN** | Wide Area Network | Network spanning a large geographic area (such as connecting multiple offices or the internet itself). |

## Hardware, Wireless & Cabling

| Abbreviation | Full Term | Meaning / Context |
| :--- | :--- | :--- |
| **BSSID / ESSID / SSID** | Basic / Extended / Service Set Identifier | Wi-Fi network identifiers (SSID = network name; BSSID = specific AP radio MAC address). |
| **CSU/DSU** | Channel Service Unit / Data Service Unit | Legacy hardware interface connecting a router to a leased WAN circuit (e.g., T1). |
| **EMI / RFI** | Electromagnetic / Radio Frequency Interference | External electrical or wireless noise that degrades copper cable or Wi-Fi signals. |
| **LC / SC / ST** | Lucent / Subscriber / Straight Tip | Common fiber-optic cable connector types. |
| **MIMO / MU-MIMO** | (Multi-User) Multiple Input, Multiple Output | Wireless antenna technology allowing simultaneous streams to one or multiple devices. |
| **MMF / SMF** | Multimode / Single-mode Fiber | Fiber-optic cabling types (MMF = shorter distances/LED; SMF = long distances/laser). |
| **NIC** | Network Interface Card | Physical or virtual hardware interface connecting a device to a network. |
| **OFDMA** | Orthogonal Frequency-Division Multiple Access | Wi-Fi 6+ modulation that divides channels so multiple devices transmit simultaneously. |
| **RADIUS / TACACS+** | Remote Auth Dial-In User / Terminal Access Controller | Centralized AAA protocols used to authenticate network/Wi-Fi users and administrators. |
| **RJ-11 / RJ-45** | Registered Jack 11 / 45 | Standard modular connectors for telephone (RJ-11) and Ethernet twisted-pair cabling (RJ-45). |
| **SFP / QSFP** | (Quad) Small Form-factor Pluggable | Hot-swappable transceiver modules used in switches/routers for fiber or copper uplinks. |
| **UTP / STP** | Unshielded / Shielded Twisted Pair | Copper Ethernet cable categories (Cat5e/6/6a), with or without internal foil/braid shielding. |
| **WPA2 / WPA3** | Wi-Fi Protected Access 2 / 3 | Modern wireless encryption standards (AES/CCMP for WPA2; SAE/GCMP for WPA3). |

## Security, Cryptography & Threat Intelligence

| Abbreviation | Full Term | Meaning / Context |
| :--- | :--- | :--- |
| **AAA** | Authentication, Authorization, Accounting | Security framework controlling who can access resources, what they can do, and logging their actions. |
| **ACL** | Access Control List | Ordered set of rules on a router, switch, or firewall that permits or denies traffic. |
| **AES / DES / 3DES** | Advanced / (Triple) Data Encryption Standard | Symmetric block ciphers (AES is the modern standard; DES/3DES are deprecated). |
| **APT** | Advanced Persistent Threat | Long-term, stealthy, targeted attack typically carried out by well-funded or nation-state actors. |
| **ARP Spoofing / DoS / DDoS** | Denial of Service / Distributed DoS | Flooding or disrupting availability (DDoS uses multiple compromised hosts/botnets). |
| **CA** | Certificate Authority | Trusted organization that issues, signs, and revokes digital certificates within a PKI. |
| **CIA** | Confidentiality, Integrity, Availability | The core triad of information security objectives. |
| **CSRF / XSS / SQLi** | Cross-Site Request Forgery / Cross-Site Scripting / SQL Injection | Common web application vulnerabilities targeting sessions, browsers, or databases. |
| **CTI** | Cyber Threat Intelligence | Evidence-based knowledge about threats, adversaries, and TTPs used to inform security decisions. |
| **CVSS / CVE** | Common Vulnerability Scoring System / Exposures | Standardized vulnerability IDs (CVE) and severity scores from 0.0–10.0 (CVSS). |
| **DKIM / SPF** | DomainKeys Identified Mail / Sender Policy Framework | DNS-based email authentication records that verify sender identity (paired with DMARC). |
| **DLP** | Data Loss Prevention | Controls that detect and prevent sensitive data from leaving a network or endpoint. |
| **DMARC** | Domain-based Message Authentication, Reporting, and Conformance | Email authentication policy built on SPF and DKIM to prevent domain spoofing and phishing. |
| **DMZ** | Demilitarized Zone | Isolated network segment hosting public-facing servers (web, mail) separate from the internal LAN. |
| **EAP / PEAP** | (Protected) Extensible Authentication Protocol | Authentication frameworks used in 802.1X enterprise Wi-Fi and VPNs. |
| **EDR** | Endpoint Detection and Response | Agent-based security tool that monitors endpoints for suspicious behavior and supports containment. |
| **FIM** | File Integrity Monitoring | Tool that detects unauthorized changes to critical OS/system files via cryptographic hashes. |
| **HIDS / NIDS** | Host-based / Network-based IDS | Distinguishes whether intrusion detection runs on an individual endpoint or a network tap. |
| **HMAC / SHA / MD5** | Hash-based MAC / Secure Hash Algorithm / Message Digest 5 | Integrity/hashing algorithms (SHA-256/SHA-3 are current; MD5 and SHA-1 are deprecated). |
| **HSM / TPM** | Hardware Security Module / Trusted Platform Module | Physical/onboard crypto chips for storing encryption keys and enabling full-disk encryption. |
| **IAM / PAM** | Identity & Access / Privileged Access Management | Controls for managing standard user identities (IAM) and high-privilege admin accounts (PAM). |
| **IDS** | Intrusion Detection System | Passive security tool that monitors network or host traffic for suspicious activity and generates alerts. |
| **IOC** | Indicator of Compromise | Forensic artifacts (IPs, file hashes, domains) that suggest a system may have been breached. |
| **IPS** | Intrusion Prevention System | Inline security tool that monitors traffic and actively blocks or drops malicious activity in real time. |
| **IPsec (AH / ESP)** | IP Security (Auth Header / Encapsulating Security Payload) | Suite securing IP traffic in VPNs (AH = integrity/auth; ESP = encryption + integrity). |
| **JWT / OAuth / SAML** | JSON Web Token / Open Auth / Security Assertion Markup | Modern web authentication, authorization, and Single Sign-On (SSO) standards. |
| **KMS** | Key Management Service | System responsible for generating, rotating, and storing cryptographic keys. |
| **MAC / DAC / RBAC / ABAC** | Mandatory / Discretionary / Role- / Attribute-Based Access Control | Access control models governing how permissions are assigned and enforced. |
| **MFA** | Multi-Factor Authentication | Requires two or more distinct verification factors (something you know, have, or are). |
| **MITM (On-Path)** | Man-in-the-Middle (On-Path Attack) | Attack intercepting or altering communication between two parties without their knowledge. |
| **NGFW / UTM** | Next-Gen Firewall / Unified Threat Management | Consolidated perimeter appliances combining firewalling, IPS, VPN, and content filtering. |
| **OSINT** | Open-Source Intelligence | Intelligence gathered from publicly available sources (websites, records, social media). |
| **PKI / CRL / OCSP** | Certificate Revocation List / Online Cert Status Protocol | Mechanisms for checking whether a digital certificate has been revoked before expiration. |
| **RAT** | Remote Access Trojan | Malware granting an attacker covert remote control over a compromised machine. |
| **RBAC** | Role-Based Access Control | Assigns permissions based on a user’s job role rather than individual identity. |
| **RSA / ECC / DH** | Rivest–Shamir–Adleman / Elliptic Curve / Diffie-Hellman | Asymmetric encryption and key-exchange algorithms. |
| **SD-WAN / SASE** | Software-Defined WAN / Secure Access Service Edge | Cloud-delivered networking and security architecture replacing legacy hub-and-spoke WANs. |
| **SIEM** | Security Information and Event Management | Centralized platform that aggregates, correlates, and alerts on log data. |
| **SOAR** | Security Orchestration, Automation, and Response | Platform that automates repetitive incident-response playbooks and alert enrichment across tools. |
| **SOC** | Security Operations Center | Centralized team that monitors, detects, investigates, and responds to security incidents. |
| **SSL** | Secure Sockets Layer | Legacy cryptographic protocol for securing network traffic (superseded by TLS, though the term is still widely used). |
| **SSO** | Single Sign-On | Authentication allowing one login to access multiple integrated applications. |
| **VPN** | Virtual Private Network | Creates an encrypted tunnel over an untrusted network (like the internet) to protect traffic and extend private network access. |
| **WAF** | Web Application Firewall | Filters and blocks HTTP/HTTPS application-layer attacks (such as SQL injection and XSS). |
| **XDR / MDR** | Extended / Managed Detection and Response | XDR correlates telemetry across endpoint/network/cloud; MDR adds outsourced 24/7 monitoring. |

## Governance, Risk, Business Continuity & Compliance

| Abbreviation | Full Term | Meaning / Context |
| :--- | :--- | :--- |
| **ALE / ARO / SLE** | Annualized Loss Expectancy / Rate of Occurrence / Single Loss | Quantitative risk math formulas (`ALE = SLE × ARO`). |
| **BCP / DRP** | Business Continuity / Disaster Recovery Plan | BCP keeps business operations running; DRP restores IT systems after an outage. |
| **BYOD / COPE / CYOD** | Bring / Corporate-Owned, Personally Enabled / Choose Your Own Device | Mobile device management (MDM) deployment models. |
| **DPA / NDA / SLA / MOU** | Data Processing / Non-Disclosure / Service Level / Memo of Understanding | Key legal and vendor agreements outlining privacy, confidentiality, uptime, and expectations. |
| **GDPR / HIPAA / PCI DSS** | General Data Protection / Health Insurance Portability / Payment Card | Major regulatory and industry compliance frameworks. |
| **GRC** | Governance, Risk, and Compliance | Discipline aligning IT security with business policies, risk appetite, and regulations. |
| **MTBF / MTTR** | Mean Time Between Failures / Mean Time to Repair | Reliability metrics measuring hardware lifespan (MTBF) and recovery speed (MTTR). |
| **NIST / ISO 27001** | National Institute of Standards & Tech / ISO Security Standard | Widely adopted cybersecurity control and risk management frameworks. |
| **RPO / RTO** | Recovery Point / Recovery Time Objective | Maximum tolerable data loss measured in time (RPO) and max tolerable downtime (RTO). |
| **UPS / PDU** | Uninterruptible Power Supply / Power Distribution Unit | Rack/backup battery power (UPS) and multi-outlet rack power strips (PDU). |
| **ZTNA / ZTA** | Zero Trust Network Access / Architecture | Security model assuming no implicit trust based on network location ("never trust, always verify"). |