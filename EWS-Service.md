Engineering Workstation is service with capabilities and tools:

- Interfaces for PLC programming & SCADA interaction  
- Pre-configured IDE with Editor for faster workflows  
- Pre-loaded PLC and SCADA projects for quick setup and testing  
- Easy Access allowing users to interact with EWS through a browser  

<br><br>
## 🟨 Default EWS 

Labshock contains Engineering Station based on [Kali Linux](https://www.kali.org/)

EWS comes pre-configured and ready to use:

- IDE OpenPLC Editor  
- Interface to PLC  
- Interface to SCADA  
- Saved PLC/SCADA projects  
<img width="70%" src="https://github.com/user-attachments/assets/fdc2944a-0209-4c82-9681-728a580dea6b" />

### 🔶 Login
- EWS Web Interface: [http://localhost:5911/vnc.html](http://localhost:5911/vnc.html)  
- Default login credentials (if not changed):  
  - **Password:** `engineer `
<img width="70%" src="https://github.com/user-attachments/assets/abf467ec-9670-485b-bc4d-134c399a45ce" />

### 🔶 SCADA Interface
- click SCADA link on Desktop 
- project is located in SCADA folder on Desktop
<img width="70%" src="https://github.com/user-attachments/assets/ec90b145-03e7-4af0-b980-1a05e78fde1c" />

### 🔶 PLC Interface
- click PLC link on Desktop 
- project is located in PLC folder on Desktop
<img width="70%" src="https://github.com/user-attachments/assets/0f22db1f-76e1-411e-b031-43d96902eb2b" />

### 🔶 IDE Interface
- click IDE link on Desktop 
- project is located in PLC folder on Desktop
<img width="70%" src="https://github.com/user-attachments/assets/6fc07704-3195-40b6-b314-079e70a3fe80" />

<br><br>
## 🟨 Windows EWS 
It's also possible to run Windows inside Labshock:

check & use this github repo [dockur/windows](https://github.com/dockur/windows)
use at your own risk & effort
To run inside labshock include in docker-compose.yml service:
```yaml
  ews-win:
    image: dockurr/windows
    container_name: windows
    environment:
      VERSION: "11"
    devices:
      - /dev/kvm
      - /dev/net/tun
    cap_add:
      - NET_ADMIN
    ports:
      - 8006:8006
      - 3389:3389/tcp
      - 3389:3389/udp
    stop_grace_period: 2m
```

<img width="70%" src="https://github.com/user-attachments/assets/c454fa81-bce7-4013-a9c7-592c02932589" />
