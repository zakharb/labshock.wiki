Security Information and Event Management in Labshock 

SIEM centralizes log collection, correlation, and alerting for OT networks. It helps detect threats across PLCs, SCADA systems, and other industrial assets by analyzing logs and patterns from various sources.

Labshock’s SIEM integration improves incident detection, threat hunting and forensic analysis in ICS environments.

SIEM Features in Labshock:

- Centralized Log Collection – Aggregates logs from PLCs, HMIs, firewalls, IDS, etc.  
- Correlation & Alerting – Detects multi-step attacks and policy violations  
- Search & Investigation – Query logs to reconstruct incidents  
- Dashboards & Reports – Visualize OT-specific threat activity  

<br><br>
## 🟨 Collectors setup
You need first enable log forwarding in Tidal Collectors:
- in OT Collector in settings enter IP address of DMZ Collector:
<img width="70%" src="https://github.com/user-attachments/assets/f73a62a4-e63d-4122-ae00-0a3a342e7a16" />

- in DMZ Collector in Sources check and enable OT Collector:
<img width="70%" src="https://github.com/user-attachments/assets/0487b9ce-0064-4c1c-9b6e-789467784d02" />


- in DMZ Collector in settings enter IP address of SIEM:
<img width="70%" src="https://github.com/user-attachments/assets/64125ad1-48c4-420f-b5d0-bde1ffe44802" />

<br><br>
## 🟨 SIEMs
You can start and connect to SEIMs via IT page.

### 🔶 Setup
You need manually start service via portal
- login to portal and go to IT page
- hover to Splunk and press start button
- wait for start (first run can be longer)

<img width="70%" src="https://github.com/user-attachments/assets/9854dcac-6d21-48d0-95ad-e50cfc5d2c03" />

### 🔶 Connect  
You can connect to Splunk in two ways:
- click connect via Portal page
- or open the Splunk interface manually at: [http://localhost:8443](http://localhost:8443)
<img width="70%" src="https://github.com/user-attachments/assets/5b4950ce-36e6-4d1c-baba-ba8e5c82f863" />


<br><br>
## 🟨 Splunk
Splunk is a powerful SIEM platform designed to collect, index, and analyze log data from across your entire OT environment. Unlike traditional log management tools, Splunk provides advanced search capabilities, real-time alerting, and customizable dashboards tailored to industrial networks. Its flexible architecture allows you to ingest data from PLCs, SCADA systems, IDS tools, and custom Labshock services—enabling deep visibility into events and behaviors across your ICS infrastructure. With Splunk, you can detect security incidents, investigate anomalies, and gain actionable insights to protect and harden your OT network.

### 🔶 Login  
When Splunk is started you can login:
- Username: `admin`  
- Password: `labshock`  
<img width="70%" src="https://github.com/user-attachments/assets/16ca957a-2bba-480f-bd7b-a4d096f15c30" />


### 🔶 Add Data Source

- go to Settings/Data Sources
- add new source
- select udp
- write port 514
- select syslog type

<img width="70%" src="https://github.com/user-attachments/assets/254c4a89-4968-49b8-ac26-e22f305cade6" />



### 🔶 Search for Events

Use Splunk’s search App to filter logs

- go to Search app
- write in search bar

```spl
source="udp:514" sourcetype="syslog"
```
<img width="70%" src="https://github.com/user-attachments/assets/9c3161c6-fb7c-4304-a21b-4839f4a5b5d1" />


### 🔶 Create Alert
To create Alert you must:
- search and find events in Search tab
- click "Save as" and select a "alert"

<img width="70%" src="https://github.com/user-attachments/assets/fccae372-dee1-4c5f-a991-d596443bda3b" />

- fill fields and click "save"

<img width="70%" src="https://github.com/user-attachments/assets/66a04c03-d44e-4972-ab5d-20ec4d401cfa" />


