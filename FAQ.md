Welcome to the Labshock FAQ!  
Find answers to common questions about using Labshock, the #1 Industrial Cyber Lab for OT.  

<br><br>
## 🟨 General Questions

### 🔶 Is Labshock free to use?
Yes, Labshock is **free for personal use**.  
A **Pro License** is required for any commercial use, including:
- Courses or universities
- Creating a company lab
- Internal company testing  
Learn more about the [Pro License](https://labshock.github.io/#pro-license) or see the [LICENSE](https://github.com/zakharb/labshock/blob/main/LICENSE) file.

<br>

### 🔶 How do I install Labshock?
Follow the [Quickstart Guide](https://github.com/zakharb/labshock/wiki/Quickstart-Guide) for step-by-step instructions.  
You can also watch installation videos for [Linux](https://youtu.be/CGpizCGcHBc) or [Windows](https://youtu.be/7PkIeSX6q6g).  

<br>

### 🔶 Can I run Labshock on ARM?
Yes, Labshock runs on ARM architectures via Docker Desktop’s emulation feature.  

### Can I run Labshock on a Mac with M1-M100 chips?
Yes, Labshock is compatible with Mac M1-M100 chips using Docker Desktop.  
Follow the [Quickstart Guide](https://github.com/zakharb/labshock/wiki/Quickstart-Guide) for setup instructions.

<br>

## 🟨 Troubleshooting

<br>

### 🔶 Why is the Network Swiftness web interface not working?
Ensure **Host Networking** is enabled in Docker Desktop:
1. Go to **Settings > Resources > Network**.
2. Check the **Enable host networking** option.  
See the [Wiki](https://github.com/zakharb/labshock/wiki/IDS-service) for more details.

<br>

### 🔶 Why am I getting a "PLC connect failed! Error: connect" error?
1. Log in to the OpenPLC dashboard at [http://localhost:8080](http://localhost:8080) (default credentials: `openplc/openplc`).
2. Start the PLC service.
3. Check the SCADA interface at [http://localhost:1881](http://localhost:1881). If it’s working, no further action is needed.  
See the [PLC Wiki](https://github.com/zakharb/labshock/wiki/PLC-service) for additional guidance.

<br>

### 🔶 Why don’t I see data in Network Swiftness, Pentest Fury, or Tidal Collector?
The free version of Labshock has a **time limit** for certain features. Verify your license status:
- For personal use, ensure you’re within the free version’s limits.
- For commercial use, a **Pro License** is required.  
Contact at [LinkedIn](https://www.linkedin.com/in/zakharb/) for licensing inquiries.

<br>

### 🔶 Why am I having problems running Labshock on a virtual machine (VM)?
Labshock is designed to run with **Docker Desktop**, and VM environments are not officially supported.  
Install Docker Desktop on your host machine and follow the [Quickstart Guide](https://github.com/zakharb/labshock/wiki/Quickstart-Guide) for a stable setup.

<br>

## Need More Help?
- Check the [Wiki Documentation](https://github.com/zakharb/labshock/wiki) for detailed guides.
- Watch tutorials on our [YouTube Channel](https://www.youtube.com/playlist?list=PLC93sRj_3EZ2Ydl1t5Kr6p4klYDLDEQUF).
- Join our [Discord community](https://discord.gg/bpmaQFfW76) for real-time support.
- For sponsorship, partnerships, or licensing inquiries, contact us via [LinkedIn](https://www.linkedin.com/in/zakharb/).

---
© 2025 Zakhar Bernhardt