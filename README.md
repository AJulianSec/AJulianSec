# Adrià Julián

🌐 **English** · [Español](README.es.md)

IT support and networking technician in training (CFGS ASIR, cybersecurity profile), based in Barcelona. I did an eight-month internship at an IT services company working with Fortinet, UniFi, VPN and Wi-Fi. Outside of it I build network and security labs and write small Python tools.

**Looking for a part-time job** in IT support, networking or cybersecurity, in Barcelona or remote.

[Website](https://www.adriajulian.com/) · [LinkedIn](https://www.linkedin.com/in/adriajulian/) · [Credly](https://www.credly.com/users/adria-julian) · [Hack The Box](https://app.hackthebox.com/public/users/2290746)

## Projects

**[Nodo](https://github.com/AJulianSec/nodo-assistant)**: Python, FastAPI, Next.js, RAG
A local AI assistant for networking and security, built on an open model (Qwen3.5 9B in LM Studio); I did not train the model, I built the system around it. From one sentence it designs a CCNA lab for Packet Tracer: the model fills in a short intent and deterministic code builds and validates the network (one real example: 51 devices, 71 links, 2,039 IOS lines, no errors). Hybrid search (BM25 + embeddings) over my own notes, subnet tools, defences against prompt injection, DNS rebinding and CSRF. 151 tests, CodeQL and a step-by-step guide in Spanish and English.

<img src="assets/demos/nodo.gif" alt="Nodo generating a CCNA lab in its web interface" width="640">

**[Enterprise Network Lab](https://github.com/AJulianSec/enterprise-network-lab-cisco)**: Cisco IOS, Packet Tracer
A school network with dual ISPs, two edge routers, three layer-3 core switches running OSPF and LACP EtherChannel, and 11 access switches across 18 VLANs. Management goes through SSH v2, with RADIUS login on the access switches; access ports use DHCP snooping and port-security. The repo has the configs for all 16 devices, a hardening review that lists what is still missing (such as working HSRP redundancy) and a CI check that blocks unredacted passwords.

<img src="assets/demos/enterprise-network.png" alt="Packet Tracer topology of the enterprise network lab" width="640">

**[SentinelScan](https://github.com/AJulianSec/SentinelScan)**: Python, asyncio
A TCP/UDP port scanner for authorized environments. It grabs service banners (decoding binary ones such as the MySQL handshake), can actively probe HTTP, TLS, RDP and SMB to identify silent services, matches them against a local vulnerability database and writes TXT, JSON, CSV and HTML reports. It finds the same open ports as Nmap in a side-by-side test, writes one-event-per-line output for Wazuh or Elastic, and the README covers how defenders detect a scan. Tests run in GitHub Actions.

<img src="assets/demos/sentinelscan.gif" alt="SentinelScan scanning demo services and opening its HTML report" width="640">

<sub>Real scan of my own machine, with demo services started for the recording.</sub>

**[CyberShield Encryptor](https://github.com/AJulianSec/CyberShield-BlueTeam-Tool)**: Python, cryptography
A password analyser that rates passwords the way attackers crack them (zxcvbn plus Spanish wordlists, realistic attack vs. pure brute force), and AES-GCM text and file encryption (PBKDF2, 600,000 iterations). It also checks Have I Been Pwned without sending the password (k-anonymity). GUI and CLI in English and Spanish, with tests and Windows builds with SHA-256 checksums from GitHub Actions.

<img src="assets/demos/cybershield.gif" alt="CyberShield rating two passwords and encrypting a text with AES-256" width="640">

**[SysLab](https://syslab.adriajulian.com/)**: Linux, Bash
A learning lab for Linux administration, networking, services, permissions and logs.

<img src="assets/demos/syslab.gif" alt="SysLab website: home page, subnet calculator and troubleshooting section" width="640">

> **In progress:** an academic infrastructure project covering networking, identity, web, database and security services. It will be published when it is finished.

## Experience

**Network technician (internship)**, IT services company, Nov 2025 to Jun 2026

- Diagnosed and followed up user, connectivity and network incidents for several clients.
- Configured and managed security policies on Fortinet FortiGate firewalls.
- Set up UniFi and Fortinet access points and helped with Wi-Fi segmentation.
- Supported IPsec/SSL VPN configuration and remote-access checks.
- Configured and troubleshot Cisco switches, VLANs and basic routing.

## Tools I have used

- **Networking:** FortiGate, Sophos, pfSense, UniFi, Cisco IOS, IPsec/SSL VPN, VLANs
- **Security:** Wazuh, Elastic, Wireshark, Nmap, Burp Suite, Metasploit, Kali Linux
- **Systems:** Linux (Red Hat, Ubuntu), Windows Server, Active Directory, VMware, Proxmox
- **Code and data:** Python, Bash, Git, GitHub Actions, MySQL, MariaDB, PostgreSQL, Oracle

## Certifications

Cisco CCST Cybersecurity · Cisco CCST Networking · Cisco CCST IT Support · Fortinet Cybersecurity Associate · Fortinet Cybersecurity Fundamentals · AWS Application Networking Demonstrated · Pearson IT Specialist: Device & Management · Microsoft MOS Expert (Excel, Word, Access 2019)

Credentials: [Credly](https://www.credly.com/users/adria-julian).

## Education

- CFGS ASIR, cybersecurity profile, CEV, 2025 to present
- CFGM SMX (Computer Systems and Networks), CEV, 2023 to 2025
- Cybersecurity and Ethical Hacking course, BIG school, Mar 2026
- Python Essentials 2 (Jan 2026) and Python Fundamentals 1 (Dec 2025), Cisco Networking Academy

## Practice platforms

[Hack The Box](https://app.hackthebox.com/public/users/2290746) (@ghosthut) · [TryHackMe](https://tryhackme.com/p/adriaJulian) (@adriaJulian) · [CyberDefenders](https://cyberdefenders.org/p/Adriajuliansuria/)
