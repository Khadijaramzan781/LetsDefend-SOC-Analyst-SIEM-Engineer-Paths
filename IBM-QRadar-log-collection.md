 IBM QRadar - Firewall Log Collection

 Overview
In this lab/lesson from LetsDefend, I explored how firewall logs are ingested into IBM QRadar using Syslog. By default, QRadar listens for incoming syslog traffic, so once a firewall is configured to forward its logs to QRadar's IP address over UDP port 514, QRadar automatically starts collecting them.

---

 Step-by-Step Walkthrough

 1. Configuring Syslog on the Firewall (pfSense Example)
To send logs from a firewall device to QRadar, we need to define QRadar as the remote syslog server:
- Target IP Address: QRadar Server IP
- Port / Protocol: `UDP 514`
- Navigation Path (pfSense): `pfSense -> Status -> System Logs -> Settings -> Remote Logging Options`

<img width="785" height="501" alt="image" src="https://github.com/user-attachments/assets/18dcc2b3-1e8e-4896-aff1-9a5e540f58ba" />


 2. Verifying the Log Source in QRadar
Once syslog forwarding is active, we can verify if QRadar is receiving the logs:
- Navigate to: `QRadar -> Admin -> Data Sources -> Log Sources`
- Confirm that the firewall log source shows up and is actively sending events.

<img width="1003" height="233" alt="image" src="https://github.com/user-attachments/assets/a5abddd9-da81-4233-99e0-bd00f224e58c" />


 3. Filtering Firewall Logs in Log Activity
To isolate firewall traffic from all other ingested logs:
1. Open `QRadar -> Log Activity`.
2. Click Add Filter.
3. Set the parameter to Log Source [indexed], select Netgate pfSense, and click Add Filter.

<img width="773" height="281" alt="image" src="https://github.com/user-attachments/assets/f9568184-7493-4aea-8565-cb92e1a6a58e" />


 4. Inspecting Raw vs. Parsed Event Details
When investigating an alert or verifying log normalization:
- Double-click on any filtered firewall event in Log Activity.
- QRadar displays both the Raw Payload (original syslog message) and the Parsed Output (extracted fields like Source IP, Destination IP, Port, and Event Name).
 <img width="1055" height="267" alt="image" src="https://github.com/user-attachments/assets/feceb7b4-e18d-4f47-a26e-e0e1dbe60664" />
 <img width="1064" height="558" alt="image" src="https://github.com/user-attachments/assets/79552501-74d5-4aff-9e1a-252574e90ab2" />


 Key Takeaways (SOC Perspective)
- Syslog Basics: Most network devices forward logs over UDP/514 by default, making quick integration straightforward during SIEM onboarding.
- Faster Triage: Filtering by `Log Source [indexed]` immediately narrows down noisy SIEM dashboards to relevant firewall traffic.
- Validation: Checking raw logs alongside parsed fields ensures QRadar's DSM (Device Support Module) is mapping fields accurately for correlation rules.

 IBM QRadar - Windows Log Collection

 Overview
Collecting Windows event logs into IBM QRadar via the Wincollect Agent (from [LetsDefend](https://app.letsdefend.io/training)).

---

 Steps

1. Generate Auth Token (QRadar)
   - Go to `Admin -> User Management -> Authorized Services` -> Add.
   - Set Service Label, Security Profile, and User Role, save, and copy the Authentication Token.

2. Install Wincollect Agent (Windows)
   - Run the installer, accept the license, enter customer info, choose install path, and select Managed mode.
   - Enter the Authentication Token, QRadar console host/IP, and port 8413.
   - Skip log source creation in the wizard (safer via QRadar console), set Machine pool interval, Event Rate Tuning Profile, and Heartbeat address (QRadar IP in All-In-One setups), then click Install and Finish.

<img width="783" height="526" alt="image" src="https://github.com/user-attachments/assets/0b2da0a0-ed93-487a-97a1-9e319c2c9bc8" />


3. Create Managed Log Source (QRadar)
   - Go to `Admin -> Data Sources -> Events -> Log Sources` -> Log Sources (Managed Log Sources) -> + New Log Source.
   - Select Log Source Type: `Microsoft Windows Security Event Log` -> Protocol: `Wincollect`.
   - Configure Name, Target Interval Destination, Log Source Identifier, Standard Log Types, Event Types, and Wincollect Agent.

4. Deploy & Verify
   - Click `Admin -> Deploy Changes`.
   - Confirm under `Log Sources (Managed Log Sources)` and filter by `LAB-TEST` in Log Activity to verify incoming Windows logs.

   <img width="777" height="198" alt="image" src="https://github.com/user-attachments/assets/c2136730-5fba-4f1d-9873-ee2931c63633"/>
<img width="1058" height="224" alt="image" src="https://github.com/user-attachments/assets/4154f034-c5ad-47fc-89dd-c8614bfd87a0" />
