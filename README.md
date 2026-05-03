# 🖥️ Homelab IT – Proxmox + pfSense

## 📌 Overview

Proxmox-based homelab with pfSense firewall, focused on network segmentation, cybersecurity, monitoring, backup & disaster recovery, CI/CD, containers, and automation.

This project simulates a real-world IT environment to develop hands-on skills in system administration, networking, and DevOps practices.

---

## 🧱 Architecture

### 🔹 Infrastructure

* **Host:** Intel i7-7500U @ 2.7GHz, 12GB RAM
* **Hypervisor:** Proxmox VE
* **Firewall:** pfSense (VM)

### 🔹 Network Segmentation

| Network | Purpose                           |
| ------- | --------------------------------- |
| WAN     | Internet access                   |
| LAN     | Internal management network       |
| DMZ     | Public-facing services            |
| LABS    | Cybersecurity testing environment |

### 🔹 Current State

* pfSense VM deployed
* Interfaces configured:

  * vtnet0 → WAN
  * vtnet1 → LAN
  * vtnet2 → DMZ
  * vtnet3 → LABS

---

## 🎯 Objectives

### 🔐 Cybersecurity

* Simulate attack/defense scenarios
* Isolate vulnerable machines in LABS
* Practice firewall rules and segmentation

### 📡 Networking

* Implement segmented networks (LAN/DMZ/LABS)
* Control traffic between zones
* Apply NAT and routing policies

### 📊 Monitoring

* Deploy monitoring stack (e.g., Prometheus, Grafana)
* Track system health and network activity

### 💾 Backup & Disaster Recovery

* VM backups and snapshots
* Recovery testing scenarios
* Failover simulations

### ⚙️ Automation

* Automate provisioning (scripts / IaC)
* Reduce manual configuration
* Standardize deployments

### 🚀 CI/CD

* Build pipelines for services
* Automate testing and deployment
* Integrate with lab services

### 📦 Containers

* Deploy containerized services (Docker)
* Isolate applications efficiently
* Integrate with CI/CD workflows

---

## 🗺️ Roadmap

### ✅ v1 – Initial Setup

* [x] Install Proxmox
* [x] Deploy pfSense VM
* [x] Configure network interfaces

---

### 🔄 v2 – Network Segmentation

* [ ] Define subnets (LAN, DMZ, LABS)
* [ ] Configure firewall rules
* [ ] Validate network isolation

---

### 🔐 v3 – Cybersecurity Lab

* [ ] Deploy Kali Linux
* [ ] Deploy vulnerable targets (e.g., Metasploitable)
* [ ] Simulate attack scenarios

---

### 📊 v4 – Monitoring

* [ ] Deploy monitoring stack
* [ ] Configure alerts
* [ ] Visualize metrics

---

### 💾 v5 – Backup & DR

* [ ] Configure Proxmox backups
* [ ] Test VM recovery
* [ ] Document recovery procedures

---

### ⚙️ v6 – Automation

* [ ] Create provisioning scripts
* [ ] Automate VM deployment
* [ ] Standardize configurations

---

### 🚀 v7 – CI/CD

* [ ] Set up pipeline environment
* [ ] Automate builds and deployments
* [ ] Integrate with containers

---

### 📦 v8 – Containers

* [ ] Deploy Docker environment
* [ ] Run services in containers
* [ ] Integrate with CI/CD

---

## 🛠️ Runbooks

### Access

* Proxmox: `https://<host-ip>:8006`
* pfSense: `https://<lan-ip>`

### Notes

* Access restricted to LAN
* Credentials stored securely in password manager

---

## 🔐 Security Practices

* No passwords stored in repository
* Network segmentation enforced
* LABS environment isolated for testing

---

## 📚 Documentation Structure

```
/hardware
/network
/firewall
/runbooks
/troubleshooting
/versions
```

---

## 🚧 Status

Active development – continuously evolving with new services and configurations.

---

## 💡 Purpose

This homelab is designed to simulate enterprise-level IT environments and build practical experience across multiple domains:

* System Administration
* Networking
* Cybersecurity
* DevOps / Automation

---
