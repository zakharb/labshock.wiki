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

Labshock supports **Splunk** as the SIEM platform. Splunk provides search and alert engines, visual dashboards for OT threat detection.

Features:

- Real-time search and alerting  
- Custom dashboards for OT environments  
- Prebuilt detections for OT attack patterns  

Use Cases:

* Detect and alert on unauthorized Modbus writes
* Correlate Zeek IDS alerts with PLC activity
* Track changes in network assets and services
* Investigate anomalies across multiple data sources

### 🔶 Setup
- Add service in docker-compose.yml to use Splunk official image:

```yaml
  it-splunk:
    image: splunk/splunk:latest
    container_name: splunk
    environment:
      - SPLUNK_START_ARGS=--accept-license
      - SPLUNK_PASSWORD=labshock
    ports:
      - "8443:8000"
      - "514:514/udp"
    networks:
      it_network:
        ipv4_address: 10.110.0.40
```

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

