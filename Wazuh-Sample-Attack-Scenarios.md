
# Wazuh SIEM Lab: Investigating Simulated Attack Logs

 I investigated a multi-host intrusion dataset across three enterprise servers (`centosvm`, `ubuntuvm`, and `windowsvm`) to reconstruct how an attacker moved from initial web exploitation to credential dumping and log tampering. By pivoting across raw Linux (`auth.log`, `yum`) and Windows (`Sysmon`, `Security Event Logs`) telemetry, I correlated individual alerts into a clear attack timeline and extracted actionable IoCs for remediation
### Lab Environment & Troubleshooting Note
* **SIEM Platform:** Wazuh / OpenSearch Dashboards (KQL & DQL Log Filtering)
* **Monitored Endpoints:** `centosvm` (CentOS Linux), `ubuntuvm` (Ubuntu Linux), `windowsvm` (Windows Server | Domain: `LETSDEFEND`)
* **Log Sources Analyzed:** Linux `auth.log` & `yum` package logs, Windows Security Event Logs & Sysmon telemetry
* **Initial Troubleshooting:** When opening the Discover tab, no events appeared because the default time picker was set to `Last 24 hours`, whereas the lab logs occurred on **April 16, 2023**. Due to the UTC vs. PKT (`UTC+5`) timezone offset, setting the absolute start time to `Apr 15, 2023 19:00` ensured early-morning events were not missed.

---

### Complete Investigation Summary

| Attack Stage | Target Host | Wazuh Query Used | Forensic Findings & Evidence | MITRE ATT&CK |
| :--- | :--- | :--- | :--- | :--- |
| **Network Sniffing** | `centosvm` | `rule.mitre.id: "T1040"` | Network interface on `centosvm` entered promiscuous mode to capture internal traffic. | `T1040` (Network Sniffing) |
| **Web Exploitation** | `centosvm` | `rule.description: "A web attack returned code 200 (success)."` | Attacker IP `172.16.8.92` sent a `GET /select+...` payload and received an `HTTP 200 OK` response. | `T1190` (Exploit Public-Facing Application) |
| **Offensive Tooling** | `centosvm` | `agent.name: "centosvm" AND "installed"` | `yum` logs confirmed installation of network logon cracker `hydra` alongside `hping3`. | `T1588.002` (Obtain Capabilities: Tool) |
| **SSH Brute Force** | `ubuntuvm` | `rule.mitre.technique: "Brute Force"` | Repeated PAM authentication failures over `sshd` originated from source IP `172.16.8.1`. | `T1110` (Brute Force) |
| **Privilege Escalation** | `windowsvm` | `rule.description: "Administrators group changed."` | Local `Administrators` group modified; added user SID `S-1-5-21-1252541449-1002466176-3159368148-1003`. | `T1098` (Account Manipulation) |
| **High-Severity Alert** | `windowsvm` | `agent.name: "windowsvm" AND rule.level: 13` | Triggered Level 13 detection alert with Rule ID `[Insert Q7 Rule ID]`. | Detection & Alert Triage |
| **Credential Dumping** | `windowsvm` | `rule.mitre.technique: "OS Credential Dumping"` | Sysinternals `procdump` (`procdump64.exe -accepteula -ma lsass.exe lsass.dmp`) dumped LSASS memory. | `T1003.001` (LSASS Memory) |
| **Audit Log Tampering** | `windowsvm` | `rule.mitre.id: "T1070.001"` | Windows Security Event Log was cleared by user `[Insert Q4 User]` to remove forensic traces. | `T1070.001` (Clear Windows Event Logs) |

---

### Extracted Indicators of Compromise (IoCs)

| Indicator Type | Value | Associated Host & Context |
| :--- | :--- | :--- |
| **Attacker IP** | `172.16.8.92` | Exploited web application on `centosvm` (`HTTP 200`) |
| **Attacker IP** | `172.16.8.1` | Conducted SSH brute-force attack against `ubuntuvm` |
| **Abused Utility** | `C:\Users\admin\Desktop\Procdump\procdump64.exe` | Executed on `windowsvm` to dump `lsass.exe` into `lsass.dmp` |
| **Installed Tools** | `hydra`, `hping3` | Installed via `yum` on `centosvm` post-exploitation |
| **Unauthorized SID** | `S-1-5-21-1252541449-1002466176-3159368148-1003` | Added to local `Administrators` group on `windowsvm` |

---

### Key Analytical Takeaways & Remediation
* **Inspecting `full_log` & Command Lines:** Alert summaries alone do not reveal full attacker intent. Expanding `full_log` and Sysmon fields exposed exact execution arguments—such as `procdump64.exe` targeting `lsass.exe`—which is critical for distinguishing legitimate admin utilities from Living-off-the-Land (LOLBin) abuse.
* **Cross-Host Correlation:** Linking the web breach from `172.16.8.92` on `centosvm` with subsequent `hydra` installation and promiscuous-mode sniffing (`T1040`) demonstrated how attackers stage tools after gaining initial access.
* **Recommended Defenses:**
  * Enable **Windows Defender Credential Guard** and **LSASS RunAsPPL** to block memory dumping via tools like `procdump64.exe`.
  * Disable password-based SSH authentication on Linux servers (`ubuntuvm`) in favor of SSH keys and rate-limiting (`fail2ban`).
  * Enforce strict RBAC on centralized Wazuh log storage so local event log clearing (`T1070.001`) cannot erase historical SIEM records.



### Lab Screenshots



<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/eaea71d5-ff9c-4d61-ae7c-bf0ffe957ae8" />


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/82a93d58-47de-4749-878a-5f4064dc620e" />


<img width="1024" height="575" alt="image" src="https://github.com/user-attachments/assets/ffae9371-01df-4f9f-aa1c-d3662e49c062" />


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/0610dfcc-9539-4f04-a1da-30bb972e5e26" />


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/29c10239-7eaf-4119-bce0-3d652f040960" />


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/923a94a0-e4e3-4bc3-a99b-d077a7e67f3f" />


<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/22ec4477-a830-4523-9345-97c9e717966c" />




