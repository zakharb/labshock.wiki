# Getting Started: How to Install Labshock

Welcome to the Labshock installation guide! Follow these steps to get your virtual ICS lab up and running.

---

## Prerequisites

Before installing Labshock, ensure you have the following:

1. **Operating System**:
- Linux: Debian Bookworm 12
- Windows: 10/11
   
2. **Docker**:
- Linux: Docker Engine
- Windows: Docker Desktop

4. **Minimum System Requirements**:
   - RAM 2 GB
   - HDD 10 GB
   - A stable internet connection.

---

## Installation Steps Linux

1. Check Official installation [Guides](https://docs.docker.com/engine/install/)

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
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

6. To run Docker without root privileges
```bash
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```

5. Verify that the installation is successful by running the hello-world image
```bash
docker run hello-world
```


## Installation Steps Windows

1. [System requirements](https://docs.docker.com/desktop/setup/install/windows-install/#system-requirements)
WSL version 1.1.3.0 or later.

- Windows 11 64-bit: Home or Pro version 22H2 or higher, or Enterprise or Education version 22H2 or higher.
- Windows 10 64-bit: Minimum required is Home or Pro 22H2 (build 19045) or higher, or Enterprise or Education 22H2 (build 19045) or higher.
- Turn on the WSL 2 feature on Windows. For detailed instructions, refer to the [Microsoft documentation](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
- For more information on setting up WSL 2 with Docker Desktop, see [WSL](https://docs.docker.com/desktop/features/wsl/).

2. Download the [installer](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-win-amd64) or from the [release notes](https://docs.docker.com/desktop/release-notes/)

3. Double-click Docker Desktop Installer.exe to run the installer.

4. When prompted, ensure the Use WSL 2 instead of Hyper-V option on the Configuration page is selected or not depending on your choice of backend.
5. If your system only supports one of the two options, you won't be able to select which backend to use.
6. Follow the instructions on the installation wizard to authorize the installer and proceed with the install.
7. When the installation is successful, select Close to complete the installation process.
8. Start Docker Desktop


Welcome to the Labshock installation guide! 

Follow these steps to get your virtual ICS lab up and running.

Before installing Labshock, ensure you have installed [Docker](https://github.com/zakharb/labshock/wiki/How-to-Install-Docker)

## Installation Steps

1. Open your terminal (Linux/Mac) or Command Prompt (Windows)

2. Run the following command:
```bash
git clone https://github.com/zakharb/labshock.git
cd labshock
```

3. Build Labshock
```bash
docker-compose build
```

4. Run Labshock
```bash
docker-compose up
```

## Update Steps


1. Navigate to folder where Labshock located

2. Open your terminal (Linux/Mac) or Command Prompt (Windows, Shift + Right Click -> Run cmd)

3. Run update commands
```bash
git pull
cd labshock
docker-compose build
```

5. Run Labshock
```bash
docker-compose up
```

---

**Next Steps:** Install Labshock! Visit the [Labshock Installation Guide](https://github.com/zakharb/labshock/wiki/How-to-Install-Labshock) to learn more.
