Follow these steps to get your virtual ICS lab up and running.

All main Distribution are supported: 
- Linux: Debian 12+ / Ubuntu 24+
- Windows: 10+
- MacOS v15+

Also Labshock is working under ARM architecture 😎

<br>

## 🟨 Install Docker on Debian & Ubuntu

- How to install Video: https://youtu.be/CGpizCGcHBc
- Check Official installation [Guides](https://docs.docker.com/engine/install/debian/)

<br>

## 🟨 Install Docker Desktop on MacOS & Windows
> For full support required version > v4.34

- How to install Video: https://youtu.be/7PkIeSX6q6g
- Download the Docker Desktop [Image](https://docs.docker.com/get-started/introduction/get-docker-desktop/)
- Open Installer & Follow instructions


<br><br>
## 🟨 Install Git

Check Official installation [Guides](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)


<br><br>
## 🟨 Install Labshock

Open your terminal and run:

```bash
# Clone repo
git clone https://github.com/zakharb/labshock.git
cd labshock/labshock

# Build Labshock
docker compose pull

# Run Labshock
docker compose up
```
<br><br>
## 🟨 Run/Stop Labshock

To start Labshock:

```bash
docker compose up
```

To start Labshock in background:

```bash
docker compose up -d
```

To stop Labshock:

```bash
docker compose --project-name labshock down 
```
<br><br>
## 🟨 Login Labshock

To login (username/pwd: labshock):

```bash
https://localhost
```

<br><br>
## 🟨 Update Labshock

Open your terminal and navigate to folder where Labshock located and run:

```bash
# Pull and build
git pull
cd labshock
docker compose down -v
docker compose pull

# Run Labshock
docker compose up
```


<br><br>
## 🟨 Cleanup Labshock

Stop all containers, remove images, volumes, etc
```bash
# Stop all containers
docker stop $(docker ps -aq)
# Remove all stopped containers
docker rm $(docker ps -aq)
# Removes all unused images
docker image prune -a  
# Volumes & Network 
docker volume rm $(docker volume ls -q)
docker network prune
# Clean system
docker system prune -a --volumes
docker system df
```

Next Steps: [Start configuring](https://github.com/zakharb/labshock/wiki/Configuration-guide) your lab!