# Personal Cybersecurity Lab – Task 2

## Project Overview

This project demonstrates the development of a personal cybersecurity lab using VMware Workstation, Kali Linux, and Ubuntu Server. The lab provides an isolated environment for practicing network scanning, web application security testing, and network traffic analysis.

## Objectives

- Build an isolated cybersecurity lab.
- Configure NAT and Host-Only networking.
- Install Docker on Ubuntu Server.
- Deploy OWASP Juice Shop.
- Perform network scanning and traffic analysis.
- Inspect HTTP requests using Burp Suite.

## Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtualization | VMware Workstation |
| Attacker Machine | Kali Linux |
| Target Machine | Ubuntu Server 24.04.5 LTS |
| Container Platform | Docker |
| Vulnerable Application | OWASP Juice Shop |

## Network Configuration

| Machine | Interface | IP Address |
|---|---|---|
| Kali Linux | NAT (eth0) | 192.168.64.128 |
| Kali Linux | Host-Only (eth1) | 192.168.153.131 |
| Ubuntu Server | NAT (ens33) | 192.168.64.140 |
| Ubuntu Server | Host-Only (ens37) | 192.168.153.130 |

## Tools Used

- **Kali Linux:** Security testing environment.
- **Ubuntu Server:** Target machine.
- **VMware Workstation:** Virtualization.
- **Docker:** Container management.
- **OWASP Juice Shop:** Vulnerable web application.
- **Nmap:** Network and port scanning.
- **Burp Suite:** HTTP request inspection.
- **Wireshark:** Network traffic analysis.

## Implementation

1. Created Kali Linux and Ubuntu Server virtual machines.
2. Configured NAT and Host-Only network adapters.
3. Installed Docker on Ubuntu Server.
4. Deployed OWASP Juice Shop using Docker.
5. Tested connectivity between Kali Linux and Ubuntu Server.
6. Performed Nmap port scanning.
7. Captured HTTP requests using Burp Suite.
8. Analyzed network traffic using Wireshark.

## OWASP Juice Shop Access

Lab URL:

`http://192.168.153.130:3000

## Project Evidence

The repository contains screenshots documenting:

- Virtual machine setup.
- Network configuration.
- Connectivity testing.
- Docker installation and Juice Shop deployment.
- Nmap scanning.
- Burp Suite HTTP inspection.
- Wireshark traffic analysis.

## Learning Outcomes

- Virtual machine configuration and network isolation.
- Linux server administration.
- Docker installation and container deployment.
- Network scanning and service identification.
- Web application traffic inspection.
- Network packet analysis.

## Disclaimer

This lab was created for educational and authorized cybersecurity testing purposes. All testing was performed within a controlled lab environment.

## Project Author

Cybersecurity Analyst Intern  
Maincrafts Technology – Task 2
