Intrusion Detection in Labshock

The IDS (Intrusion Detection System) in Labshock is designed to monitor network traffic and detect suspicious activities in industrial control environments. It helps identify unauthorized access, protocol anomalies, and potential cyber threats targeting SCADA, PLCs, and OT networks.

Labshock integrates IDS solutions for real-time monitoring and security analysis, making it easier to detect and respond to threats in ICS/OT environments.

IDS features in Labshock:

- Network Traffic Analysis – Monitors packets between SCADA, PLCs, and other devices  
- Rule-based Detection – Uses predefined signatures to detect known threats  
- Anomaly Detection – Identifies unusual activity in OT networks  
- Event Logging – Stores alerts for further investigation  

<br><br>
## 🟨 Network Swiftness   

Labshock includes Network Swiftness for real-time network monitoring and analysis in OT environments.

Features:
- Monitor live network traffic  
- Track active connections  
- Detect and classify protocols  
- Generate network topology maps  
- Capture, analyze and save packets  
- Web based: simple & easy  

Use Cases:
- Gain visibility into OT network activity  
- Identify unauthorized connections and protocol anomalies  
- Analyze SCADA/ICS traffic patterns  
- Save packet data for forensic analysis  


### 🔶 Login  
- open web interface http://localhost:1443/
<img width="1142" src="https://github.com/user-attachments/assets/19da6ea9-cdcb-4cf6-b7ef-25f54f52ab69" />

### 🔶 Filter traffic
- you can check and filter traffic in real time
<img width="1150" src="https://github.com/user-attachments/assets/576241c2-a830-4cf6-9e49-9b7fcda5e974" />

- as example, detect write coils
<img width="1154" src="https://github.com/user-attachments/assets/473c5bff-3aba-4ac4-8699-cbd0d4b499de" />

### 🔶 Check Sources
- go to Sources tab to see full list of sources
<img width="1154" src="https://github.com/user-attachments/assets/280170a7-3c96-4258-a5ad-342dc7c89056" />

<br><br>
## 🟨 Zeek IDS

Zeek IDS is a powerful network security monitoring tool designed to analyze and log network traffic in depth. Unlike traditional intrusion detection systems (IDS) that rely on predefined signatures, Zeek provides a flexible scripting engine to detect anomalies, track protocol behavior, and generate detailed logs for further analysis. This makes it especially useful for OT/ICS environments, where custom detections are often needed. With Zeek, you can monitor industrial protocols, identify suspicious activities, and enhance visibility into your ICS network - helping you secure your environment effectively.  

### Setup
- Change IDS service in docker-compose.yml to use zeek official image:
```yaml
 ids:
    image: zeek/zeek:latest
    network_mode: host
    command: tail -f /dev/null
```

- Login to Zeek terminal using bash:
```sh
docker exec -it labshock_ids_1 bash
```

- Install Nano to change configuration
```sh
apt update
apt install nano
nano /usr/local/zeek/etc/node.cfg
```

- Change interface to your name with 192.168.3.0/24 network.
<img width="70%" src="https://github.com/user-attachments/assets/10f6ddb7-0048-431e-bbab-52dc162e7ffb" />

- Enter zeekctl, deploy configuration
```sh
zeekctl
deploy
```

- Check Zeek logs, for example conn.log:
```sh
cat /usr/local/zeek/logs/current/conn.log
```
<img width="70%" src="https://github.com/user-attachments/assets/ca785d35-fd4f-4230-99cb-37371b48dadf" />

