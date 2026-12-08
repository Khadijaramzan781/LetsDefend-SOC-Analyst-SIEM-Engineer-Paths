Custom Log Parsing in IBM QRadar with DSM Editor — Lab Notes

> Module: Log Collection & Parsing (LetsDefend SIEM Engineer Career Path)  
> Focus Areas: IBM QRadar DSM Editor, Regex Extraction, QID Mapping, Custom Properties



 What I Learned & Built
In this module, I practiced solving a common SIEM engineering challenge: handling raw logs that arrive in QRadar as `SIM Generic Log` (`Stored`) because no builtin parser matches them. Using Suricata IDS logs as the use case, I built a custom parser from scratch using QRadar's DSM Editor.



 Step by Step Implementation

 1. Launching DSM Editor & Log Source Setup
 Selected an unparsed Suricata event from Log Activity and opened Actions > DSM Editor.
 Created a dedicated Log Source Type so QRadar could isolate and process these events separately.

 2. Defining `Event ID` with Regular Expressions
 Under Properties > Event ID, I wrote a Regex pattern to uniquely identify Suricata logs:
  "regex
  suricata\[\d+\]\:
  "
 Why this works: `\[` and `\]` escape the literal square brackets around the process ID (`\d+`), ensuring all future Suricata alerts match this rule.

 3. Mapping Events to a Custom QID
 In Event Mappings, I created a new QID Record with appropriate HighLevel/LowLevel Categories and Severity.
 Mapped the extracted `Event ID` and `Event Category` to this QID so QRadar classifies events properly instead of leaving them uncategorized.

 4. Extracting Custom Fields (`Alert Category`)
 Since QRadar lacked a default field for Suricata's `Classification`, I created a custom property called Alert Category and enabled indexing for Rules and Searches.
 Used the following Regex to capture the classification value inside brackets:
  "regex
  \[Classification\:\s+(.*?)\]
  "

 5. Overriding Default IP & Port Parsing
 For Source IP, Destination IP, Source Port, and Destination Port, I enabled "Overwrite system behavior" and used `$1` as the Format String to populate each field from my Regex capture groups.



 Outcome & Key Takeaways
 Result: In Log Activity, incoming Suricata events now parse completely with all network and alert fields visible.
 Takeaway: Custom DSM parsing turns raw, unsearchable log noise into structured telemetry ready for threat hunting and correlation rules.

Screeshots

<img width="1055" height="422" alt="image" src="https://github.com/user-attachments/assets/88a85675-3059-43a8-869b-493aa92ec981" />

<img width="1224" height="619" alt="image" src="https://github.com/user-attachments/assets/048fb7e0-0674-4118-ad8f-fb42af3119b9" />

<img width="1025" height="412" alt="image" src="https://github.com/user-attachments/assets/1187eba9-8294-4341-a96c-d929b9d5c0dd" />

<img width="1027" height="465" alt="image" src="https://github.com/user-attachments/assets/5b6e47a5-abe8-4bcd-9427-58c8a8aab7c4" />


 
