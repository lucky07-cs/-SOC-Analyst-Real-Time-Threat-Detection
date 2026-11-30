# SOC Analyst – Real-Time Threat Detection & Security Monitoring lab

A hands-on Security Operations Center (SOC) lab built using Wazuh SIEM to monitor security events, detect suspicious activities, and investigate potential threats.

## Project Overview

This project demonstrates a home SOC environment using Wazuh SIEM, Ubuntu Server, and a Windows 11 endpoint.

The objective is to understand how security monitoring, threat detection, file integrity monitoring, and authentication failure investigation work in a practical environment.

## Technologies Used

- Wazuh SIEM 4.14.10
- Ubuntu Server
- Windows 11
- Oracle VirtualBox
- Windows Security Event Logs
- MITRE ATT&CK Framework

## Project Architecture

- Ubuntu Server: Hosts the Wazuh Manager and Dashboard.
- Windows 11: Acts as the monitored endpoint.
- Wazuh Agent: Collects endpoint security events.
- Wazuh Dashboard: Used for monitoring and investigation.

## Key Features

### 1. Security Event Monitoring
Monitored Windows endpoint security events through Wazuh.

### 2. File Integrity Monitoring (FIM)
Detected file creation and modification activities in a monitored Windows directory.

### 3. Failed Login Detection
Detected Windows authentication failure events using Event ID 4625.

### 4. Threat Hunting
Investigated authentication failure events through Wazuh Threat Hunting.

### 5. MITRE ATT&CK Analysis
Explored MITRE ATT&CK mappings associated with detected security events.

## Practical Results

- Successfully connected Windows 11 Agent to Wazuh Manager.
- Detected file creation and modification events.
- Detected Windows failed login activity.
- Investigated authentication failure alerts.
- Monitored endpoint security events through the Wazuh Dashboard.

## Learning Outcomes

- Understanding SIEM operations.
- Endpoint security monitoring.
- Security event investigation.
- File Integrity Monitoring.
- Authentication failure analysis.
- Basic SOC analyst workflow.

## Future Scope

- Integrate additional endpoints.
- Configure custom detection rules.
- Improve alert monitoring and reporting.
- Explore automated incident response.

## Disclaimer

This project was developed as a personal hands-on cybersecurity learning lab in a controlled environment.

## Screenshots

### 1. Threat Hunting – Authentication Failed
![Threat Hunting](01_Threat_Hunting_Authentication_Failed.png)

### 2. File Integrity Monitoring (FIM)
![FIM](02_FIM_File_Integrity_Changed.png)

### 3. Windows Agent Details
![Windows Agent](03A_Windows_Agent_Details.png)

### 4. Windows Authentication Failure
![Windows Authentication](03B_Windows_Authentication_Failure.png)
