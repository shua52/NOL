# Network Ports Cheat Sheet

## Well-Known Ports (0–1023)

| Port          | Protocol           | Transport | Description                                         |
| :------------ | :----------------- | :-------- | :-------------------------------------------------- |
| **20 / 21**   | [[FTP]]            | TCP       | File Transfer Protocol (21 = control, 20 = data)    |
| **22**        | [[SSH]] / [[SFTP]] | TCP       | Secure Shell / Secure File Transfer                 |
| **23**        | [[Telnet]]         | TCP       | Insecure remote command-line access                 |
| **25**        | [[SMTP]]           | TCP       | Simple Mail Transfer Protocol (sending mail)        |
| **53**        | [[DNS & DCHP]]     | TCP / UDP | Domain Name System (resolves names to IPs)          |
| **67 / 68**   | [[DHCP]]           | UDP       | Dynamic Host Configuration Protocol (assigns IPs)   |
| **69**        | [[TFTP]]           | UDP       | Trivial File Transfer Protocol                      |
| **80**        | [[HTTP]]           | TCP       | Hypertext Transfer Protocol (unencrypted web)       |
| **110**       | [[POP3]]           | TCP       | Post Office Protocol v3 (retrieve/remove email)     |
| **119**       | [[NNTP]]           | TCP       | Network News Transfer Protocol                      |
| **123**       | [[NTP]]            | UDP       | Network Time Protocol                               |
| **135**       | [[MSRPC]]          | TCP       | Microsoft RPC Endpoint Mapper                       |
| **137–139**   | [[NetBIOS]]        | TCP / UDP | NetBIOS Name / Datagram / Session Services          |
| **143**       | [[IMAP]]           | TCP       | Internet Message Access Protocol (sync email)       |
| **161 / 162** | [[SNMP]]           | UDP       | Simple Network Management Protocol                  |
| **389**       | [[LDAP]]           | TCP / UDP | Lightweight Directory Access Protocol               |
| **443**       | [[HTTPS]]          | TCP       | HTTP over SSL/TLS (encrypted web)                   |
| **445**       | [[SMB]]            | TCP       | Server Message Block (Windows file/printer sharing) |
| **514**       | [[Syslog]]         | UDP       | System Logging Protocol                             |
| **636**       | [[LDAPS]]          | TCP / UDP | LDAP over SSL/TLS                                   |

## Registered Ports (1024–49151)

| Port            | Protocol               | Transport | Description                               |                 |
| :-------------- | :--------------------- | :-------- | :---------------------------------------- | --------------- |
| **1080**        | [[SOCKS]]              | TCP       | SOCKS Proxy                               |                 |
| **1194**        | [[OpenVPN]]            | TCP / UDP | OpenVPN Tunneling                         |                 |
| **1433**        | (MySQL)[[Sql General]] | TCP       | Microsoft SQL Server Database             |                 |
| **1521**        | [[Oracle Database      | Oracle]]  | TCP                                       | Oracle Database |
| **2049**        | [[NFS]]                | TCP / UDP | Network File System                       |                 |
| **3128**        | [[Squid Proxy          | Squid]]   | TCP                                       | Squid Web Proxy |
| **3306**        | [[MySQL]]              | TCP       | MySQL Database                            |                 |
| **3389**        | [[RDP]]                | TCP / UDP | Remote Desktop Protocol                   |                 |
| **5432**        | [[PostgreSQL]]         | TCP       | PostgreSQL Database                       |                 |
| **5900**        | [[VNC]]                | TCP       | Virtual Network Computing (Remote Screen) |                 |
| **6379**        | [[Redis]]              | TCP       | Redis In-Memory Data Store                |                 |
| **8080**        | [[HTTP]]-Alt           | TCP       | Alternative HTTP / Web Proxy              |                 |
| **9042**        | [[Cassandra]]          | TCP       | Apache Cassandra NoSQL Database           |                 |
| **9200 / 9300** | [[Elasticsearch]]      | TCP       | Elasticsearch Search / Analytics          |                 |
| **27017**       | [[MongoDB]]            | TCP       | MongoDB NoSQL Database                    |                 |

## Port Ranges Overview

* **0 – 1023:** Well-Known Ports (System and core network services)
* **1024 – 49151:** Registered Ports (Vendor and application-specific services)
* **49152 – 65535:** Dynamic / Private Ports (Client-side ephemeral ports)
