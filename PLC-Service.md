Labshock provides multiple **PLC services** to simulate, test, and analyze Programmable Logic Controllers (PLCs) in an OT environment. These services support industrial automation, cybersecurity research, and integration with monitoring tools like SIEM and IDS.  

PLC services in Labshock allow users to:  
- Deploy and manage virtual PLCs.  
- Simulate industrial control logic.  
- Communicate using standard automation protocols.  
- Monitor PLC activity and log events for security analysis.  

Labshock includes different PLC implementations, each designed for specific use cases, such as testing real-world scenarios, detecting attacks, or integrating with OT security solutions.  

<br><br>
## 🟨 OpenPLC  

OpenPLC is an open-source PLC runtime that supports standard industrial automation protocols. It provides a web-based interface for managing and monitoring PLC logic.  

Labshock contains modified version of [OpenPLC](https://autonomylogic.com)

Full docs for OpenPLC on [official website](https://autonomylogic.com/docs/2-1-openplc-runtime-overview/)  

Source code for service: [forkedOpenPLC](https://github.com/zakharb/OpenPLC_v3)  

PLC supports all five languages defined in the IEC 61131-3 standard: 
- `LD` Ladder Logic
- `IL` Instruction List
- `ST` Structured Text
- `FBD` Function Block Diagram
- `SFC` Sequential Function Chart

PLC supports protocols
- Modbus
- DNP3

<p align="center">
  <a href="https://github.com/zakharb/labshock">
  <img src="https://github.com/zakharb/labshock/blob/main/img/plc.gif" alt="logo" />
</p>

### 🔶 Login  
- OpenPLC Web Interface: [http://localhost:8080](http://localhost:8080)  
- Default login credentials (if not changed):  
  - **Username:** `openplc`  
  - **Password:** `openplc` 
<img width="70%" src="https://github.com/user-attachments/assets/a65aefd8-e1c6-4e7f-9819-5d61bfc78f5d" />

### 🔶 Dashboard  
The dashboard provides an overview of the OpenPLC runtime status. Key features:  
- Check logs to monitor system activity.  
- View runtime status and active connections.  
<img width="70%" src="https://github.com/user-attachments/assets/e3babae3-c635-47b8-968b-23ec87c70782" />

### 🔶 Programs  
- Upload, edit, and delete PLC programs.  
- Compile programs and deploy them to the runtime.  
- Select and activate a specific logic program.  
<img width="70%" src="https://github.com/user-attachments/assets/60d89ac8-02e8-4dca-8594-d6abbe388d85" />

### 🔶 Monitoring  
- View the status of PLC runtime execution.  
- Check tag values in real time.  
- Monitor I/O status and variables for debugging.  
<img width="70%" src="https://github.com/user-attachments/assets/cfe2d186-5137-47d6-b227-24862cd4c5a1" />

### 🔶 Users  
- Manage user accounts with different permission levels.  
- Add, modify, or delete users.  
<img width="70%" src="https://github.com/user-attachments/assets/7fb1b542-26b0-41aa-b0ca-9f7aeecaca79" />

### 🔶 Settings  
- Enable/disable specific services and protocols.  
- Configure security options, such as logging.  
- Enable **Syslog logging** to send logs to an external log server.  
- Adjust system settings for OpenPLC runtime.  
<img width="70%" src="https://github.com/user-attachments/assets/5069d470-4807-4308-9f6c-25efd0c53d83" />

### 🔶 Set Syslog Logging
- Set checkbox Enable Syslog Server
- Set IP and Port like: 192.168.3.40:514
- Restart container! ```docker-compose restart plc```
<img width="70%" src="https://github.com/user-attachments/assets/008c3665-9638-4430-9a10-20caa1063727" />

