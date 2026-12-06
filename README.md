# Docker Swarm for Resilience: High Availability & BCP/DRP Cluster

![Docker](https://img.shields.io/badge/Docker-Swarm-2496ED?style=flat&logo=docker&logoColor=white)
![Debian](https://img.shields.io/badge/OS-Debian%2012-A81D33?style=flat&logo=debian&logoColor=white)
![Nginx](https://img.shields.io/badge/Proxy-Nginx-009639?style=flat&logo=nginx&logoColor=white)
![MariaDB](https://img.shields.io/badge/Database-MariaDB-003545?style=flat&logo=mariadb&logoColor=white)

## 📖 Project Overview

This repository contains the architecture, configuration files, and testing procedures for deploying a resilient **Docker Swarm cluster** on Debian virtual machines. 

The primary objective of this infrastructure is to ensure **Business Continuity Planning (BCP / PCA)** and **Disaster Recovery Planning (DRP / PRA)** for critical containerized services through high availability, automated failover, and centralized persistent storage.

---

## 🏗️ Infrastructure Architecture

The cluster runs on a dedicated private network (`192.168.10.0/24`) composed of 4 Debian 12 virtual machines:

| Role | Hostname | IP Address | Minimum Resources |
| :--- | :--- | :--- | :--- |
| **Swarm Manager** | `swarm-manager` | `192.168.10.10` | 2 vCPU, 2 GB RAM |
| **Swarm Worker 1** | `swarm-worker1` | `192.168.10.11` | 2 vCPU, 2 GB RAM |
| **Swarm Worker 2** | `swarm-worker2` | `192.168.10.12` | 2 vCPU, 2 GB RAM |
| **NFS Storage Server** | `nfs-server` | `192.168.10.20` | 1 vCPU, 1 GB RAM, 20 GB Disk |

### Deployed Services
* **Internal Docker Registry:** Local repository for securely storing and distributing custom application images.
* **MariaDB:** High-availability relational database backed by NFS persistent storage and Docker Secrets.
* **PHP-FPM:** Replicated application runtime environment.
* **Nginx:** Reverse proxy and web server providing load balancing and routing mesh access.
* **VSCode Server (`code-server`):** Web-based collaborative IDE mounted directly to the application workspace.

---

## 🔒 Security & Network Hardening

* **Firewall (UFW):** Only essential ports are exposed:
  * `2377/tcp` (Cluster management — Manager only)
  * `7946/tcp & udp` (Node-to-node communication)
  * `4789/udp` (Overlay network VXLAN traffic)
  * `80/tcp & 443/tcp` (HTTP/HTTPS via Nginx)
  * `5000/tcp` (Internal Registry)
  * `2049/tcp` (NFS — restricted to `192.168.10.0/24`)
* **Network Isolation:** Database and PHP services communicate over an `internal: true` Docker Overlay network (`backend`), preventing direct external access.
* **Secrets Management:** Database credentials are injected at runtime using **Docker Secrets** rather than plaintext environment variables.

---

## 🚀 Quick Start & Deployment

### 1. Prerequisites
Ensure Docker Engine and `nfs-common` are installed on all Swarm nodes, and `nfs-kernel-server` is configured on `nfs-server` exporting `/srv/nfs/swarm`.

### 2. Initialize the Swarm Cluster
On `swarm-manager`:
```bash
docker swarm init --advertise-addr 192.168.10.10
```
Join `swarm-worker1` and `swarm-worker2` using the generated join token, then verify:
```bash
docker node ls
```

### 3. Deploy the Internal Registry
On `swarm-manager`:
```bash
docker service create --name registry \
  --publish published=5000,target=5000 \
  --mount type=volume,src=registry_data,dst=/var/lib/registry \
  registry:2
```

### 4. Create Docker Secrets
On `swarm-manager`:
```bash
echo "YourStrongRootPassword!" | docker secret create db_root_password -
echo "YourStrongAppPassword!" | docker secret create db_password -
```

### 5. Deploy the Production Stack
```bash
docker stack deploy -c docker-stack.yml prod_stack
docker stack services prod_stack
```

---

## 🧪 Testing & BCP/DRP Validation Procedures

### 1. Nominal Functionality Test
* **Routing Mesh:** Access `http://192.168.10.10`, `http://192.168.10.11`, and `http://192.168.10.12` to confirm the PHP application is reachable via any node in the cluster.
* **Live Development:** Access VSCode Server at `http://192.168.10.10:8443`, edit `index.php`, and verify immediate updates on the web frontend.

### 2. Container Failure Simulation (BCP / PCA)
1. Identify a running Nginx container on a worker node:
   ```bash
   docker ps | grep nginx
   ```
2. Forcefully terminate the container:
   ```bash
   docker rm -f <CONTAINER_ID>
   ```
3. **Expected Result:** On the Manager, run `docker service ps prod_stack_nginx`. Swarm immediately detects the failure and spawns a replacement replica with zero downtime.

### 3. Worker Node Failure Simulation (BCP / DRP)
1. Forcefully shut down `swarm-worker1`:
   ```bash
   sudo poweroff
   ```
2. **Expected Result:** On `swarm-manager`, `docker node ls` marks `swarm-worker1` as `Down`. Running `docker stack ps prod_stack` confirms that all tasks previously hosted on `worker1` are automatically rescheduled onto `worker2` with all data intact via the NFS mounts.

### 4. Backup & Recovery Strategy (DRP / PRA)
Automated daily database dumps are scheduled via `cron` on the Manager node:
```bash
0 2 * * * docker exec $(docker ps -q -f name=prod_stack_mariadb) mariadb-dump -u root -p$(cat /run/secrets/db_root_password) --all-databases > /mnt/backups/db_backup_$(date +\%F).sql
```

---

## 📂 Repository Structure

```text
.
├── docker-stack.yml      # Main Swarm stack definition
├── nginx/
│   └── default.conf      # Nginx reverse proxy & PHP-FPM configuration
├── src/
│   └── index.php         # Sample PHP application
├── docs/
│   └── test-report.md    # Detailed BCP/DRP test results & screenshots
└── README.md             # Project documentation
```

---

## 📚 References
* [Docker Swarm Mode Official Documentation](https://docs.docker.com/engine/swarm/)
* [Docker Secrets Management](https://docs.docker.com/engine/swarm/secrets/)
* [Docker CLI Swarm Reference](https://docs.docker.com/reference/cli/docker/swarm/)
