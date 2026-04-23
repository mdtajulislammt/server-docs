<div align="center">

# 🚀 n8n Self-Hosted Deployment

### Production-Ready Workflow Automation on Docker

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Let's Encrypt](https://img.shields.io/badge/SSL-Let's%20Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white)](https://letsencrypt.org)

**Domain:** `tensor.pixelstack.cloud`

---

_A battle-tested, production-grade deployment guide for running n8n as a self-hosted workflow automation platform on a VPS, secured behind Nginx with automated SSL certificate management._

</div>

---

## 📑 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Prerequisites](#-prerequisites)
- [Infrastructure](#-infrastructure)
- [Directory Structure](#-directory-structure)
- [Step-by-Step Setup Guide](#-step-by-step-setup-guide)
  - [1. Initial Server Hardening](#1-initial-server-hardening)
  - [2. Docker Installation](#2-docker-installation)
  - [3. Directory & Permission Management](#3-directory--permission-management)
  - [4. Docker Compose Configuration](#4-docker-compose-configuration)
  - [5. Deploying with Docker Compose](#5-deploying-with-docker-compose)
  - [6. Nginx Reverse Proxy Configuration](#6-nginx-reverse-proxy-configuration)
  - [7. SSL Certificate with Certbot](#7-ssl-certificate-with-certbot)
- [Maintenance & Operations](#-maintenance--operations)
- [Troubleshooting](#-troubleshooting)
- [Security Best Practices](#-security-best-practices)
- [Backup Strategy](#-backup-strategy)
- [Scaling & Future Considerations](#-scaling--future-considerations)
- [References](#-references)

---

## 🏗 Architecture Overview

```
                    ┌─────────────────────────────────────────────────────┐
                    │                   Ubuntu 24.04 LTS (VPS)           │
                    │                                                     │
  Internet          │  ┌───────────────┐       ┌──────────────────────┐  │
  ─────────────►    │  │   Nginx       │       │   Docker Engine      │  │
  HTTPS :443        │  │  (Host)       │──────►│                      │  │
  ─────────────►    │  │               │ :5678 │  ┌────────────────┐  │  │
  HTTP  :80         │  │  • SSL Termination    │  │   n8n          │  │  │
  (redirect)        │  │  • WebSocket Proxy    │  │   Container    │  │  │
                    │  │  • Reverse Proxy      │  │                │  │  │
                    │  └───────────────┘       │  │  Port: 5678    │  │  │
                    │                          │  └───────┬────────┘  │  │
                    │                          │          │           │  │
                    │                          │  ┌───────▼────────┐  │  │
                    │                          │  │   n8n_data     │  │  │
                    │                          │  │   (Volume)     │  │  │
                    │                          │  │   Persistent   │  │  │
                    │                          │  └────────────────┘  │  │
                    │                          └──────────────────────┘  │
                    │                                                     │
                    │  ┌───────────────┐                                  │
                    │  │  Certbot      │                                  │
                    │  │  (SSL Certs)  │                                  │
                    │  └───────────────┘                                  │
                    │                                                     │
                    │  ┌───────────────┐                                  │
                    │  │  UFW Firewall │                                  │
                    │  │  22/80/443    │                                  │
                    │  └───────────────┘                                  │
                    └─────────────────────────────────────────────────────┘
```

**Request Flow:**

| Step | Component    | Action                                           |
| ---- | ------------ | ------------------------------------------------ |
| 1    | Client       | Sends HTTPS request to `tensor.pixelstack.cloud` |
| 2    | DNS          | Resolves domain to VPS public IP                 |
| 3    | UFW Firewall | Allows traffic on ports 80/443                   |
| 4    | Nginx        | Terminates SSL, proxies to `localhost:5678`      |
| 5    | Docker       | Routes traffic to n8n container                  |
| 6    | n8n          | Processes request, returns response              |

---

## 📋 Prerequisites

| Requirement      | Specification                                               |
| ---------------- | ----------------------------------------------------------- |
| **VPS Provider** | Any (DigitalOcean, Hetzner, Linode, etc.)                   |
| **OS**           | Ubuntu 24.04 LTS                                            |
| **RAM**          | Minimum 2 GB (4 GB recommended)                             |
| **Storage**      | Minimum 20 GB SSD                                           |
| **CPU**          | 1 vCPU minimum (2 vCPU recommended)                         |
| **Domain**       | `tensor.pixelstack.cloud` (DNS A record pointing to VPS IP) |
| **Access**       | Root or sudo-enabled SSH access                             |

> [!IMPORTANT]
> Ensure your domain's DNS **A record** is pointing to your VPS public IP **before** starting the SSL setup. DNS propagation can take up to 48 hours, though it typically resolves within minutes.

---

## 🔧 Infrastructure

### Why Docker?

| Benefit             | Description                                                             |
| ------------------- | ----------------------------------------------------------------------- |
| **Portability**     | Identical environments across dev, staging, and production              |
| **Isolation**       | n8n runs in its own container without polluting the host OS             |
| **Reproducibility** | `docker-compose.yaml` serves as infrastructure-as-code                  |
| **Easy Updates**    | Pull the latest image and recreate — zero downtime upgrades             |
| **Scalability**     | Ready for future microservices integration (databases, queues, workers) |

### Technology Stack

| Component         | Technology              | Purpose                                            |
| ----------------- | ----------------------- | -------------------------------------------------- |
| **Runtime**       | Docker + Docker Compose | Container orchestration                            |
| **Application**   | n8n (latest)            | Workflow automation engine                         |
| **Reverse Proxy** | Nginx                   | SSL termination, WebSocket support, load balancing |
| **SSL Provider**  | Let's Encrypt (Certbot) | Automated free SSL certificates                    |
| **Firewall**      | UFW                     | Network-level access control                       |
| **Host OS**       | Ubuntu 24.04 LTS        | Long-term support server OS                        |

---

## 📂 Directory Structure

```
~/n8n-setup/                        # Root project directory
├── docker-compose.yaml             # Docker Compose service definition
├── .env                            # Environment variables (not committed to git)
└── n8n_data/                       # Persistent data volume (mounted into container)
    ├── .n8n/                       # n8n configuration & credentials
    │   ├── config                  # Runtime configuration
    │   └── crash.journal           # Crash recovery data
    ├── database.sqlite             # SQLite database (default backend)
    └── ...                         # Workflow data, credentials, etc.
```

### Directory Significance

| Path           | Purpose                                       | Importance                                                                                                                                      |
| -------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `~/n8n-setup/` | Project root — all deployment files live here | Single source of truth for the deployment                                                                                                       |
| `./n8n_data/`  | Bind-mounted volume for persistent storage    | **Critical:** Survives container recreation. Contains all workflows, credentials, execution history, and the SQLite database. **Back this up.** |
| `.env`         | Environment variable definitions              | Keeps secrets out of `docker-compose.yaml`. Never commit to version control.                                                                    |

> [!CAUTION]
> **Never delete `n8n_data/`** without a backup. This directory contains all your workflows, credentials, and execution history. Losing it means losing your entire n8n configuration.

---

## 🛠 Step-by-Step Setup Guide

### 1. Initial Server Hardening

#### 1.1 Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

#### 1.2 Create a Dedicated User (if using root)

```bash
adduser deployer
usermod -aG sudo deployer
su - deployer
```

#### 1.3 Configure SSH Hardening

Edit the SSH configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Apply the following settings:

```ini
# Disable root login
PermitRootLogin no

# Disable password authentication (use SSH keys only)
PasswordAuthentication no

# Limit SSH to specific user
AllowUsers deployer

# Change default port (optional but recommended)
# Port 2222
```

Restart SSH:

```bash
sudo systemctl restart sshd
```

> [!WARNING]
> **Before disabling password authentication**, ensure you have your SSH public key added to `~/.ssh/authorized_keys`. Otherwise, you will be locked out of your server.

#### 1.4 Configure UFW Firewall

```bash
# Enable UFW
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow essential ports
sudo ufw allow OpenSSH        # Port 22 (or your custom SSH port)
sudo ufw allow 80/tcp         # HTTP (for Certbot challenge & redirect)
sudo ufw allow 443/tcp        # HTTPS

# Enable the firewall
sudo ufw enable

# Verify rules
sudo ufw status verbose
```

**Expected output:**

```
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
```

> [!TIP]
> Do **not** expose port `5678` publicly. Nginx handles all inbound traffic and proxies it internally to the n8n container. This follows the principle of least privilege.

---

### 2. Docker Installation

#### 2.1 Install Docker Engine

```bash
# Remove any old Docker installations
sudo apt remove docker docker-engine docker.io containerd runc 2>/dev/null

# Install prerequisites
sudo apt install -y ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine & Compose plugin
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

#### 2.2 Post-Installation (Run Docker Without `sudo`)

```bash
sudo usermod -aG docker $USER
newgrp docker
```

#### 2.3 Verify Installation

```bash
docker --version
docker compose version
```

**Expected output:**

```
Docker version 27.x.x, build xxxxxxx
Docker Compose version v2.x.x
```

---

### 3. Directory & Permission Management

#### 3.1 Create Project Directory

```bash
mkdir -p ~/n8n-setup/n8n_data
cd ~/n8n-setup
```

#### 3.2 Fix Permissions for n8n (UID 1000)

n8n's Docker image runs as user `node` with **UID 1000**. The data directory must be owned by this UID to avoid permission errors:

```bash
sudo chown -R 1000:1000 ~/n8n-setup/n8n_data
```

> [!NOTE]
> **Why UID 1000?** The official n8n Docker image uses a non-root user (`node`) with UID/GID 1000 for security. If the mounted volume is owned by root (UID 0), n8n will fail to write configuration files, credentials, and database data — resulting in crash loops.

**Verify permissions:**

```bash
ls -la ~/n8n-setup/
```

**Expected output:**

```
drwxr-xr-x 2 1000 1000 4096 ... n8n_data
```

---

### 4. Docker Compose Configuration

#### 4.1 Create the Environment File

```bash
nano ~/n8n-setup/.env
```

```env
# ============================================
# n8n Environment Configuration
# ============================================

# Domain & URL Configuration
N8N_HOST=tensor.pixelstack.cloud
N8N_PORT=5678
N8N_PROTOCOL=https
WEBHOOK_URL=https://tensor.pixelstack.cloud/

# Security
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=CHANGE_ME_TO_A_STRONG_PASSWORD

# Timezone
GENERIC_TIMEZONE=Asia/Dhaka
TZ=Asia/Dhaka

# Execution Settings
EXECUTIONS_DATA_PRUNE=true
EXECUTIONS_DATA_MAX_AGE=168

# Node Environment
NODE_ENV=production
```

> [!CAUTION]
> **Replace `CHANGE_ME_TO_A_STRONG_PASSWORD`** with a secure password. Use `openssl rand -base64 32` to generate one. Never commit the `.env` file to version control.

#### 4.2 Create the Docker Compose File

```bash
nano ~/n8n-setup/docker-compose.yaml
```

```yaml
# ============================================
# n8n Docker Compose - Production Configuration
# Domain: tensor.pixelstack.cloud
# ============================================

version: "3.8"

services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: always
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      - N8N_HOST=${N8N_HOST}
      - N8N_PORT=${N8N_PORT}
      - N8N_PROTOCOL=${N8N_PROTOCOL}
      - WEBHOOK_URL=${WEBHOOK_URL}
      - GENERIC_TIMEZONE=${GENERIC_TIMEZONE}
      - TZ=${TZ}
      - NODE_ENV=${NODE_ENV}
      - EXECUTIONS_DATA_PRUNE=${EXECUTIONS_DATA_PRUNE}
      - EXECUTIONS_DATA_MAX_AGE=${EXECUTIONS_DATA_MAX_AGE}
    volumes:
      - ./n8n_data:/home/node/.n8n
    networks:
      - n8n-network
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:5678/healthz || exit 1"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 30s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

networks:
  n8n-network:
    driver: bridge
```

**Key Configuration Decisions:**

| Setting                   | Value                   | Rationale                                                     |
| ------------------------- | ----------------------- | ------------------------------------------------------------- |
| `127.0.0.1:5678:5678`     | Bind to localhost only  | Prevents direct external access; forces traffic through Nginx |
| `restart: always`         | Auto-restart on failure | Ensures high availability after crashes or server reboots     |
| `healthcheck`             | `wget` on `/healthz`    | Enables Docker to detect and restart unhealthy containers     |
| `EXECUTIONS_DATA_PRUNE`   | `true`                  | Prevents unbounded database growth                            |
| `EXECUTIONS_DATA_MAX_AGE` | `168` (hours = 7 days)  | Retains execution history for one week                        |
| `json-file` logging       | Max 10MB × 3 files      | Prevents log files from consuming disk space                  |

---

### 5. Deploying with Docker Compose

#### 5.1 Pull the Image & Start

```bash
cd ~/n8n-setup
docker compose up -d
```

#### 5.2 Verify the Container is Running

```bash
docker compose ps
```

**Expected output:**

```
NAME   IMAGE                           COMMAND                  STATUS                    PORTS
n8n    docker.n8n.io/n8nio/n8n:latest  "tini -- /docker-ent…"   Up 30 seconds (healthy)   127.0.0.1:5678->5678/tcp
```

#### 5.3 Test Local Connectivity

```bash
curl -s http://localhost:5678/healthz
```

**Expected output:**

```json
{ "status": "ok" }
```

> [!NOTE]
> If the health check fails, check the container logs: `docker compose logs -f n8n`

---

### 6. Nginx Reverse Proxy Configuration

#### 6.1 Install Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

#### 6.2 Create the Server Block

```bash
sudo nano /etc/nginx/sites-available/tensor.pixelstack.cloud
```

```nginx
# ============================================
# Nginx Reverse Proxy Configuration for n8n
# Domain: tensor.pixelstack.cloud
# ============================================
# Specialized for WebSocket support (required for n8n's real-time UI)

# Rate limiting zone (protection against brute-force attacks)
limit_req_zone $binary_remote_addr zone=n8n_limit:10m rate=10r/s;

# Upstream definition for n8n backend
upstream n8n_backend {
    server 127.0.0.1:5678;
    keepalive 64;
}

# HTTP → HTTPS Redirect
server {
    listen 80;
    listen [::]:80;
    server_name tensor.pixelstack.cloud;

    # Certbot challenge directory
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    # Redirect all other HTTP traffic to HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS Server Block
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name tensor.pixelstack.cloud;

    # -------------------------------------------
    # SSL Configuration (managed by Certbot)
    # -------------------------------------------
    # ssl_certificate /etc/letsencrypt/live/tensor.pixelstack.cloud/fullchain.pem;
    # ssl_certificate_key /etc/letsencrypt/live/tensor.pixelstack.cloud/privkey.pem;
    # include /etc/letsencrypt/options-ssl-nginx.conf;
    # ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # -------------------------------------------
    # Security Headers
    # -------------------------------------------
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # -------------------------------------------
    # Proxy Configuration
    # -------------------------------------------
    location / {
        # Rate limiting
        limit_req zone=n8n_limit burst=20 nodelay;

        # Standard proxy headers
        proxy_pass http://n8n_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # -------------------------------------------
        # WebSocket Support (Critical for n8n UI)
        # -------------------------------------------
        # n8n's editor UI uses WebSockets for real-time
        # updates (execution status, node output, etc.)
        # Without these headers, the UI will fail to load
        # or show "connection lost" errors.
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # -------------------------------------------
        # Timeout Configuration
        # -------------------------------------------
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 300s;   # Long timeout for workflow executions
        send_timeout 60s;

        # -------------------------------------------
        # Buffering Configuration
        # -------------------------------------------
        proxy_buffering off;       # Disable buffering for real-time responses
        proxy_cache_bypass $http_upgrade;

        # -------------------------------------------
        # Body Size (for file uploads in workflows)
        # -------------------------------------------
        client_max_body_size 50M;
    }

    # -------------------------------------------
    # Webhook-specific location (extended timeout)
    # -------------------------------------------
    location ~ ^/webhook(-test)?/ {
        limit_req zone=n8n_limit burst=50 nodelay;

        proxy_pass http://n8n_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Extended timeouts for long-running webhooks
        proxy_connect_timeout 60s;
        proxy_send_timeout 300s;
        proxy_read_timeout 600s;

        proxy_buffering off;
        client_max_body_size 100M;
    }

    # -------------------------------------------
    # Static Assets Caching
    # -------------------------------------------
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        proxy_pass http://n8n_backend;
        proxy_set_header Host $host;
        expires 7d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # -------------------------------------------
    # Logging
    # -------------------------------------------
    access_log /var/log/nginx/n8n_access.log;
    error_log /var/log/nginx/n8n_error.log warn;
}
```

#### 6.3 Enable the Site & Test

```bash
# Create symlink to enable the site
sudo ln -sf /etc/nginx/sites-available/tensor.pixelstack.cloud \
            /etc/nginx/sites-enabled/

# Remove default site (optional)
sudo rm -f /etc/nginx/sites-enabled/default

# Test Nginx configuration
sudo nginx -t
```

**Expected output:**

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

```bash
# Reload Nginx
sudo systemctl reload nginx
```

> [!IMPORTANT]
> The SSL certificate lines are **commented out** initially. Certbot will automatically uncomment and configure them in the next step.

---

### 7. SSL Certificate with Certbot

#### 7.1 Install Certbot

```bash
sudo apt install -y certbot python3-certbot-nginx
```

#### 7.2 Obtain SSL Certificate

```bash
sudo certbot --nginx -d tensor.pixelstack.cloud \
  --non-interactive \
  --agree-tos \
  --email your-email@example.com \
  --redirect
```

> [!NOTE]
> Replace `your-email@example.com` with your actual email address. Let's Encrypt sends expiry notifications to this address.

#### 7.3 Verify SSL Auto-Renewal

```bash
# Test the renewal process (dry run)
sudo certbot renew --dry-run
```

#### 7.4 Verify the Setup

Open your browser and navigate to:

```
https://tensor.pixelstack.cloud
```

You should see the n8n login/setup page served over HTTPS with a valid SSL certificate.

**Verify SSL from command line:**

```bash
curl -I https://tensor.pixelstack.cloud
```

**Expected response headers:**

```
HTTP/2 200
server: nginx
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-frame-options: SAMEORIGIN
```

---

## 🔄 Maintenance & Operations

### Service Management Commands

| Task                        | Command                                                  |
| --------------------------- | -------------------------------------------------------- |
| **Start n8n**               | `cd ~/n8n-setup && docker compose up -d`                 |
| **Stop n8n**                | `cd ~/n8n-setup && docker compose down`                  |
| **Restart n8n**             | `cd ~/n8n-setup && docker compose restart`               |
| **View live logs**          | `cd ~/n8n-setup && docker compose logs -f n8n`           |
| **View last 100 log lines** | `cd ~/n8n-setup && docker compose logs --tail=100 n8n`   |
| **Check container status**  | `docker ps --filter name=n8n`                            |
| **Container health check**  | `docker inspect --format='{{.State.Health.Status}}' n8n` |
| **Restart Nginx**           | `sudo systemctl restart nginx`                           |
| **Check Nginx status**      | `sudo systemctl status nginx`                            |
| **Nginx error logs**        | `sudo tail -f /var/log/nginx/n8n_error.log`              |
| **Renew SSL**               | `sudo certbot renew`                                     |

### Updating n8n to the Latest Version

```bash
cd ~/n8n-setup

# Pull the latest image
docker compose pull

# Recreate the container with the new image (zero-downtime strategy)
docker compose up -d --force-recreate

# Verify the new version
docker compose exec n8n n8n --version

# Clean up old images
docker image prune -f
```

> [!TIP]
> Always check the [n8n release notes](https://docs.n8n.io/release-notes/) before upgrading, as breaking changes may require migration steps.

### Automated Update Script (Optional)

Create a maintenance script for scheduled updates:

```bash
nano ~/n8n-setup/update.sh
```

```bash
#!/bin/bash
# ============================================
# n8n Update Script
# ============================================
set -euo pipefail

TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
BACKUP_DIR=~/n8n-backups

echo "[${TIMESTAMP}] Starting n8n update..."

# Step 1: Backup data
mkdir -p ${BACKUP_DIR}
tar -czf ${BACKUP_DIR}/n8n_data_${TIMESTAMP}.tar.gz -C ~/n8n-setup n8n_data
echo "✅ Backup created: ${BACKUP_DIR}/n8n_data_${TIMESTAMP}.tar.gz"

# Step 2: Pull and update
cd ~/n8n-setup
docker compose pull
docker compose up -d --force-recreate

# Step 3: Wait for health
sleep 15
HEALTH=$(docker inspect --format='{{.State.Health.Status}}' n8n 2>/dev/null || echo "unknown")
if [ "$HEALTH" = "healthy" ]; then
    echo "✅ n8n updated successfully and is healthy."
else
    echo "⚠️  n8n health status: ${HEALTH}. Check logs: docker compose logs n8n"
fi

# Step 4: Cleanup
docker image prune -f
echo "✅ Old images cleaned up."

# Step 5: Retain only last 7 backups
ls -tp ${BACKUP_DIR}/n8n_data_*.tar.gz | tail -n +8 | xargs -I {} rm -- {} 2>/dev/null
echo "✅ Backup rotation complete."
```

```bash
chmod +x ~/n8n-setup/update.sh
```

---

## 🔍 Troubleshooting

### Common Issues & Solutions

#### 502 Bad Gateway

This is the most common issue. It means Nginx cannot reach the n8n container.

```
┌─────────────────────────────────────────────────────┐
│                 502 Bad Gateway                      │
│         Nginx → ✗ → n8n container                   │
└─────────────────────────────────────────────────────┘
```

**Diagnostic Steps:**

```bash
# 1. Check if n8n container is running
docker ps --filter name=n8n

# 2. Check container health
docker inspect --format='{{.State.Health.Status}}' n8n

# 3. Check if port 5678 is listening
sudo ss -tlnp | grep 5678

# 4. Check n8n logs for errors
docker compose -f ~/n8n-setup/docker-compose.yaml logs --tail=50 n8n

# 5. Test direct connection
curl -v http://127.0.0.1:5678/healthz

# 6. Check Nginx error log
sudo tail -20 /var/log/nginx/n8n_error.log
```

**Common Fixes:**

| Cause                   | Fix                                             |
| ----------------------- | ----------------------------------------------- |
| Container not running   | `cd ~/n8n-setup && docker compose up -d`        |
| Container crash-looping | Check logs, fix permissions, then restart       |
| Port binding conflict   | `sudo lsof -i :5678` — kill conflicting process |
| Nginx misconfiguration  | `sudo nginx -t` — fix syntax errors             |
| Docker network issue    | `docker compose down && docker compose up -d`   |

---

#### Permission Denied Errors

**Symptoms:** n8n container exits immediately or shows `EACCES` errors in logs.

```bash
# Check current ownership
ls -la ~/n8n-setup/n8n_data/

# Fix permissions (n8n runs as UID 1000)
sudo chown -R 1000:1000 ~/n8n-setup/n8n_data/
sudo chmod -R 755 ~/n8n-setup/n8n_data/

# Restart the container
cd ~/n8n-setup && docker compose restart
```

---

#### WebSocket Connection Failed

**Symptoms:** n8n UI loads but shows "Connection lost" banner or nodes don't update in real-time.

```bash
# Verify Nginx has WebSocket headers
sudo grep -n "Upgrade" /etc/nginx/sites-available/tensor.pixelstack.cloud

# Expected output should include:
# proxy_set_header Upgrade $http_upgrade;
# proxy_set_header Connection "upgrade";

# Test WebSocket connectivity
curl -i -N \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: $(openssl rand -base64 16)" \
  https://tensor.pixelstack.cloud/rest/push
```

---

#### SSL Certificate Issues

```bash
# Check certificate status
sudo certbot certificates

# Force renewal
sudo certbot renew --force-renewal

# Check Nginx SSL configuration
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

---

#### General Diagnostic Checklist

```bash
#!/bin/bash
# Quick diagnostic script
echo "=== Docker Status ==="
docker ps --filter name=n8n --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

echo -e "\n=== Port Check ==="
sudo ss -tlnp | grep -E '(5678|80|443)'

echo -e "\n=== Health Check ==="
curl -s http://localhost:5678/healthz 2>/dev/null || echo "FAILED"

echo -e "\n=== Nginx Status ==="
sudo systemctl is-active nginx

echo -e "\n=== SSL Certificate ==="
sudo certbot certificates 2>/dev/null | grep -E "(Domains|Expiry)"

echo -e "\n=== Disk Usage ==="
df -h / | tail -1
du -sh ~/n8n-setup/n8n_data/

echo -e "\n=== Recent Errors ==="
docker compose -f ~/n8n-setup/docker-compose.yaml logs --tail=5 n8n 2>/dev/null | grep -i error
```

---

## 🛡 Security Best Practices

### Firewall (UFW) — Defense in Depth

```bash
# Current rules review
sudo ufw status numbered

# Only these ports should be open:
# [1] OpenSSH     ALLOW IN    Anywhere
# [2] 80/tcp      ALLOW IN    Anywhere
# [3] 443/tcp     ALLOW IN    Anywhere

# Block everything else (default)
sudo ufw default deny incoming
```

### Additional Security Measures

| Measure                    | Implementation                                          |
| -------------------------- | ------------------------------------------------------- |
| **Non-root container**     | n8n already runs as UID 1000 (non-root)                 |
| **Localhost-only binding** | `127.0.0.1:5678:5678` — no direct external access       |
| **HTTP → HTTPS redirect**  | Enforced in Nginx config                                |
| **Security headers**       | HSTS, X-Frame-Options, X-Content-Type-Options           |
| **Rate limiting**          | Nginx `limit_req` (10 req/s with burst of 20)           |
| **Log rotation**           | Docker `json-file` driver with 10MB × 3 files           |
| **Fail2ban (optional)**    | Monitor `/var/log/nginx/n8n_access.log` for brute-force |

### Install Fail2ban (Optional)

```bash
sudo apt install -y fail2ban

# Create jail configuration
sudo nano /etc/fail2ban/jail.local
```

```ini
[nginx-http-auth]
enabled  = true
port     = http,https
filter   = nginx-http-auth
logpath  = /var/log/nginx/n8n_error.log
maxretry = 5
bantime  = 3600
findtime = 600
```

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

### SSH Key-Only Authentication Verification

```bash
# Verify password auth is disabled
sudo grep -E "^PasswordAuthentication" /etc/ssh/sshd_config
# Expected: PasswordAuthentication no
```

---

## 💾 Backup Strategy

### What to Back Up

| Data                 | Location                          | Criticality                                  |
| -------------------- | --------------------------------- | -------------------------------------------- |
| **n8n data**         | `~/n8n-setup/n8n_data/`           | 🔴 **Critical** — workflows, credentials, DB |
| **Docker Compose**   | `~/n8n-setup/docker-compose.yaml` | 🟡 Medium — can be recreated                 |
| **Environment**      | `~/n8n-setup/.env`                | 🟡 Medium — contains secrets                 |
| **Nginx config**     | `/etc/nginx/sites-available/`     | 🟢 Low — documented here                     |
| **SSL certificates** | `/etc/letsencrypt/`               | 🟢 Low — auto-renewable                      |

### Automated Backup Script

```bash
nano ~/n8n-setup/backup.sh
```

```bash
#!/bin/bash
# ============================================
# n8n Automated Backup Script
# Schedule with cron: 0 2 * * * ~/n8n-setup/backup.sh
# ============================================
set -euo pipefail

TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
BACKUP_DIR=~/n8n-backups
RETENTION_DAYS=30

# Create backup directory
mkdir -p ${BACKUP_DIR}

echo "[$(date)] Starting n8n backup..."

# Backup n8n data (while container is running — SQLite is WAL-safe)
tar -czf ${BACKUP_DIR}/n8n_backup_${TIMESTAMP}.tar.gz \
  -C ~/n8n-setup \
  n8n_data \
  docker-compose.yaml \
  .env

echo "✅ Backup created: ${BACKUP_DIR}/n8n_backup_${TIMESTAMP}.tar.gz"
echo "   Size: $(du -sh ${BACKUP_DIR}/n8n_backup_${TIMESTAMP}.tar.gz | cut -f1)"

# Cleanup old backups
find ${BACKUP_DIR} -name "n8n_backup_*.tar.gz" -mtime +${RETENTION_DAYS} -delete
echo "✅ Old backups (>${RETENTION_DAYS} days) cleaned up."

# Optional: Copy to remote storage
# rsync -avz ${BACKUP_DIR}/n8n_backup_${TIMESTAMP}.tar.gz user@backup-server:/backups/
# aws s3 cp ${BACKUP_DIR}/n8n_backup_${TIMESTAMP}.tar.gz s3://your-bucket/n8n-backups/
```

```bash
chmod +x ~/n8n-setup/backup.sh
```

### Schedule with Cron (Daily at 2 AM)

```bash
crontab -e
```

Add:

```cron
# n8n daily backup at 2:00 AM
0 2 * * * /home/deployer/n8n-setup/backup.sh >> /home/deployer/n8n-backups/backup.log 2>&1
```

### Restore from Backup

```bash
# Stop n8n
cd ~/n8n-setup && docker compose down

# Restore data
tar -xzf ~/n8n-backups/n8n_backup_XXXXXXXXX.tar.gz -C ~/n8n-setup/

# Fix permissions
sudo chown -R 1000:1000 ~/n8n-setup/n8n_data/

# Start n8n
docker compose up -d
```

---

## 📈 Scaling & Future Considerations

### Migration Path to PostgreSQL

For production workloads, consider migrating from SQLite to PostgreSQL:

```yaml
# docker-compose.yaml — PostgreSQL addition
services:
  postgres:
    image: postgres:16-alpine
    container_name: n8n-postgres
    restart: always
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: ${DB_POSTGRESDB_PASSWORD}
      POSTGRES_DB: n8n
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - n8n-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n"]
      interval: 10s
      timeout: 5s
      retries: 5

  n8n:
    # ... existing config ...
    environment:
      # Add database configuration
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${DB_POSTGRESDB_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  postgres_data:
```

### Future Microservices Integration

The current Docker Compose structure is designed for scalability:

```
~/n8n-setup/
├── docker-compose.yaml           # Core services
├── docker-compose.override.yaml  # Local overrides
├── docker-compose.prod.yaml      # Production overrides
├── services/
│   ├── redis/                    # Queue backend for scaling
│   ├── postgres/                 # Database backend
│   └── monitoring/               # Prometheus + Grafana
└── ...
```

**Scaling roadmap:**

| Phase   | Addition             | Purpose                       |
| ------- | -------------------- | ----------------------------- |
| Phase 1 | ✅ n8n + Nginx + SSL | Current — single instance     |
| Phase 2 | PostgreSQL           | Robust database backend       |
| Phase 3 | Redis                | Queue mode for worker scaling |
| Phase 4 | n8n Workers          | Horizontal execution scaling  |
| Phase 5 | Prometheus + Grafana | Monitoring & alerting         |
| Phase 6 | Watchtower           | Automated container updates   |

---

## 📚 References

| Resource                  | Link                                                                                                                                     |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| n8n Official Docs         | [https://docs.n8n.io](https://docs.n8n.io)                                                                                               |
| n8n Docker Setup          | [https://docs.n8n.io/hosting/installation/docker/](https://docs.n8n.io/hosting/installation/docker/)                                     |
| n8n Environment Variables | [https://docs.n8n.io/hosting/configuration/environment-variables/](https://docs.n8n.io/hosting/configuration/environment-variables/)     |
| Docker Compose Docs       | [https://docs.docker.com/compose/](https://docs.docker.com/compose/)                                                                     |
| Nginx Proxy Guide         | [https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/) |
| Certbot Guide             | [https://certbot.eff.org/](https://certbot.eff.org/)                                                                                     |
| UFW Firewall              | [https://help.ubuntu.com/community/UFW](https://help.ubuntu.com/community/UFW)                                                           |

---

<div align="center">

**Built with ❤️ for production reliability**

_Last Updated: April 2026_

</div>
