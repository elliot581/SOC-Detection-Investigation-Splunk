
# End-to-End SOC Detection, Investigation & Incident Response Using Splunk

## Project Overview

This project demonstrates the practical implementation of a Security Operations Center (SOC) lab using Splunk Enterprise, Sysmon and Windows Security logs.

The objective is to simulate controlled security events, collect endpoint telemetry, develop automated detection rules, investigate suspicious activities and document incident response recommendations.

The lab was designed to operate on a resource-constrained system with 8 GB RAM without requiring additional virtual machines.

## Project Highlights

- 150,478 security events collected at the final dashboard checkpoint
- 5 automated security detection rules
- 2 centralized log sources
- 11-panel SOC monitoring dashboard
- 6 positive scheduled detection runs
- Process and network event correlation
- MITRE ATT&CK technique mapping
- Incident investigation and reporting

## Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Processor | Intel Core i3-1115G4 |
| RAM | 8 GB |
| Virtualization | Oracle VirtualBox |
| Virtual Machine | Kali Linux |
| SIEM | Splunk Enterprise |
| Endpoint Monitoring | Microsoft Sysmon |
| Network | Host-only network |
| Windows IP | 192.168.56.1 |
| Kali Linux IP | 192.168.56.3 |


## Project Architecture

```mermaid
flowchart TD
    subgraph HOST["Windows 11 Physical Host - 8 GB RAM"]
        KALI["Kali Linux VM - 192.168.56.3"]
        NET["VirtualBox Host-Only Network"]
        WIN["Windows Endpoint - 192.168.56.1"]
        KALI <--> NET
        NET <--> WIN
        WIN --> SEC["Windows Security Logs"]
        WIN --> SYS["Sysmon Logs"]
        SEC --> SPL["Splunk Enterprise"]
        SYS --> SPL
        SPL --> DET["5 Automated Detection Rules"]
        SPL --> DASH["11-Panel SOC Dashboard"]
        DET --> DASH
    end
    DASH --> SOC["SOC Analyst Investigation"]
    SOC --> MITRE["MITRE ATT&CK Mapping"]
    SOC --> REPORT["Incident Reporting and Response"]
```

Splunk Enterprise collects Windows Security and Sysmon logs directly from the Windows 11 host without requiring additional virtual machines or a Universal Forwarder.



## Detection Use Cases

| Detection | Event IDs | MITRE ATT&CK |
|---|---|---|
| Network Port Scanning | Windows 5152 | T1046 |
| Repeated Login Failures Followed by Success | Windows 4624, 4625 | T1110.001 |
| Suspicious PowerShell Execution | Sysmon 1 | T1059.001 |
| New Local Account Creation | Windows 4720 | T1136.001 |
| PowerShell Outbound Network Connection | Sysmon 1, 3 | T1059.001, T1071.001 (simulated) |

## Project Implementation

### Day 1 - Lab Setup and Networking

- Configured VirtualBox host-only networking.
- Established connectivity between Kali Linux and Windows.
- Configured restricted Windows Firewall rules.

### Day 2 - Log Collection and SIEM Integration

- Installed and configured Microsoft Sysmon.
- Created dedicated Splunk indexes.
- Configured local Windows Event Log ingestion.
- Verified Windows Security and Sysmon telemetry.

### Day 3 - Network Reconnaissance Detection

- Performed an authorized Nmap port scan.
- Collected Windows Filtering Platform packet-drop events.
- Developed SPL-based port scan detection.
- Configured and validated an automated alert.

### Day 4 - Authentication Attack Detection

- Simulated repeated failed logins followed by a successful login.
- Analyzed Windows authentication events.
- Developed a rolling five-minute correlation rule.
- Investigated and documented the detection.

### Day 5 - Suspicious PowerShell Detection

- Simulated harmless encoded PowerShell execution.
- Analyzed process creation and command-line arguments.
- Decoded Base64 content during investigation.
- Validated an automated detection rule.

### Day 6 - Account Creation and Network Correlation

- Simulated unauthorized-account-creation behaviour using disabled test accounts.
- Developed account creation detection.
- Correlated Sysmon process and network events using ProcessGuid.
- Validated outbound PowerShell TCP connection detection.

### Day 7 - SOC Monitoring Dashboard

- Developed an 11-panel security monitoring dashboard.
- Centralized historical detection results.
- Visualized security event volume.
- Reviewed scheduled detection history.

## SOC Investigation Workflow

1. Monitor security alerts.
2. Perform initial alert triage.
3. Extract relevant event details.
4. Correlate related security events.
5. Identify suspicious behaviour.
6. Map activity to MITRE ATT&CK.
7. Determine the alert verdict.
8. Document findings and response recommendations.

## Tools and Skills Demonstrated

- Splunk Enterprise
- Search Processing Language (SPL)
- Microsoft Sysmon
- Windows Event Viewer
- Windows Security Log Analysis
- PowerShell
- Kali Linux
- Nmap
- Network Security
- SIEM Alert Configuration
- Security Event Correlation
- Incident Investigation
- MITRE ATT&CK Framework
- Security Dashboard Development

## Limitations

- Detection thresholds are designed for a controlled lab.
- Network telemetry is restricted to connections involving the Kali VM.
- Port scan results are historical because temporary WFP auditing was restored after testing.
- Positive detection runs do not represent unique attacks or confirmed incidents.
- PowerShell execution policy bypass and hidden-window detection conditions were configured but not independently validated.
- All simulated activities were authorized and did not represent actual system compromise.

## Conclusion


## SOC Dashboard Showcase

The SOC Security Monitoring Dashboard provides centralized visibility into Windows Security and Sysmon telemetry, automated threat detections, and historical investigation results.

### Project Results

| Metric | Result |
|---|---:|
| Total Security Events Collected | 150,478 |
| Automated Detection Rules | 5 |
| Integrated Log Sources | 2 |
| SOC Dashboard Panels | 11 |
| Positive Detection Runs | 6 |
| Incident Investigation Reports | 4 |

### Dashboard Overview

![SOC Dashboard Overview](screenshots/Day-07-SOC-Dashboard/Day-07-01-SOC-Dashboard-Overview.png)

> **Note:** The dashboard overview was captured when 146,740 security events had been collected. Continued log ingestion increased the total to 150,478 at the final recorded checkpoint.

### Automated Detection Rules

![Automated SOC Alerts](screenshots/Day-07-SOC-Dashboard/Day-07-03-Five-Automated-Alerts.png)

## Project Documentation

- [Final Consolidated SOC Project Report](SOC-Project-01-Consolidated-Report.pdf)
- [Incident Investigation Reports](incident-reports/)
- [SPL Detection Rules](detection-rules/)
- [Sysmon and Splunk Configurations](configurations/)
- [Practical Implementation Screenshots](screenshots/)

All security simulations were conducted in an authorized and controlled home lab environment. Positive detection runs represent matching security behaviors, not confirmed malicious incidents.


This project provided hands-on experience with the responsibilities of a SOC Level 1 analyst, including security monitoring, log analysis, detection engineering, alert triage, event correlation and incident reporting.

## Disclaimer

This project was conducted in a controlled personal cybersecurity lab for educational and defensive security purposes.
