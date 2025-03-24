SCADA (Supervisory Control and Data Acquisition) is a key component of industrial automation, providing operators with a graphical interface to monitor and control processes in real-time. It interacts with PLCs by reading sensor data and sending control commands using protocols like Modbus or OPC UA.

Labshock includes SCADA services for creating, managing, and testing industrial control system (ICS) interfaces. It enables easy visualization of PLC data and helps with monitoring for security analysis in OT SIEM environments.

SCADA features in Labshock:

Real-time monitoring – View live data from PLCs.
Control interface – Send commands to field devices.
Graphical editor – Create and customize SCADA objects.
Logging & alerts – Track changes and detect anomalies.

<br><br>
🟨 FUXA SCADA

Labshock contains modified version of [FUXA](https://frangoteam.org/)

SCADA supports protocols:

Modbus RTU/TCP
Ethernet/IP
BACnet IP
OPC UA
WebAPI
MQTT
S7

<p align="center">
  <a href="https://github.com/zakharb/labshock">
  <img src="https://github.com/zakharb/labshock/blob/main/img/scada.gif" alt="logo" />
</p>

## 🔶 Login

- login into main interface http://localhost:1881/  
- user/password is not set by default
<img width="70%" src="https://github.com/user-attachments/assets/43ba570d-d1db-4d8d-9586-9897fbdd5a3e" />

## 🔶 Editor
- Create, modify, and arrange objects for industrial process visualization  
- Supports text fields, gauges, and dynamic value displays  
<img width="70%" src="https://github.com/user-attachments/assets/10f985b3-82cd-4963-b2d8-925e7158f0dd" />

## 🔶 Linking to PLCs
- Assign SCADA objects to PLC tags for real-time updates  
<img width="70%" src="https://github.com/user-attachments/assets/5450963e-25c6-45d4-b3ba-175a0cadccea" />

## 🔶 Connect PLC
- go to settings
- select connections
- add PLC with different options
<img width="70%" src="https://github.com/user-attachments/assets/946bf10e-34f9-45e5-a016-cff26ceb5a51" />

## 🔶 Add PLC tags
- go to settings
- select connections
- click Edit Device Tags on PLC window
<img width="70%" src="https://github.com/user-attachments/assets/149a4ec5-b21e-4943-9549-051b2e4589ba" />

## 🔶 Change settings
- go to settings
- select Setting
<img width="70%" src="https://github.com/user-attachments/assets/54793bf5-9ce4-4e77-8248-543c179c2c27" />

## 🔶 Change Syslog settings
- go to settings
- select Setting
- set Syslog Server
- restart container service! ```docker-compose restart scada```
<img width="70%" src="https://github.com/user-attachments/assets/2c781984-4f2f-4551-9f68-7368e188e956" />

## 🔶 Manage Users
- go to settings
- select Users
<img width="70%" src="https://github.com/user-attachments/assets/686f4afb-188f-496c-8957-6614d067b07f" />

## 🔶 Change Alarms
- go to settings
- select Alarms
<img width="70%" src="https://github.com/user-attachments/assets/7d76ad62-720f-4159-ae97-64f8b20a2524" />

## 🔶 Check Alarms
- select Alarms in main page
- check and acknowledge the Alarms
<img width="70%" src="https://github.com/user-attachments/assets/8c3b08e8-d228-4df3-99b1-ab24fb494b3e" />

