# Environment Setup Methodology

This is the step-by-step setup I used to build the OpenCTI lab on an Ubuntu virtual machine and connect it to the AlienVault OTX feed. Every step has a matching screenshot in [`assets/setup/`](../assets/setup/).

> **Security note:** passwords, tokens and API keys below are placeholders. Never commit your real `.env` file, and blur or crop secrets in screenshots before publishing them.

## Contents
- [Part A: Install Docker and OpenCTI](#part-a-install-docker-and-opencti)
- [Part B: Connect OpenCTI to AlienVault OTX](#part-b-connect-opencti-to-alienvault-otx)

## Part A: Install Docker and OpenCTI

### Step 1: Update the VM

This refreshes the list of available software so everything installs at its latest version.

```bash
sudo apt-get update
```

![Step 1: Update the VM](../assets/setup/step-01-apt-update.png)

### Step 2: Correct dpkg manually

This repairs any package installation that was left half-finished.

```bash
sudo dpkg --configure -a
```

![Step 2: Correct dpkg manually](../assets/setup/step-02-dpkg-configure.png)

### Step 3: Install the CA certificate and curl

These let the VM download from secure websites and verify them.

```bash
sudo apt-get install ca-certificates curl
```

![Step 3: Install the CA certificate and curl](../assets/setup/step-03-ca-certificates-curl.png)

### Step 4: Add Docker's repository

This creates a folder for Docker's key, adds Docker's official key, and adds Docker's software source so the VM can install Docker from Docker itself.

```bash
# Create directory for Docker's keyring
sudo install -m 0755 -d /etc/apt/keyrings

# Add Docker's official GPG key
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker's repository to Apt sources
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package index again
sudo apt-get update
```

![Step 4: Add Docker's repository](../assets/setup/step-04-docker-repository.png)

### Step 5: Install Docker Engine and the Compose plugin

Docker runs OpenCTI's parts as containers, and Compose starts them all together.

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

![Step 5: Install Docker Engine and the Compose plugin](../assets/setup/step-05-install-docker.png)

### Step 6: Quick sanity check

This confirms Docker and Compose installed correctly.

```bash
sudo docker --version
sudo docker compose version
```

![Step 6: Quick sanity check](../assets/setup/step-06-sanity-check.png)

### Step 7: Check the Git version

Git is needed to download the OpenCTI files. If it is not already installed, install it with `sudo apt install git`.

```bash
git --version

# only if Git is not installed:
sudo apt install git
```

![Step 7: Check the Git version](../assets/setup/step-07-git-version.png)

### Step 8: Create the OpenCTI directory and clone the repository

This makes a working folder under `/opt` and downloads OpenCTI's official Docker files into it.

```bash
cd /opt
sudo mkdir -p openCTI
cd openCTI
sudo git clone https://github.com/OpenCTI-Platform/docker.git
```

![Step 8: Create the OpenCTI directory and clone the repository](../assets/setup/step-08-clone-repo.png)

### Step 9: Confirm the Docker folder is present

```bash
ls -l
```

![Step 9: Confirm the Docker folder is present](../assets/setup/step-09-confirm-docker-folder.png)

### Step 10: Open the docker folder and list its contents

```bash
cd docker
ls -la
```

![Step 10: Open the docker folder and list its contents](../assets/setup/step-10-list-docker-contents.png)

### Step 11: Create the .env file

This copies the sample settings file so I have my own version to edit.

```bash
sudo cp .env.sample .env
```

![Step 11: Create the .env file](../assets/setup/step-11-create-env.png)

### Step 12: Change ownership so the file can be edited

```bash
sudo chown -R $USER:$USER /opt/openCTI
```

![Step 12: Change ownership so the file can be edited](../assets/setup/step-12-chown.png)

### Step 13: Edit the .env file

Opens the settings file. I changed the values below, then saved and exited. Generate your own passwords, UUIDs and keys, and never publish the real values.

```bash
nano .env
```

Values changed inside the file:

```bash
MINIO_ROOT_USER=opencti
MINIO_ROOT_PASSWORD=<your password>
RABBITMQ_DEFAULT_USER=opencti
RABBITMQ_DEFAULT_PASSWORD=<your password>
OPENSEARCH_ADMIN_PASSWORD=<your password>
OPENCTI_HOST=<your IP address>
OPENCTI_PORT=8080
OPENCTI_ADMIN_PASSWORD=<your password>
OPENCTI_ADMIN_TOKEN=<UUID from an online UUID generator>
OPENCTI_HEALTHCHECK_ACCESS_KEY=<UUID from an online UUID generator>
OPENCTI_ENCRYPTION_KEY=<generate with: openssl rand -base64 32>
```

![Step 13: Edit the .env file](../assets/setup/step-13-edit-env.png)
![Step 13: Edit the .env file](../assets/setup/step-13-edit-env-b.png)

### Step 14: Start the Docker service

```bash
sudo systemctl start docker.service
```

![Step 14: Start the Docker service](../assets/setup/step-14-start-docker.png)

### Step 15: Confirm Docker is running

```bash
sudo systemctl status docker.service
```

![Step 15: Confirm Docker is running](../assets/setup/step-15-docker-status.png)

### Step 16: Bring the stack up

This starts every OpenCTI component in the background. It can take a while.

```bash
sudo docker compose up -d
```

![Step 16: Bring the stack up](../assets/setup/step-16-compose-up.png)

### Step 17: Open OpenCTI in the browser

Once everything was confirmed done and healthy, I opened the browser and went to the IP address set in the `.env` file.

```
http://<your_ip_address>:8080
```

![Step 17: Open OpenCTI in the browser](../assets/setup/step-17-open-opencti.png)

## Part B: Connect OpenCTI to AlienVault OTX

### Step 18: Find the connector code

I searched for "OpenCTI connectors GitHub" and went to the `external-import` folder, then selected `alienvault` → `docker-compose.yml`.

![Step 18: Find the connector code](../assets/setup/step-18-find-connector.png)
![Step 18: Find the connector code](../assets/setup/step-18-find-connector-b.png)
![Step 18: Find the connector code](../assets/setup/step-18-find-connector-c.png)

### Step 19: Copy the connector configuration

I clicked **Raw** and copied the code from `connector` all the way down to `restart: always`.

![Step 19: Copy the connector configuration](../assets/setup/step-19-copy-connector.png)

### Step 20: Generate an AlienVault API key

I signed in to AlienVault OTX and generated an API key.

![Step 20: Generate an AlienVault API key](../assets/setup/step-20-otx-api-key.png)

### Step 21: Edit docker-compose.yml

Back in the terminal, I opened the file for editing, scrolled to the end of the file, under the OpenCTI `depends_on` condition, and pasted the copied connector code.

```bash
nano docker-compose.yml
```

![Step 21: Edit docker-compose.yml](../assets/setup/step-21-edit-compose.png)

### Step 22: Add the API key and start date

I pasted the API key from AlienVault into `ALIENVAULT_API_KEY`, then edited `ALIENVAULT_PULSE_START_TIMESTAMP` to the date I wanted to start pulling pulses from.

![Step 22: Add the API key and start date](../assets/setup/step-22-api-key-timestamp.png)

### Step 23: Save and bring up the connector

```bash
sudo docker compose up -d connector-alienvault
```

![Step 23: Save and bring up the connector](../assets/setup/step-23-start-connector.png)

### Step 24: Check progress in OpenCTI

I went back to the OpenCTI dashboard to check that data was coming in.

![Step 24: Check progress in OpenCTI](../assets/setup/step-24-check-ingestion.png)

### Step 25: Find the organisation under analysis

I navigated to **Entities → Organization** and searched for the company of interest. Once all the data had been ingested, the analysis could properly begin.

![Step 25: Find the organisation under analysis](../assets/setup/step-25-find-organisation.png)

---
Next: [Challenges and lessons learned](03-challenges-and-lessons.md) · [Main report](report/00-executive-summary-and-overview.md)
