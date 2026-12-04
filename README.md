# Capture the Flag (CTF) -  

## Overview

This repository documents my hands-on experience participating in Capture the Flag (CTF) cybersecurity competitions, applying offensive and defensive security techniques to simulated real-world security challenges.

As a Senior Cybersecurity Engineer, I leverage CTF competitions to strengthen my technical expertise in penetration testing, digital forensics, incident response, reverse engineering, cryptography, and application security.

These challenges required technical research, analytical thinking, custom scripting, vulnerability exploitation, and structured investigative methodologies.

## Objectives

- Strengthen offensive and defensive cybersecurity capabilities.
- Identify and exploit vulnerabilities within controlled environments.
- Reverse engineer compiled applications and obfuscated code.
- Conduct forensic investigations and analyze suspicious activity.
- Develop custom scripts to automate security analysis.
- Improve cryptographic analysis and password recovery techniques.

## Challenge Categories

| Category | Technical Focus |
|---|---|
| Digital Forensics | Evidence extraction, artifact analysis, file recovery |
| Incident Response | Attack reconstruction, data exfiltration investigations |
| Reverse Engineering | Binary analysis, bytecode decompilation, application logic |
| Cryptography | Encryption, encoding, XOR, cryptographic weaknesses |
| Password Cracking | Hash identification, dictionary, rule-based, and mask attacks |
| Web Application Security | Directory traversal, API analysis, JWT inspection |
| Network Security | Packet analysis, service enumeration, protocol analysis |
| Threat Hunting | Anomaly detection, log analysis, event correlation |
| OSINT | Public information gathering and investigative research |
| Security Automation | Custom scripting and automated data processing |

## Technical Environment

- **Operating Systems:** Kali Linux, Windows 10, virtualized Linux environments.
- **Programming and Scripting:** Python, Bash, PowerShell, JavaScript, SQL, and Assembly.
- **Password Recovery:** John the Ripper, Hashcat, MDXfind, RockYou.
- **Reverse Engineering:** GDB, Pwndbg, Objdump, Pycdc, Decompyle3.
- **Network Analysis:** Nmap, Wireshark, SMBClient, cURL.
- **Forensics and Cryptography:** CyberChef, SQLite, 7-Zip, LibreOffice.

## Challenge Experience

### Digital Forensics and Incident Response

Conducted forensic investigations involving application logs, authentication records, encrypted documents, network captures, and system artifacts.

- Reconstructed attack timelines using web server access logs.
- Identified suspicious IP addresses, user agents, and HTTP requests.
- Investigated unauthorized file access and potential data exfiltration.
- Correlated authentication sessions with network activity.
- Extracted and analyzed protected forensic artifacts.

### Password Cracking and Hash Analysis

Investigated password hashes and encrypted files using dictionary attacks, rule-based mutations, targeted masks, and password complexity filtering.

- Analyzed NTLM, MD5, SHA-256 Crypt, Tiger, HAVAL, and RIPEMD hashes.
- Extracted password hashes from encrypted ZIP archives, Microsoft Office documents, and KeePass databases.
- Recovered passwords using John the Ripper and investigated GPU-accelerated recovery with Hashcat.
- Reconstructed a Base64-encoded AES-256 ZIP archive and recovered its password.
- Identified additional encryption protecting an embedded Microsoft Office document.

### Reverse Engineering

Analyzed compiled applications to identify hidden functionality, validation mechanisms, and security weaknesses.

- Disassembled 64-bit ELF executables and analyzed assembly instructions.
- Examined memory, registers, function offsets, and application control flow using GDB and Pwndbg.
- Analyzed position-independent executables and compiled Python bytecode.
- Reconstructed application logic and reversed XOR-based validation mechanisms to recover expected input.

### Cryptography and Encoding

Analyzed encrypted and encoded messages to identify underlying transformations and recover plaintext information.

- Investigated Base64, XOR, ROT13, Morse code, and A1Z26.
- Reversed multi-layer encoding and obfuscation mechanisms.
- Examined reused encryption logic and incomplete ciphertext.
- Identified cryptographic weaknesses and insecure validation implementations.

### Web Application Security

Investigated web applications and APIs for insecure configurations, improper input validation, and potential vulnerabilities.

- Identified directory traversal vulnerabilities in Node.js and Express applications.
- Analyzed HTTP requests, application endpoints, and request parameters.
- Examined JSON Web Tokens and application databases.
- Investigated information disclosure and DNS-over-HTTPS implementations.

### Network Security and Traffic Analysis

Performed network reconnaissance and packet analysis to identify exposed services, communication patterns, and security artifacts.

- Enumerated network services using Nmap and SMBClient.
- Analyzed TCP, UDP, IPv4, and IPv6 traffic.
- Investigated SMB, SSH, DNS, NTP, and broadcast communications.
- Identified application-specific ports, MAC addresses, and hardware vendors.

### Threat Hunting and Log Analysis

Applied investigative methodologies to identify anomalous activity and potential indicators of compromise.

- Analyzed authentication and application logs.
- Identified suspicious sessions and unauthorized data transfers.
- Correlated user identities, source IP addresses, and network activity.
- Reconstructed suspicious activity and investigated potential insider threats.

### Security Automation and Scripting

Developed custom scripts and command-line workflows to improve investigative efficiency and repeatability.

- Parsed structured and unstructured security logs.
- Automated cryptographic transformations and password candidate filtering.
- Reconstructed application validation algorithms.
- Calculated data transfer statistics and extracted security artifacts.

## Investigation Methodology

| Phase | Description |
|---|---|
| Reconnaissance | Identify available information, technologies, and attack surfaces. |
| Enumeration | Discover relevant services, files, and security artifacts. |
| Analysis | Examine application logic, configurations, and evidence. |
| Exploitation | Validate identified weaknesses within controlled environments. |
| Automation | Develop scripts to improve efficiency and repeatability. |
| Verification | Validate findings and recovered information. |
| Documentation | Record technical findings and investigative methodologies. |

## Professional Development

CTF competitions complement my professional experience in cloud security, application security, security engineering, digital forensics, incident response, and threat hunting.

These exercises strengthen my ability to approach security challenges from both offensive and defensive perspectives, supporting my continued development in penetration testing, vulnerability research, and advanced security engineering.

### Areas of Continued Development

- Advanced binary exploitation and exploit development
- Cloud and container penetration testing
- Active Directory security
- Advanced web application exploitation
- Malware analysis
- Adversary emulation
- Automated security testing

# Score Report

#### https://s3.us-east-1.amazonaws.com/user-data.production.cyberskyline.com/reports/6a8df16e0c4a4b0cce4c8380/VA1FACHU4WCG.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAUDF4ZW3OYCTQP3HR%2F20261204%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261204T220758Z&X-Amz-Expires=600&X-Amz-Signature=159e2ac0932715f9ce6686cae96865052d78f1e0b23788b18c13a4f1d3f9833d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject

## Conclusion

This repository serves as an ongoing record of my practical cybersecurity experience, technical research, and professional development. Through hands-on CTF challenges, I continue to expand my offensive security capabilities while strengthening the defensive methodologies necessary to identify, investigate, and mitigate complex security threats.
