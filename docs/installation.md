# Home SOC Lab - Installation Guide

## 1. Overview

This guide documents the environment setup, Wazuh deployment, and basic operational procedures used in the Home SOC Lab.

The laboratory consists of a Windows 11 endpoint monitored by a Wazuh Agent and a single-node Wazuh deployment running through Docker Compose inside Ubuntu 24.04 on WSL2.

The deployment includes:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

This guide documents the validated configuration of the laboratory and provides instructions for starting, stopping, and verifying the environment.

## 2. Prerequisites

### 2.1. Host Requirements

| Component | Configuration |
|---|---|
| Operating System | Windows 11 Home |
| Windows Version | 26H2 |
| Windows Build | 26300.10253 |
| Processor | Intel Core i5-13420H |
| CPU | 8 cores / 12 logical processors |
| Physical RAM | Approximately 15.71 GB |
| Virtualization | WSL2 |

### 2.2. Software Requirements

| Component | Version |
|---|---|
| WSL | 2.7.10.0 |
| WSL Kernel | 6.18.33.2 |
| Ubuntu | 24.04.5 LTS |
| Docker Engine | 29.10.2 |
| Docker Compose | 5.8.1 |
| Git | Required |
| Wazuh | 4.14.11 |

The Docker Engine is installed natively inside Ubuntu. Docker Desktop is not used as the container runtime for this deployment.

## 3. Windows and WSL2 Setup

The laboratory uses Windows Subsystem for Linux 2 (WSL2) to provide the Linux environment required by Docker Engine.

The configured Ubuntu distribution is named `Ubuntu-24.04`.

### 3.1. Verify WSL Installation

Run the following commands in Windows PowerShell:

```powershell
wsl --version
wsl --list --verbose
```

The Ubuntu distribution should use WSL version 2.

### 3.2. Verify Ubuntu

Inside the Ubuntu terminal:

```bash
cat /etc/os-release
uname -r
```

Expected environment:

- Ubuntu 24.04.5 LTS
- Linux kernel 6.18.33.2-microsoft-standard-WSL2

## 4. Docker Engine Installation

Docker Engine is installed directly inside Ubuntu 24.04 using the official Docker packages.

The deployment uses Docker Engine rather than Docker Desktop.

### 4.1. Verify Docker

Inside Ubuntu:

```bash
docker --version
docker compose version
```

Validated versions:

- Docker Engine 29.10.2
- Docker Compose 5.8.1

### 4.2. Docker Installation Reference

For a clean Ubuntu installation, follow the official Docker Engine installation guide:

https://docs.docker.com/engine/install/ubuntu/

The required components include:

- Docker Engine (`docker-ce`)
- Docker CLI (`docker-ce-cli`)
- containerd
- Docker Buildx
- Docker Compose plugin

The existing laboratory has already been configured and does not require reinstalling Docker.

### 4.3. Wazuh Indexer Kernel Requirements

The Wazuh Indexer requires the Linux kernel parameter `vm.max_map_count` to be set to at least `262144`.

Verify the current value inside Ubuntu:

```bash
sysctl vm.max_map_count
```

If the value is lower than the required minimum, apply the following setting:

```bash
sudo sysctl -w vm.max_map_count=262144
```

This command applies the setting immediately at runtime. However, the change is not persistent by itself and may need to be reapplied after WSL shuts down or restarts.

After restarting WSL, verify the value again using `sysctl vm.max_map_count`. If it is below `262144`, reapply the setting.

For further information, refer to the official Wazuh Docker deployment documentation.

## 5. Wazuh Docker Deployment

### 5.1. Repository

The laboratory uses the official Wazuh Docker repository:

https://github.com/wazuh/wazuh-docker

Validated repository information:

| Property | Value |
|---|---|
| Repository | `wazuh/wazuh-docker` |
| Release tag | `v4.14.11` |
| Commit | `5eb6bcd` |
| Deployment type | Single-node |

The repository is maintained under:

`vendor/wazuh-docker/`

For a clean deployment, clone the required version:

```bash
mkdir -p ~/home-soc-lab/vendor

git clone --branch v4.14.11 \
    https://github.com/wazuh/wazuh-docker.git \
    ~/home-soc-lab/vendor/wazuh-docker
```

### 5.2. Deployment Directory

Navigate to the single-node deployment directory:

```bash
cd ~/home-soc-lab/vendor/wazuh-docker/single-node
```

The deployment uses the repository's original `docker-compose.yml` configuration.

### 5.3. Start the Initial Deployment

Before starting the containers for the first time, generate the certificates required by the Wazuh components.

From the `single-node` directory, execute:

```bash
sudo docker compose -f generate-indexer-certs.yml run --rm generator
```

The certificate generator creates the TLS certificates used by the Wazuh components.

After certificate generation completes successfully, start the environment:

```bash
sudo docker compose up -d
```

The command creates and starts the Wazuh containers in detached mode.

Verify the deployment:

```bash
sudo docker compose ps
```

The expected services are:

| Service | Container |
|---|---|
| Wazuh Manager | `single-node-wazuh.manager-1` |
| Wazuh Indexer | `single-node-wazuh.indexer-1` |
| Wazuh Dashboard | `single-node-wazuh.dashboard-1` |

All three containers should be running before proceeding.

**Important:** Certificate generation is required only during the initial deployment and should not be repeated during normal laboratory startup or shutdown. The generated certificates and private keys are sensitive deployment artifacts and must not be committed or published to GitHub.

## 6. Environment Configuration

### 6.1. Container Services

The single-node deployment uses three central Wazuh components.

| Component | Responsibility |
|---|---|
| Manager | Event collection, decoding, analysis, and alert generation |
| Indexer | Security data indexing and storage |
| Dashboard | Alert visualization and event investigation |

### 6.2. Port Configuration

The current Docker Compose configuration publishes the following host ports:

| Component | Host Address | Container Port |
|---|---|---|
| Wazuh Manager | `127.0.0.1:1514` | 1514/TCP |
| Wazuh Manager | `127.0.0.1:1515` | 1515/TCP |
| Wazuh Dashboard | `127.0.0.1:8443` | 5601/TCP |

The Indexer uses port 9200/TCP for internal Docker communication. It is not published on a host port in the current deployment.

The Manager ports are bound to the local host interface rather than exposed on all network interfaces.

### 6.3. Credentials and Secrets

Wazuh credentials and sensitive configuration files are maintained separately from the public project documentation.

The following information must never be committed to the public repository:

- Passwords
- Password hashes
- Private keys
- Private certificates
- Enrollment credentials
- Sensitive environment files

The `private-backup/` and `vendor/` directories are excluded through `.gitignore`.

## 7. Custom Wazuh Detection Rules

Custom detection rules are maintained inside the Wazuh Manager configuration.

The active configuration file is:

`/var/ossec/etc/rules/local_rules.xml`

The project maintains a version-controlled copy of the custom Windows local discovery rules at:

`configurations/wazuh/custom-rules/local-discovery-rules.xml`

The repository artifact contains the five custom rules:

- 100100
- 100101
- 100102
- 100104
- 100105

The active Manager configuration also contains the original Wazuh example rule `100001`.

Therefore, the project XML file is a custom-rule configuration fragment and must not directly replace the complete Manager `local_rules.xml` file.

After modifying the active Manager rules, validate the configuration:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    /var/ossec/bin/wazuh-analysisd -t
```

A successful validation should return exit code `0`.

## 8. Windows Agent Deployment

The monitored endpoint runs the Wazuh Agent directly on Windows 11 Home.

Validated configuration:

| Property | Value |
|---|---|
| Operating System | Windows 11 Home |
| Agent Version | 4.14.11 |
| Agent ID | 001 |
| Agent Name | `WIN10-HOME-LAB` (custom identifier; not OS version) |

**Note:** `WIN10-HOME-LAB` is a custom identifier assigned to the Wazuh agent during enrollment. The `WIN10` portion is part of the agent name and does not indicate the endpoint's operating system version. The monitored endpoint runs Windows 11 Home.

The Agent collects Windows security and PowerShell operational events and forwards them to the Wazuh Manager.

### 8.1. Verify the Windows Agent Service

Run in Windows PowerShell:

```powershell
Get-Service WazuhSvc
```

### 8.2. Verify Agent Connection

Inside Ubuntu:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    /var/ossec/bin/agent_control -i 001
```

The expected status is:

`Active`

For a fresh Windows Agent installation, follow the official Wazuh deployment documentation:

https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html

Agent enrollment credentials and endpoint-specific connection settings must be configured separately and must not be published.

## 9. Dashboard Access

The Wazuh Dashboard is exposed locally through HTTPS.

### 9.1. Windows Hosts Configuration

The Dashboard certificate uses the hostname `wazuh.dashboard`.

The Windows hosts file contains:

```text
127.0.0.1 wazuh.dashboard
```

Hosts file location:

`C:\Windows\System32\drivers\etc\hosts`

This hostname mapping is necessary because the certificate is issued for `wazuh.dashboard`, not `localhost`.

If the mapping is newly added or modified, refresh the Windows DNS resolver cache:

```powershell
ipconfig /flushdns
```

### 9.2. Access the Dashboard

Open the following address in a web browser:

https://wazuh.dashboard:8443

The certificate hostname must match the address used to access the Dashboard.

If the browser reports an untrusted certificate authority, verify the certificate chain and trust configuration. Do not disable certificate verification.

## 10. Starting and Stopping the Laboratory

### 10.1. Start the Laboratory

Open Ubuntu-24.04 and navigate to:

```bash
cd ~/home-soc-lab/vendor/wazuh-docker/single-node
```

Start the existing containers:

```bash
sudo docker compose start
```

Verify container status:

```bash
sudo docker compose ps
```

Verify the Wazuh Manager:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    /var/ossec/bin/wazuh-control status
```

The following services should be running:

- `wazuh-analysisd`
- `wazuh-remoted`
- `wazuh-logcollector`
- `wazuh-modulesd`
- `wazuh-db`
- `wazuh-apid`

Some optional services, such as the cluster daemon and mail daemon, may correctly appear as not running in this single-node environment.

Verify the monitored endpoint:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    /var/ossec/bin/agent_control -i 001
```

The agent should report `Active`.

### 10.2. Stop the Laboratory

Navigate to the single-node deployment directory:

```bash
cd ~/home-soc-lab/vendor/wazuh-docker/single-node
```

Stop the containers:

```bash
sudo docker compose stop
```

This stops the services while preserving their containers and persistent data.

Verify the result:

```bash
sudo docker compose ps
```

### 10.3. Optional: Shut Down WSL2

After stopping the containers, WSL2 can be shut down from Windows PowerShell:

```powershell
wsl --shutdown
```

This stops running WSL distributions and releases their allocated resources.

It does not delete the project files, Docker volumes, or configuration data.

### 10.4. Resume the Laboratory

When returning to the laboratory:

1. Open the `Ubuntu-24.04` distribution.
2. Navigate to the single-node directory.
3. Run `sudo docker compose start`.
4. Verify the containers and Manager services.
5. Confirm that the Windows Agent is active.
6. Open the Wazuh Dashboard.

For normal shutdown and resumption, avoid commands that remove persistent volumes.

In particular, do not use:

```bash
docker compose down -v
```

This command removes the associated named volumes and can delete persistent Wazuh data.

## 11. Troubleshooting

### 11.1. Containers Are Not Running

Check the deployment:

```bash
sudo docker compose ps -a
```

Inspect container logs:

```bash
sudo docker logs --tail 100 single-node-wazuh.manager-1
```

### 11.2. Manager Services Are Not Running

Check the internal service status:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    /var/ossec/bin/wazuh-control status
```

Inspect Manager logs:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    tail -n 80 /var/ossec/logs/ossec.log
```

### 11.3. Agent Is Disconnected

Check the registered agent:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    /var/ossec/bin/agent_control -i 001
```

Also verify that the Windows Wazuh Agent service is running.

### 11.4. Dashboard Certificate Domain Error

If accessing `https://localhost:8443` produces `SSL_ERROR_BAD_CERT_DOMAIN`, use the hostname matching the certificate:

`https://wazuh.dashboard:8443`

Verify the Windows hosts file contains:

```text
127.0.0.1 wazuh.dashboard
```

### 11.5. Wazuh Rule Validation Errors

Validate the Manager configuration:

```bash
sudo docker exec single-node-wazuh.manager-1 \
    /var/ossec/bin/wazuh-analysisd -t
```

Review the returned error messages before restarting the Manager.

## 12. References

- [Wazuh Documentation - Docker Deployment](https://documentation.wazuh.com/current/deployment-options/docker/index.html)
- [Wazuh Docker Repository](https://github.com/wazuh/wazuh-docker)
- [Wazuh Agent Installation Guide](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html)
- [Docker Engine Installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Microsoft - Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)

## 13. Related Documentation

- [Architecture](architecture.md)
- [Detection Scenarios](detection-scenarios.md)
- [Windows Local Discovery Detection and Correlation](detections/local-discovery-correlation.md)
