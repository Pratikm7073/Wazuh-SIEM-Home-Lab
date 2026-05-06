# Enterprise SIEM & Automated Incident Response Lab

**Author:** Pratik More

## 🎯 Project Objective
Designed and deployed a local Security Information and Event Management (SIEM) environment to simulate real-world cyber threats, aggregate endpoint logs, and execute automated incident response. This project demonstrates practical capabilities in threat monitoring, log analysis, and defensive engineering within a multi-OS environment. 

## 🛠️ Technology Stack & Architecture
* **SIEM Manager:** Wazuh (Open-Source Security Platform)
* **Virtualization:** Oracle VirtualBox (NAT Network with Port Forwarding)
* **Endpoints Monitored:** Ubuntu 26.04 (Linux), Windows 10 Pro
* **Frameworks:** MITRE ATT&CK
* **Scripting/CLI:** PowerShell, Bash, XML (Configuration)

![VirtualBox Architecture](3VMs.PNG)

## 🔍 Key Capabilities Demonstrated 

### 1. Endpoint Security Monitoring
* Successfully deployed and configured Wazuh agents across both Windows and Linux virtual machines.
* Established secure, encrypted communication tunnels between endpoint agents and the centralized SIEM manager for real-time log ingestion.

![Wazuh Agents Dashboard](Agents%20dashboard.PNG)

### 2. Threat Detection & Log Analysis
* Simulated a malicious threat actor by launching an SSH Brute Force attack against the Linux server endpoint.
* Utilized the Wazuh dashboard to hunt for Indicators of Compromise (IoCs), identifying and analyzing repeated `sshd: authentication failed` logs.
* Correlated raw event data to industry-standard threat models, specifically identifying the attack under the **MITRE ATT&CK Framework (T1110 - Brute Force)**.

![MITRE ATT&CK Dashboard](dashboard.PNG)
![Threat Hunting Results](results.PNG)

### 3. Automated Incident Response (Active Response)
* Engineered custom detection logic within the SIEM manager's `ossec.conf` file to elevate defensive capabilities from passive monitoring to active mitigation.
* Configured an **Active Response** script triggered by specific rule IDs (Rules 5710 & 5712).
* Demonstrated automated remediation: Upon detecting multiple failed SSH login attempts within a specific time window, the SIEM automatically commanded the Linux endpoint to modify its local firewall and dynamically drop/ban the attacker's IP address. 

![Active Response Log](firewall-drop.PNG)
