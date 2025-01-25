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