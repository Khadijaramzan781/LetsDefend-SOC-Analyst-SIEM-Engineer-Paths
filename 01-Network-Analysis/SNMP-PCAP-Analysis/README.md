🔍 Lab Writeup: SNMP Network Traffic Analysis (`snmp.pcap`)

Module: Network Protocol & Traffic Analysis  
Platform: LetsDefend — SIEM Engineer Career Path  
Tools Used: Wireshark  

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/541dc1ce-4e56-4970-810e-bddadd94729c" />


 📋 1. Objective
The goal of this lab was to analyze captured SNMP (Simple Network Management Protocol) traffic inside `snmp.pcap` to understand how SNMP operates over UDP, identify insecure configurations (such as cleartext community strings), and extract actionable Indicators of Compromise (IoCs) for SIEM detection engineering.



 🛠️ 2. Investigation Walkthrough

 Step 1: Protocol Hierarchy & Traffic Overview
 Opened `snmp.pcap` in Wireshark.
 Checked Statistics > Protocol Hierarchy to confirm UDP traffic on standard SNMP ports (`161` for agent requests and `162` for traps).

 Step 2: Filtering SNMP Packets
 Applied the display filter `snmp` to isolate all SNMP packets from background network noise.
 Inspected packet details under the Simple Network Management Protocol layer in the packet details pane.

 Step 3: Analyzing SNMP Version & Community Strings
 SNMP Version: `[e.g., SNMPv1 / SNMPv2c]` (unencrypted protocol versions).
 Community String Discovered: `[e.g., public / private]` — transmitted in cleartext, allowing any network sniffer to read sensitive device configurations.
 PDU Types Observed: `[e.g., getrequest, getresponse, getnextrequest]`

 Step 4: Inspecting Queried OIDs (Object Identifiers)
 Expanded the `variablebindings` section to see what system information was requested or leaked (e.g., `sysDescr`, `sysName`, network interfaces, or routing tables).

<img width="1348" height="651" alt="image" src="https://github.com/user-attachments/assets/db6e2efd-4894-4e5f-a248-8bd7f0eb5e52" />

 🎯 3. Key Findings & IoCs

| Source IP (Manager/Scanner) | `192.168.216.1` |
| Destination IP (Agent/Target) | `192.168.216.131` |
| Protocol / Port | UDP / Port `161` |
| SNMP Version | ` v1 ` |
| Community String | ' public'
| Security Risk | Information Disclosure / Enumeration |



 🛡️ 4. SIEM Engineer Perspective (Detection & Remediation)

 How to Detect This in a SIEM (QRadar / Splunk / Wazuh)
As a SIEM Engineer, monitoring unencrypted SNMP traffic is critical to prevent network reconnaissance:
 Detection Logic: Trigger an alert when SNMPv1 or SNMPv2c traffic is detected using default community strings (`public` or `private`), or when SNMP requests originate from unauthorized/nonmanagement IP addresses.
 Sample SPL (Splunk):
  spl
  index=network sourcetype=stream:snmp version IN ("v1", "v2c") community IN ("public", "private")
  | stats count by src_ip, dest_ip, community, oid

 QRadar Rule Idea: Create a custom rule matching `UDP Destination Port = 161` where `Source IP` is NOT in the `Authorized_NMS_Servers` reference set.

 Remediation Recommendations
1. Upgrade to SNMPv3: Enforce authentication (`authPriv`) to encrypt SNMP payloads and prevent credential sniffing.
2. Change Default Community Strings: If legacy SNMPv1/v2c is unavoidable, replace `public`/`private` with complex, randomized strings.
3. Access Control Lists (ACLs): Restrict UDP port `161/162` traffic strictly to authorized Network Management System (NMS) IPs.




