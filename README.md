# SOAR + EDR Cybersecurity Lab Project
<img width="1200" height="627" alt="limacharlie-min" src="https://github.com/user-attachments/assets/12ac1882-d7a4-4a48-adf9-70a4d57ffeff" />

## Overview

This project demonstrates a **Security Operations and Incident Response lab** using **LimaCharlie (EDR)** and **Tines (SOAR)**.  
It simulates a real-world enterprise environment, collecting endpoint telemetry, detecting security incidents, and automating responses.

**Key Features:**
- Endpoint monitoring with LimaCharlie agents
- Detection of malicious activities (failed logins, privilege escalations, malware indicators)
- Automated response workflows using Tines (alerts, quarantines, notifications)
- Visualization of security events through dashboards

---

## Table of Contents
1. [Lab Architecture](#lab-architecture)  
2. [Setup Instructions](#setup-instructions)  
3. [Detection Scenarios](#detection-scenarios)  
4. [Automated Workflows](#automated-workflows)  
5. [Screenshots](#screenshots)  
6. [Technologies Used](#technologies-used)  
7. [Future Enhancements](#future-enhancements)  
8. [License](#license)  

---

## Lab Architecture
<img width="558" height="669" alt="image" src="https://github.com/user-attachments/assets/e7239681-9820-468f-8379-f0071bda4968" />



- **VM1 – Windows Server / Windows 10 Client:** LimaCharlie agent installed
- **VM2 – Linux Server:** Tines workflows configured for automated response
- **Cloud Dashboards:** Both LimaCharlie and Tines dashboards visualize telemetry and workflow executions

---

## Setup Instructions

### 1. LimaCharlie
1. Sign up for a free developer account at [LimaCharlie](https://www.limacharlie.io/).  
2. Install agents on your lab endpoints (Windows/Linux).  
3. Configure event logging (process creation, file changes, login events).

### 2. Tines
1. Sign up for a free developer account at [Tines](https://www.tines.com/).  
2. Create workflows:
   - Trigger: LimaCharlie event (e.g., failed login, malware detection)  
   - Action: Notify via email/Slack, quarantine endpoint, log event  
3. Test workflow with simulated incidents

### 3. Simulated Security Incidents
- Failed login attempts  
- Privilege escalation  
- Suspicious file execution  

---

## Detection Scenarios

| Scenario | Detection | Automated Response |
|----------|-----------|------------------|
| Failed login | LimaCharlie alerts on repeated failures | Tines sends Slack notification |
| Privilege escalation | Agent logs event | Tines triggers endpoint quarantine |
| Malware execution | LimaCharlie detects unknown process | Tines logs incident and notifies team |

---

## Automated Workflows

![Tines Workflow Screenshot](screenshots/tines_workflow.png)

- Workflow triggers on LimaCharlie alerts  
- Actions include notifications, quarantining, and logging  
- Fully configurable and extendable for new threat scenarios

---

## Screenshots

1. LimaCharlie Agent Monitoring

![LimaCharlie Dashboard](screenshots/limacharlie_dashboard.png)

2. Tines Workflow Dashboard

![Tines Workflow](screenshots/tines_dashboard.png)

3. Security Event Alert Example

![Alert Example](screenshots/alert_example.png)

---

## Technologies Used
- **LimaCharlie** – EDR for endpoint monitoring  
- **Tines** – SOAR for workflow automation  
- **VirtualBox** – Virtual machines for endpoints  
- **Windows Server / Windows 10 / Linux** – Lab environment  
- **Slack / Email** – Notification channels  

---

## Future Enhancements
- Integrate more complex threat detection scenarios  
- Expand automation to multi-step incident response  
- Add Splunk or ELK stack for additional event correlation and dashboards  
- Include threat simulation scripts for red team testing  
