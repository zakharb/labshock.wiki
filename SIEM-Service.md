Security Information and Event Management in Labshock 

SIEM centralizes log collection, correlation, and alerting for OT networks. It helps detect threats across PLCs, SCADA systems, and other industrial assets by analyzing logs and patterns from various sources.

Labshock’s SIEM integration improves incident detection, threat hunting and forensic analysis in ICS environments.

SIEM Features in Labshock:

- Centralized Log Collection – Aggregates logs from PLCs, HMIs, firewalls, IDS, etc.  
- Correlation & Alerting – Detects multi-step attacks and policy violations  
- Search & Investigation – Query logs to reconstruct incidents  
- Dashboards & Reports – Visualize OT-specific threat activity  

<br><br>
## 🟨 Splunk
Splunk is a powerful SIEM platform designed to collect, index, and analyze log data from across your entire OT environment. Unlike traditional log management tools, Splunk provides advanced search capabilities, real-time alerting, and customizable dashboards tailored to industrial networks. Its flexible architecture allows you to ingest data from PLCs, SCADA systems, IDS tools, and custom Labshock services—enabling deep visibility into events and behaviors across your ICS infrastructure. With Splunk, you can detect security incidents, investigate anomalies, and gain actionable insights to protect and harden your OT network.

### 🔶 Setup
You need manually start service via portal
- login to portal and go to IT page
- press start button

### 🔶 Login

* Open the Splunk interface at: [http://localhost:8443](http://localhost:8443)
* Default credentials:

  * Username: `admin`
  * Password: `labshock`

<img width="1140" src="https://github.com/user-attachments/assets/splunk-login-sample.png" />


### 🔶 Add Data Source

- go to Settings/Data Sources
- add new source
- select udp
- write port 514
- select syslog type

<img width="1140" src="https://github.com/user-attachments/assets/splunk-login-sample.png" />


### 🔶 Search for Events

Use Splunk’s search App to filter logs

- go to Search app
- write in search bar

```spl
sourcetype=syslog
```


### 🔶 Create Alert

<img width="1140" src="https://github.com/user-attachments/assets/splunk-dashboard-sample.png" />

