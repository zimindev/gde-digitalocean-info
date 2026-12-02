# 🌊 DigitalOcean in 2026 — What Services There Are and What to Pick

**DigitalOcean** is a cloud provider known for simple pricing and an easy control panel.
In 2026 it calls itself an **"AI-Native Cloud"**: classic servers, databases and storage, plus a large AI block
(agents, model inference, GPUs).

This guide is a map: every service in one place, what it is for, and the **starting price**.

*Checked on digitalocean.com in December 2026. Prices change — always confirm at
[digitalocean.com/pricing](https://www.digitalocean.com/pricing).*

Step-by-step guides:
* 💧 [gde-digitalocean-droplet](https://github.com/zimindev/gde-digitalocean-droplet) — your own Linux server
* 🎯 [gde-digitalocean-app](https://github.com/zimindev/gde-digitalocean-app) — deploy apps from GitHub (App Platform)

---

## 🗺️ Quick map: what do I need?

| I want to… | Take | From |
| --- | --- | --- |
| Host a static site / landing | **App Platform** (static) | **$0** (3 sites) |
| Deploy a Node / PHP / Python app from Git | **App Platform** | $5 / mo |
| Run **WordPress / WooCommerce** | **Droplet** (WordPress 1-Click) or **Cloudways** | $4 / $14 per mo |
| Own Linux server: Docker, bots, VPN, several sites | **Droplet** | $4 / mo |
| Database without admin work | **Managed Databases** | ~$15 / mo |
| Store files / backups / media (S3) | **Spaces** | $5 / mo |
| More disk for a Droplet | **Volumes** | $0.10 / GiB |
| Containers at scale | **Kubernetes** | $12 / mo per node |
| Short-lived code on events / cron | **Functions** | $0 (free tier) |
| Train / run AI models | **GPU Droplets**, **Inference** | from $0.76 / GPU-hour |

---

## 🧱 Core Cloud

### 💧 Droplets — virtual servers (VPS)

Linux server with root access and a public IP. Ubuntu, Debian, Fedora, Rocky, AlmaLinux, or a ready
**Marketplace 1-Click** image (WordPress, Docker, LAMP, …).

| Plan | From | Example |
| --- | --- | --- |
| Basic (shared CPU) | **$4 / mo** | 512 MiB RAM, 1 vCPU, 10 GiB SSD, 500 GiB transfer |
| Basic | $6 / mo | 1 GiB, 1 vCPU, 25 GiB, 1,000 GiB |
| CPU-Optimized (dedicated) | $42 / mo | 4 GiB, 2 vCPU |
| General Purpose | $63 / mo | 8 GiB, 2 vCPU |
| Memory-Optimized | $84 / mo | 16 GiB, 2 vCPU |
| Storage-Optimized | $131 / mo | 16 GiB, 2 vCPU, 300 GiB |

* Billed per second, capped at the monthly price. **Powered-off Droplets are still billed** — destroy to stop paying.
* Backups +20% (weekly) / +30% (daily), snapshots $0.06 / GiB.
* Newer **v5** Droplets (AMD EPYC) are billed hourly by resources: from ~$0.02 / hour.

### ⚡ MicroVMs — new

Lightweight VMs that start fast and are billed **per second only while running**: from **$0.039 / hour**,
storage $0.05 / GiB-month. Good for sandboxes, CI jobs, AI agents running code.

### 🎮 GPU Droplets & Bare Metal GPUs

Servers with NVIDIA / AMD GPUs for AI training, inference, rendering.
On demand **from $0.76 / GPU-hour**; with a multi-month commitment from $1.91 / GPU-hour for bigger GPUs
(NVIDIA H100 node ≈ $4.41 / hour on demand). **Bare Metal GPUs** — whole physical machines.

### ☸️ Kubernetes (DOKS)

Managed Kubernetes. **Control plane is free**, HA control plane $40 / mo.
You pay for worker nodes (= Droplets): from **$12 / mo** per node (`s-1vcpu-2gb`).

### 🎯 App Platform — PaaS

Give it a Git repo (GitHub / GitLab / Bitbucket) or a container image — it builds, deploys, adds HTTPS, redeploys on `git push`.

* **3 static sites free** (1 GiB transfer each), then $3 / mo per static app
* Containers from **$5 / mo** (512 MiB), dedicated from $29 / mo
* Not a good fit for WordPress (the container disk is temporary)

➡️ [gde-digitalocean-app](https://github.com/zimindev/gde-digitalocean-app)

### λ Functions — serverless

Run code on HTTP requests or on a schedule without a server. **90,000 GiB-seconds per month free**,
no charge per invocation.

### 🌐 Networking

| Service | What | Price |
| --- | --- | --- |
| **VPC** | Private network between your resources | free |
| **Cloud Firewalls** | Firewall in front of Droplets / Kubernetes | free |
| **Load Balancers** | Spread traffic over several Droplets, HTTPS termination | from $12 / mo |
| **Reserved IPs** | Static IP you can move between Droplets | free while assigned |
| **DNS** | Host your domain's DNS zone | free |

### 💾 Storage

| Service | What | Price |
| --- | --- | --- |
| **Spaces** | S3-compatible object storage + built-in CDN | **$5 / mo**: 250 GiB + 1 TiB transfer; then $0.02 / GiB stored, $0.01 / GiB transfer; cold storage $0.007 / GiB |
| **Volumes** (Block Storage) | Extra disk for a Droplet | $0.10 / GiB-month (100 GiB = $10) |
| **Network File Storage** — new | Shared file system (NFS) for many Droplets / pods | from $0.15 / GiB-month (from 50 GiB), high performance $0.30 |
| **Backups & Snapshots** | Copies of Droplets and volumes | backups +20–30%, snapshots $0.06 / GiB |

### 📦 Containers & Images

**Container Registry** — private Docker registry. Free: 1 repository, 500 MiB.
Plus your own custom images for Droplets.

### 🔐 Security & Monitoring

* **Monitoring** — CPU / RAM / disk / network graphs and alerts for Droplets — free
* **Uptime** — website checks from several regions; 1 check free per account
* **IAM** — team members, roles and access
* **CSPM** (Cloud Security Posture Management) — finds risky settings in your account

---

## 🗄️ Managed Databases

DigitalOcean installs, updates, backs up and fails over the database. Starting prices (1 node):

| Engine | From | Start size |
| --- | --- | --- |
| **PostgreSQL** | $15.15 / mo | 1 GiB RAM, 1 vCPU, 10 GiB |
| **MySQL** | $15.15 / mo | 1 GiB, 1 vCPU, 10 GiB |
| **MongoDB** | $15.23 / mo | 1 GiB, 1 vCPU, 15 GiB |
| **Valkey** (Redis-compatible cache) | $15.00 / mo | 1 GiB, 1 vCPU |
| **OpenSearch** (search, logs) | $19.60 / mo | 2 GiB, 1 vCPU, 40 GiB |
| **Kafka** (event streaming) | $148.80 / mo per broker, min. 3 brokers | 6 GiB, 6 vCPU |

Extra storage $0.215 / GiB-month. Add standby nodes for high availability.
App Platform also offers a small **dev database** for $7 / mo — for testing only.

---

## 🤖 AI services (2026)

The biggest new part of DigitalOcean. Several items are still in **preview**.

| Group | Services | What for |
| --- | --- | --- |
| **Inference Engine** | Serverless Inference, Dedicated Inference, Batch Inference (up to 50% cheaper), Inference Router, Model Playground, Model Catalog, 1-Click Models, Content Safety Guardrails | Call 70+ open and commercial models through one API, or run your own on dedicated GPUs |
| **Managed Agents** | Harness Runtime, Action Gateway, Launchpad, Functions, Plano (open source) | Build and host AI agents that call tools and APIs |
| **Data Services** | Knowledge Bases, Vector Databases, Agent Data Services | RAG: let models answer from your documents |
| **Learning Services** | Insights, Signals, Evaluations, Simulations | Measure and test agent quality |

---

## 📝 WordPress on DigitalOcean

DigitalOcean offers two ways ("Cheap WordPress Hosting — starting at $4/mo"):

1. **Droplet + WordPress 1-Click** (Marketplace) — you manage the server.
   Installs Ubuntu 24.04, WordPress, PHP 8.3, MySQL 8.0, **Caddy** (auto HTTPS), fail2ban + wp-fail2ban.
   For a real site take **1–2 GiB RAM** ($6–12 / mo).
2. **Cloudways** — fully managed WordPress hosting owned by DigitalOcean: migration, backups, SSL, staging.
   From **$14 / mo** (1 GiB RAM, 1 vCPU, 25 GB NVMe, 1 TB transfer). Free trial without a card.

App Platform is **not** listed for WordPress.

---

## 💡 Good to know

* **Regions:** New York, San Francisco, Toronto, Amsterdam, Frankfurt, London, Bangalore, Singapore, Sydney, Atlanta…
  (`doctl compute region list` shows them all). For Europe — `fra1`, `ams3`, `lon1`.
* **Billing** per second, monthly invoice, card or PayPal. Transfer allowances are pooled across the team.
* **Outbound overage** $0.01 / GiB (Droplets, Spaces), $0.02 / GiB (App Platform). Inbound is always free.
* **API + `doctl` CLI + Terraform provider** — everything in the panel can be automated.
* **Teams & projects** — group resources per client / project, invite people with roles.
* **Free credit** for new accounts appears in campaigns and referral links — check the sign-up page; it is not a fixed offer.

---

## 📚 Links

* Products: [digitalocean.com/products](https://www.digitalocean.com/products)
* Pricing: [digitalocean.com/pricing](https://www.digitalocean.com/pricing)
* Docs: [docs.digitalocean.com](https://docs.digitalocean.com/)
* Marketplace: [marketplace.digitalocean.com](https://marketplace.digitalocean.com/)
* Cloudways: [cloudways.com](https://www.cloudways.com/)
* Status: [status.digitalocean.com](https://status.digitalocean.com/)
