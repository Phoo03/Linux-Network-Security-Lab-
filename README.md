# System and Network Programming: Linux Infrastructure Project

### IE2012 | SLIIT | Cyber Security

A comprehensive technical documentation project focused on the end-to-end deployment, configuration, and hardening of a Linux-based network infrastructure. This project covers everything from initial virtualization to advanced server management and system debugging. 

---

## 🚀 Project Scope

This project serves as a hands-on implementation guide for establishing a secure, fully functional Linux environment. It demonstrates proficiency in core system administration tasks, including network protocol configuration, security policy enforcement, and automated task management. 

---

## 🛠️ Core Technical Components

### 1. Virtualization & OS Deployment

* 
**Hypervisor Setup:** Step-by-step documentation for installing and configuring **VMware Workstation** and **Oracle VM VirtualBox**. 


* 
**Linux Distribution:** Deployment and partitioning of **Ubuntu** (LTS) and **Kali Linux**, including GRUB boot loader installation and user privilege (Sudo) configuration. 



### 2. Network Infrastructure Services

Detailed configuration of the "Big Three" essential network services:

* 
**DHCP (ISC-DHCP-Server):** Automated IP allocation, subnet masking, and gateway definitions via `dhcpd.conf`. 


* 
**DNS (BIND9):** Implementation of forward and reverse lookup zones, FQDN management, and syntax validation. 


* 
**NTP (systemd-timesyncd/Chrony):** Precise time synchronization across the network to ensure audit log accuracy. 



### 3. Security & Remote Management

* 
**SSH (Secure Shell):** Establishing encrypted remote access channels using cryptographic protocols. 


* 
**Firewall Engineering:** Using **iptables** and **ACLs** to filter traffic, including blocking unauthorized services (HTTP/Social Media) while permitting secure protocols (HTTPS). 



### 4. Application & Mail Services

* 
**Web Services:** Deployment and hardening of the **Apache2** web server, including firewall port 80/443 management. 


* 
**Mail Transfer Agents (MTA):** Configuration of **Postfix** for secure email routing and delivery. 



### 5. Automation & Debugging

* 
**Shell Scripting:** Development of automated maintenance scripts for log rotation, backups, and scheduled cleanup via **Cron jobs**. 


* 
**GDB (GNU Debugger):** Advanced system troubleshooting and file architecture analysis using Linux debugging tools. 



---

## 🚦 Configuration Quick-Start

### DHCP Installation

```bash
sudo apt update
sudo apt install isc-dhcp-server
# [cite_start]Edit /etc/dhcp/dhcpd.conf to define your IP range [cite: 64, 66]

```

### DNS Syntax Check

```bash
sudo named-checkconf
[cite_start]sudo named-checkzone mylab.local /etc/bind/zones/db.mylab.local [cite: 129]

```

---

## 👥 Contributors

* 
**Landage P.D** (IT23580626) 



---

**BSc (Hons) in Information Technology Specializing in Cyber Security**
