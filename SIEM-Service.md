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
You can start and connect to SIEMs via IT page.

### 🔶 Setup
You need manually start service via portal
- login to portal and go to IT page
- hover to SIEM service and press start button
- wait for start (first run can be longer)

<img width="70%" src="https://github.com/user-attachments/assets/9854dcac-6d21-48d0-95ad-e50cfc5d2c03" />

### 🔶 Connect  
You can connect to SIEM:
- click connect via Portal page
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

<br><br>
## 🟨 ELK Stack

The ELK Stack—Elasticsearch, Logstash, and Kibana—is a robust open-source SIEM alternative for OT environments. It allows you to ingest, parse, index, and visualize logs from PLCs, SCADA systems, IDS tools, and custom Labshock services. With ELK, you can perform real-time monitoring, create dashboards for visibility across your ICS network, and set alerts on suspicious events or anomalies. It’s particularly powerful for analyzing large volumes of industrial data and performing forensic investigations.

### 🔶 Login  
When Splunk is started you can login.  

<img width="70%" src="https://github.com/user-attachments/assets/badac692-4421-4663-a846-332f39c6cc3a" />


### 🔶 Recheck Collector configuration   
Check that Syslog enabled and IP is correct:  
(write correct IP and restart Labshock)

<img width="70%" src="https://github.com/user-attachments/assets/1bd30777-40ec-4b33-b053-3eacbc5533df" />


### 🔶 Configure index  
You need to fix Index clustering problem to enable Index. 

Go to Index Management:  

<img width="70%" src="https://github.com/user-attachments/assets/75ff6454-ac0e-426f-a3b9-46e0933cb0c2" />

Click Syslog Index:  

<img width="70%" src="https://github.com/user-attachments/assets/ff7e9ce4-d6bd-4b50-b20a-6e35b3bb148b" />

Disable clustering - put 0 to replicas:  

<img width="70%" src="https://github.com/user-attachments/assets/dc22d2b7-f844-4605-88c3-edb3d0077912" />

Click Discover Index:

<img width="70%" src="https://github.com/user-attachments/assets/070076be-a291-4116-810e-274be4400d43" />

<img width="70%" src="https://github.com/user-attachments/assets/1099ebcf-64db-4dbe-8011-f070b8ff7f71" />

<img width="70%" src="https://github.com/user-attachments/assets/04d4ed57-dc11-40bc-a458-0d205b87cccc" />


### 🔶 Enjoy the search and the Logs

  
<img width="70%" src="https://github.com/user-attachments/assets/e54458de-dc9a-417a-8f4a-51b32d97bd94" />
