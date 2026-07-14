Midnight Archive: SOC Incident Investigation

Incident Overview

This case study documents the investigation of a simulated security incident involving repeated authentication failures, unauthorized system access, privilege escalation, data staging, data exfiltration, and suspected command-and-control beaconing.

The objective of this investigation was to analyze authentication, PowerShell, and network activity to determine the attack sequence, assess the severity of the incident, and identify appropriate containment and evidence preservation actions.

«Disclaimer: This is a simulated cybersecurity investigation created for educational and portfolio purposes. No real organization, production environment, or customer data was involved.»

---

Analyst

Karmen Myles
Cybersecurity Analyst | Security Operations | Incident Response | Threat Hunting

---

Environment

- Industry: Financial Services
- Affected Host: "FIN-SRV-02"
- Compromised Account: "svc_backup"
- Source IP: "185.77.21.44"
- Initial SIEM Severity: HIGH
- Analyst Severity Assessment: CRITICAL
- Alert ID: "SOC-2026-0711-0047"

---

Initial SIEM Alert

The SIEM generated an alert after detecting multiple failed authentication attempts followed by a successful login to the "svc_backup" account.

Detection Rule:

"Multiple Authentication Failures Followed by Successful Login"

The initial alert was classified as HIGH severity.

Further investigation identified additional activity indicating that the server was actively compromised.

---

Evidence Analyzed

The investigation included analysis of:

- Windows authentication events
- Account creation events
- Local administrator group changes
- PowerShell activity
- Outbound network traffic
- Recurring network connection patterns

---

Investigation Findings

1. Brute-Force Authentication Activity

Multiple failed login attempts were observed against the "svc_backup" account from the same source IP address.

The repeated failures were followed by a successful authentication event.

This pattern is consistent with a brute-force attack resulting in successful unauthorized access.

2. Unauthorized Account Creation

Shortly after the successful authentication, a new account named "sysmaint" was created.

The timing of the account creation immediately following the suspicious login increased the likelihood that the activity was associated with the unauthorized access.

3. Privilege Escalation

The newly created "sysmaint" account was added to the local Administrators group.

This granted the account administrative privileges and increased the threat actor's level of access to the compromised server.

4. Data Staging

PowerShell activity showed the contents of the "C:\Finance\Quarterly\" directory being compressed into the following archive:

"C:\Temp\q3_fin.zip"

The creation of the archive indicates that financial data was staged for transfer.

5. Data Exfiltration

PowerShell was used to initiate an HTTP POST request that transferred "q3_fin.zip" to the same external IP address associated with the suspicious authentication activity.

Network evidence also identified approximately 486 MB of outbound data transferred to the external destination.

The combined PowerShell and network evidence indicates data exfiltration occurred.

6. Suspected Command-and-Control Beaconing

Following the large outbound data transfer, the compromised server established recurring outbound connections to the external IP address.

The connections occurred at consistent five-minute intervals and transferred 512 bytes during each connection.

The regular timing and consistent transfer size suggest automated beaconing and possible command-and-control activity.

---

Attack Chain

"Brute Force → Successful Authentication → Account Creation → Privilege Escalation → Data Staging → Data Exfiltration → C2 Beaconing"

---

Severity Assessment

The incident severity was escalated from HIGH to CRITICAL due to confirmed system compromise and ongoing malicious activity.

Following a successful brute-force attack, an unauthorized account was created and granted administrative privileges. Financial data was compressed into a ZIP archive and exfiltrated to an external IP address associated with the initial authentication activity.

Recurring outbound connections at consistent five-minute intervals indicate possible beaconing and ongoing command-and-control activity. The threat actor may still have active access to the compromised environment and could be awaiting additional commands.

---

Immediate Containment Action

The immediate containment action is to isolate "FIN-SRV-02" from the network.

Isolation helps contain the active threat and prevent additional malicious activity from spreading to other systems within the environment.

The unauthorized account, staged archive, and other artifacts should not be immediately deleted before forensic evidence is properly collected. Altering these artifacts could affect evidence integrity and interfere with root cause analysis.

---

Evidence Preservation

RAM should be collected first because it contains volatile evidence that may be permanently lost if the system is powered off.

Memory collection may preserve:

- Active processes
- Current network connections
- PowerShell-related artifacts
- Malware activity
- Other indicators associated with the ongoing compromise

Additional evidence should include Windows event logs, a forensic disk image of "FIN-SRV-02", the "q3_fin.zip" archive, and relevant system backups.

Evidence should be properly documented and handled in a manner that maintains integrity and supports chain of custody.

---

Analyst Conclusion

The investigation identified a successful brute-force attack against the "svc_backup" account that resulted in unauthorized access to "FIN-SRV-02".

Following the initial compromise, an unauthorized account was created and granted administrative privileges. Financial data was then compressed, staged, and exfiltrated to an external destination.

Recurring outbound connections following the exfiltration activity indicate suspected command-and-control beaconing and suggest the threat actor may have maintained active access to the compromised environment.

Based on the confirmed compromise, privilege escalation, data exfiltration, and suspected ongoing command-and-control activity, the incident was classified as CRITICAL and required immediate containment and forensic investigation.

---

Skills Demonstrated

- SOC alert triage
- Log analysis
- Windows Event ID analysis
- Incident investigation
- Attack-chain analysis
- PowerShell activity analysis
- Network traffic analysis
- Data exfiltration identification
- Command-and-control beaconing identification
- Incident severity assessment
- Incident containment
- Forensic evidence preservation
- Chain of custody awareness

---

Portfolio Note

This investigation reflects my approach to analyzing security events by correlating authentication, host, PowerShell, and network evidence to identify attacker behavior and determine appropriate incident response actions.