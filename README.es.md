# Adrià Julián

🌐 [English](README.md) · **Español**

Técnico de soporte IT y redes en formación (CFGS ASIR, perfil de ciberseguridad), en Barcelona. Hice ocho meses de prácticas en una empresa de servicios IT trabajando con Fortinet, UniFi, VPN y Wi-Fi. Por mi cuenta monto laboratorios de redes y seguridad y escribo pequeñas herramientas en Python.

**Busco trabajo a media jornada** en soporte IT, redes o ciberseguridad, en Barcelona o en remoto.

[Web](https://www.adriajulian.com/) · [LinkedIn](https://www.linkedin.com/in/adriajulian/) · [Credly](https://www.credly.com/users/adria-julian) · [Hack The Box](https://app.hackthebox.com/public/users/2290746)

## Proyectos

**[Nodo](https://github.com/AJulianSec/nodo-assistant)**: Python, FastAPI, Next.js, RAG
Asistente de IA local para redes y seguridad, construido sobre un modelo abierto (Qwen3.5 9B en LM Studio); el modelo no lo he entrenado yo, he construido el sistema que lo rodea. A partir de una frase diseña un laboratorio CCNA para Packet Tracer: el modelo rellena una intención breve y código determinista construye y valida la red (un ejemplo real: 51 equipos, 71 enlaces, 2039 líneas IOS, sin errores). Búsqueda híbrida (BM25 + embeddings) en mis apuntes, herramientas de subredes y defensas contra prompt injection, DNS rebinding y CSRF. 151 tests, CodeQL y una guía paso a paso en español e inglés.

<img src="assets/demos/nodo.gif" alt="Nodo generando un laboratorio CCNA en su interfaz web" width="640">

**[Laboratorio de red empresarial](https://github.com/AJulianSec/enterprise-network-lab-cisco)**: Cisco IOS, Packet Tracer
Red de un centro educativo con dos ISP, dos routers de borde, tres switches de núcleo de capa 3 con OSPF y EtherChannel LACP, y 11 switches de acceso repartidos en 18 VLAN. La gestión va por SSH v2, con login RADIUS en los switches de acceso; los puertos de acceso usan DHCP snooping y port-security. El repositorio incluye las configuraciones de los 16 equipos, una revisión de hardening que enumera lo que falta (como una redundancia HSRP que funcione) y una comprobación en CI que bloquea contraseñas sin tapar.

<img src="assets/demos/enterprise-network.png" alt="Topología en Packet Tracer del laboratorio de red empresarial" width="640">

**[SentinelScan](https://github.com/AJulianSec/SentinelScan)**: Python, asyncio
Escáner de puertos TCP/UDP para entornos autorizados. Captura los banners de los servicios (y decodifica los binarios, como el saludo de MySQL), puede sondear HTTP, TLS, RDP y SMB para identificar servicios silenciosos, los compara con una base de datos local de vulnerabilidades y genera informes TXT, JSON, CSV y HTML. En una prueba comparativa encuentra los mismos puertos abiertos que Nmap, escribe un evento por línea para Wazuh o Elastic, y el README explica cómo se detecta un escaneo desde la defensa. Los tests se ejecutan en GitHub Actions.

<img src="assets/demos/sentinelscan.gif" alt="SentinelScan escaneando servicios de prueba y abriendo su informe HTML" width="640">

<sub>Escaneo real de mi propio equipo, con servicios de prueba levantados para la grabación.</sub>

**[CyberShield Encryptor](https://github.com/AJulianSec/CyberShield-BlueTeam-Tool)**: Python, cryptography
Analizador que puntúa las contraseñas según cómo las rompe un atacante (zxcvbn más diccionarios en español, ataque realista frente a fuerza bruta pura) y cifrado AES-GCM de texto y archivos (PBKDF2, 600 000 iteraciones). También consulta Have I Been Pwned sin enviar la contraseña (k-anonimato). Interfaz gráfica y línea de comandos en español e inglés, con tests y ejecutables de Windows con sumas SHA-256 generados en GitHub Actions.

<img src="assets/demos/cybershield.gif" alt="CyberShield evaluando dos contraseñas y cifrando un texto con AES-256" width="640">

**[SysLab](https://syslab.adriajulian.com/)**: Linux, Bash
Laboratorio para aprender administración de Linux, redes, servicios, permisos y logs.

<img src="assets/demos/syslab.gif" alt="Web de SysLab: portada, calculadora de subredes y sección de problemas" width="640">

> **En curso:** un proyecto académico de infraestructura con servicios de red, identidad, web, base de datos y seguridad. Se publicará cuando esté terminado.

## Experiencia

**Técnico de redes (prácticas)**, empresa de servicios IT, de noviembre de 2025 a junio de 2026

- Diagnóstico y seguimiento de incidencias de usuarios, conectividad y red de varios clientes.
- Configuración y gestión de políticas de seguridad en firewalls Fortinet FortiGate.
- Instalación de puntos de acceso UniFi y Fortinet y apoyo en la segmentación Wi-Fi.
- Apoyo en la configuración de VPN IPsec/SSL y comprobaciones de acceso remoto.
- Configuración y resolución de problemas en switches Cisco, VLAN y routing básico.

## Herramientas que he usado

- **Redes:** FortiGate, Sophos, pfSense, UniFi, Cisco IOS, VPN IPsec/SSL, VLAN
- **Seguridad:** Wazuh, Elastic, Wireshark, Nmap, Burp Suite, Metasploit, Kali Linux
- **Sistemas:** Linux (Red Hat, Ubuntu), Windows Server, Active Directory, VMware, Proxmox
- **Código y datos:** Python, Bash, Git, GitHub Actions, MySQL, MariaDB, PostgreSQL, Oracle

## Certificaciones

Cisco CCST Cybersecurity · Cisco CCST Networking · Cisco CCST IT Support · Fortinet Cybersecurity Associate · Fortinet Cybersecurity Fundamentals · AWS Application Networking Demonstrated · Pearson IT Specialist: Device & Management · Microsoft MOS Expert (Excel, Word, Access 2019)

Credenciales: [Credly](https://www.credly.com/users/adria-julian).

## Formación

- CFGS ASIR, perfil de ciberseguridad, CEV, de 2025 a la actualidad
- CFGM SMX (Sistemas Microinformáticos y Redes), CEV, de 2023 a 2025
- Curso de Ciberseguridad y Hacking Ético, BIG school, marzo de 2026
- Python Essentials 2 (enero de 2026) y Python Fundamentals 1 (diciembre de 2025), Cisco Networking Academy

## Plataformas de práctica

[Hack The Box](https://app.hackthebox.com/public/users/2290746) (@ghosthut) · [TryHackMe](https://tryhackme.com/p/adriaJulian) (@adriaJulian) · [CyberDefenders](https://cyberdefenders.org/p/Adriajuliansuria/)
