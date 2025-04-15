Welcome to the Labshock installation guide! 

Follow these steps to get your virtual ICS lab up and running.

<br><br>
## 🟨 Prerequisites

Before installing Labshock, ensure you have the following:

1. **Operating System**:
- Linux: Debian Bookworm 12
- Linux: Ubuntu 24.04
- Windows: 10/11
- MacOS v15
   
2. **Docker**:
- Linux: Docker Engine
- Windows: Docker Desktop

3. **Git (optional)**

4. **Minimum System Requirements**:
   - RAM 2 GB
   - HDD 10 GB
   - A stable internet connection.


<br><br>
## 🟨 Install Docker

All main Distribution are supported: Windows, Linux, Mac.  
Also Labshock is working under ARM architecture

<br>

### 🔶 Install Docker on Debian

0. How to install Video: https://youtu.be/CGpizCGcHBc

1. Check Official installation [Guides](https://docs.docker.com/engine/install/debian/)

2. Uninstall old versions
```bash
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done
```

3. Set up Docker's apt repository
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

4. Install the Docker packages
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-compose
```

<br>

### 🔶 Install Docker on Ubuntu

0. How to install Video: https://youtu.be/CGpizCGcHBc

1. Check Official installation [Guides](https://docs.docker.com/engine/install/ubuntu/)

2. Uninstall old versions
```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```

3. Set up Docker's apt repository
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

4. Install the Docker packages
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-compose
```

<br>

### 🔶 Linux run & check docker
1. To run Docker without root privileges
```bash
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

2. Verify that the installation is successful by running the hello-world image
```bash
docker run hello-world
```

<br>

### 🔶 Install Docker on Windows  
> For working Network Swiftness required version > 4.34!

0. How to install Video: https://youtu.be/7PkIeSX6q6g  
1. If you are using VMs: enable "Virtualize intel VT-x/EPT or AMD-V/RVI" or "Nested VT-x/AMD-V" or similar options  
2. [System requirements](https://docs.docker.com/desktop/setup/install/windows-install/#system-requirements)
WSL version 1.1.3.0 or later.
3. Turn on the WSL 2 feature: refer to the [Microsoft documentation](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
4. Download the [installer](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-win-amd64) or from the [release notes](https://docs.docker.com/desktop/release-notes/)
5. Double-click `Docker Desktop Installer.exe` to run the installer.
6. When prompted, ensure the Use WSL 2 instead of Hyper-V option on the Configuration page is selected.
7. If your system only supports one of the two options, you won't be able to select which backend to use.
8. Follow the instructions on the installation wizard to authorize the installer and proceed with the install.
9. When the installation is successful, select Close to complete the installation process.
10. Enable Host network in settings!
11. Start Docker Desktop

<br>

### 🔶 Install Docker on MacOS
> use Podman Desktop application version > 1.15.0

1. Install `Compose` extension by going to settings and then resources in Podman Desktop application : v2.32.4 
2. Verify Compose version with command:
```bash
podman compose version
```
3. Add path, if its not already there with this command:
```bash
echo $PATH
export PATH=$PATH:/usr/local/bin
```
4. Use `podman` command instead of `docker`


<br><br>
## 🟨 Install Git

1. Check Official installation [Guides](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

2. Use apt to install on Linux
```bash
sudo apt install git-all
```

3. Download from [website](https://git-scm.com/download/win) and click install on Windows


<br><br>
## 🟨 Install Labshock

1. Open your terminal (Linux/Mac) or Command Prompt (Windows)

2. Run the following command:
```bash
git clone https://github.com/zakharb/labshock.git
cd labshock/labshock
```

3. Build Labshock
```bash
docker-compose build
```

4. Run Labshock
```bash
docker-compose up
```


<br><br>
## 🟨 Update Labshock

1. Navigate to folder where Labshock located

2. Open your terminal (Linux/Mac) or Command Prompt (Windows, Shift + Right Click -> Run cmd)

3. Run update commands
```bash
git pull
cd labshock
docker-compose down -v
docker-compose build
```

5. Run Labshock
```bash
docker-compose up
```


<br><br>
## 🟨 Cleanup Labshock

0. Stop all containers, remove images, volumes, etc
```
docker stop $(docker ps -aq) # Stop all containers
docker rm $(docker ps -aq)   # Remove all stopped containers
docker image prune -a  # Removes all unused images
docker volume rm $(docker volume ls -q)
docker network prune  # Remove all unused networks
docker system prune -a --volumes
docker system df

```

Next Steps: Start configuring your lab! Visit the Labshock [Configuration Guide](#) to learn more.

Happy testing with Labshock!