# Home SOC Lab - Architecture

## 1. Overview

The Home SOC Lab is a single-node security monitoring environment designed to provide practical experience with Security Information and Event Management (SIEM), endpoint telemetry collection, detection engineering, and security event investigation.

The laboratory is hosted on a Windows 11 laptop, using Windows Subsystem for Linux 2 (WSL2) to run an Ubuntu 24.04 environment with Docker Engine.

Wazuh is deployed through Docker Compose using three main components:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

A Wazuh Agent installed directly on the Windows endpoint collects security telemetry and forwards events to the Manager.

## 2. Infrastructure Components

| Component | Role | Configuration |
|---|---|---|
| Windows 11 Home | Monitored endpoint | Host operating system |
| WSL2 | Linux virtualization environment | Ubuntu 24.04 |
| Docker Engine | Container runtime | Native installation inside Ubuntu |
| Docker Compose | Container orchestration | Single-node deployment |
| Wazuh Manager | Event collection, analysis and detection | 4.14.11 |
| Wazuh Indexer | Security data indexing and storage | 4.14.11 |
| Wazuh Dashboard | Alert visualization and investigation | 4.14.11 |
| Wazuh Agent | Windows endpoint monitoring | 4.14.11 |

## 3. High-Level Architecture

The following diagram illustrates the communication between the monitored endpoint and the SIEM components.

```text
+--------------------------------------------------+
|              Windows 11 Home Host                |
|                                                  |
|  +--------------------------------------------+  |
|  |              Wazuh Agent                   |  |
|  |                                            |  |
|  |  Security Event Log                        |  |
|  |  - Event ID 4688 (Process Creation)        |  |
|  |                                            |  |
|  |  PowerShell Operational Log                |  |
|  |  - Event ID 4104 (Script Block Logging)    |  |
|  +----------------------+---------------------+  |
|                         |                        |
+-------------------------|------------------------+
                          |
                          | Security telemetry
                          |
                          v
+--------------------------------------------------+
|                 WSL2 Environment                 |
|                                                  |
|  +--------------------------------------------+  |
|  |             Ubuntu 24.04                   |  |
|  |                                            |  |
|  |  +--------------------------------------+  |  |
|  |  |          Docker Compose              |  |  |
|  |  |                                      |  |  |
|  |  |  +--------------------------------+  |  |  |
|  |  |  |        Wazuh Manager           |  |  |  |
|  |  |  |                                |  |  |  |
|  |  |  | - Event decoding               |  |  |  |
|  |  |  | - Rule evaluation              |  |  |  |
|  |  |  | - Alert generation             |  |  |  |
|  |  |  +---------------+----------------+  |  |  |
|  |  |                  |                   |  |  |
|  |  |                  | Alerts            |  |  |
|  |  |                  v                   |  |  |
|  |  |  +--------------------------------+  |  |  |
|  |  |  |         Wazuh Indexer          |  |  |  |
|  |  |  |                                |  |  |  |
|  |  |  | - Data indexing                |  |  |  |
|  |  |  | - Searchable security data     |  |  |  |
|  |  |  +---------------+----------------+  |  |  |
|  |  |                  |                   |  |  |
|  |  |                  | Indexed data      |  |  |
|  |  |                  v                   |  |  |
|  |  |  +--------------------------------+  |  |  |
|  |  |  |        Wazuh Dashboard         |  |  |  |
|  |  |  |                                |  |  |  |
|  |  |  | - Alert visualization          |  |  |  |
|  |  |  | - Threat hunting               |  |  |  |
|  |  |  | - Event investigation          |  |  |  |
|  |  |  +--------------------------------+  |  |  |
|  |  +--------------------------------------+  |  |
|  +--------------------------------------------+  |
+--------------------------------------------------+
```

## 4. Data Collection and Processing

### 4.1. Windows Endpoint

The Wazuh Agent monitors security-related Windows event sources.

The currently documented detection scenario uses two primary telemetry sources:

| Event Source | Event ID | Purpose |
|---|---|---|
| Windows Security | 4688 | Process creation monitoring |
| PowerShell Operational | 4104 | PowerShell Script Block Logging |

Event ID 4688 provides process creation information, while Event ID 4104 records PowerShell script block activity.

These sources enable the detection rules to identify specific local discovery commands and processes.

### 4.2. Wazuh Manager

The Manager receives events from the Windows Agent and processes them through its decoding and rule evaluation engine.

Its responsibilities include:

- Receiving endpoint telemetry.
- Decoding collected events.
- Evaluating built-in and custom detection rules.
- Applying correlation conditions.
- Generating security alerts.

Custom detection rules are maintained in the Manager configuration under:

`/var/ossec/etc/rules/local_rules.xml`

### 4.3. Wazuh Indexer

The Indexer stores and indexes security data produced by the Wazuh environment.

It enables the Dashboard to retrieve and search collected alerts and other indexed information.

### 4.4. Wazuh Dashboard

The Dashboard provides the graphical interface used to monitor the environment and investigate security events.

Its main uses in this laboratory include:

- Reviewing generated alerts.
- Searching for specific rule IDs.
- Inspecting event details.
- Investigating detection scenarios.
- Collecting visual evidence of test results.

## 5. Network Configuration

The Docker Compose deployment publishes selected services on the local host interface.

| Service | Host Binding | Container Port | Purpose |
|---|---|---|---|
| Wazuh Manager | `127.0.0.1:1514` | 1514/TCP | Agent communication |
| Wazuh Manager | `127.0.0.1:1515` | 1515/TCP | Agent enrollment |
| Wazuh Dashboard | `127.0.0.1:8443` | 5601/TCP | Web interface |

The Indexer uses port 9200/TCP for internal communication within the Docker deployment and is not published on a host port in the current configuration.

The Dashboard is accessed locally through HTTPS:

`https://wazuh.dashboard:8443`

The hostname `wazuh.dashboard` is mapped to `127.0.0.1` in the Windows hosts file to match the hostname configured in the Dashboard certificate.

## 6. Deployment Model

The laboratory uses a single-node Docker Compose deployment.

All three Wazuh components run as separate containers within the same Docker environment.

The deployment is intended for a personal, controlled learning environment rather than a production SOC infrastructure.

The current architecture does not provide:

- High availability.
- Multi-node clustering.
- Distributed SIEM infrastructure.
- Separate physical or virtual endpoint networks.
- Production-grade redundancy.

## 7. Security and Isolation Considerations

The laboratory runs on a personal Windows endpoint rather than a dedicated virtual machine.

Therefore, testing procedures prioritize minimizing unnecessary modifications to the host operating system.

Security considerations include:

- Using read-only commands when possible.
- Limiting tests to controlled activities.
- Avoiding unnecessary firewall changes.
- Protecting credentials and private certificates.
- Keeping backups and local dependencies outside the public Git repository.
- Sanitizing security evidence before publication.

## 8. Related Documentation

- [Installation Guide](installation.md)
- [Detection Scenarios](detection-scenarios.md)
- [Windows Local Discovery Detection and Correlation](detections/local-discovery-correlation.md)

## 9. Future Architecture Improvements

Potential future improvements include:

- Adding a dedicated Linux endpoint.
- Expanding Windows and Linux telemetry collection.
- Integrating additional security monitoring tools.
- Evaluating Security Onion as a complementary monitoring platform.
- Implementing additional detection and automated investigation workflows.
