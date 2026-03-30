# 🍯 T-Pot Honeypot Deployment Lab

> A hands-on cybersecurity home lab deploying a multi-honeypot environment using T-Pot on cloud infrastructure — with real-time attack visualization, Kibana threat analytics, and IP reputation analysis.

---

## 📌 Overview

This lab demonstrates how to deploy and monitor a fully functional honeypot environment using **T-Pot** (Telekom Security's all-in-one honeypot platform) on a cloud provider. The setup captures live attacker behavior from across the internet, providing real-world data for SOC analysis practice.

**What you'll gain:**
- Hands-on experience with SIEM tooling (Kibana / ELK Stack)
- Real threat intelligence: attacker IPs, TTPs, geo-origin data
- Firewall rule management and network security fundamentals
- Practitioner-level KQL querying skills

---

## 🏗️ Architecture

```
Internet Attackers
       │
       ▼
  [Cloud VM - Vultr]
  ┌─────────────────────────────────────┐
  │         T-Pot (Standard Edition)    │
  │                                     │
  │  ┌──────────┐   ┌────────────────┐  │
  │  │ Honeypots│   │  ELK Stack     │  │
  │  │ 20+ types│──▶│  (Kibana)      │  │
  │  └──────────┘   └────────────────┘  │
  │                                     │
  │  ┌──────────┐   ┌────────────────┐  │
  │  │ Attack   │   │  Cockpit       │  │
  │  │ Map      │   │  Admin Panel   │  │
  │  └──────────┘   └────────────────┘  │
  └─────────────────────────────────────┘
         │ Admin access locked to YOUR IP only
         │ (ports 64294–64297)
```

---

## ⚙️ Requirements

| Resource | Minimum Spec |
|----------|-------------|
| vCPUs | 4 |
| RAM | 8 GB |
| Storage | 128 GB SSD |
| OS | T-Pot ISO (uploaded via cloud console) |
| Cloud Provider | Any (Vultr, AWS, DigitalOcean, Linode) |

---

## 🚀 Deployment Steps

### Step 1 — Create Cloud VM
- Provision a standard compute instance (4 vCPU / 8 GB RAM minimum)
- Upload the **T-Pot ISO** as a custom image

### Step 2 — Pre-deployment Firewall (CRITICAL)
Before booting, configure a firewall group to **restrict ALL traffic to your IP only**:

```
TCP: 1–65535  → Allow: YOUR_IP/32
UDP: 1–65535  → Allow: YOUR_IP/32
```

> ⚠️ **Do NOT skip this step.** Skipping exposes your unconfigured system to the internet.

### Step 3 — Install T-Pot
1. Boot the VM from the ISO
2. Remove the ISO after initial boot
3. Select **Standard** edition during installation
4. Create your web interface **username** and **password**

### Step 4 — Access the Web Portal
Navigate to:
```
https://<YOUR_SERVER_IP>:<TPOT_PORT>
```

Available tools inside the portal:
- **Attack Map** — real-time incoming threat visualization
- **Kibana** — log analysis & dashboards
- **Cockpit** — system admin panel
- **CyberChef** — data decoding / analysis
- **Spiderfoot** — OSINT & threat intel

### Step 5 — Open to the Internet (Go Live)
Update firewall rules to allow all internet traffic, **except admin ports**:

```
TCP: 1–65535    → Allow: 0.0.0.0/0   ✅ (honeypot traffic)
UDP: 1–65535    → Allow: 0.0.0.0/0   ✅ (honeypot traffic)

TCP: 64294–64297 → Allow: YOUR_IP/32 ONLY 🔒 (admin access)
```

---

## 📊 Monitoring & Analysis

### Attack Map
Real-time visualization showing:
- Timestamp of each attack
- Source IP address
- Country of origin
- Specific honeypot service triggered (SSH, Telnet, HTTP, etc.)

### Kibana Dashboards
Use **Honey Trap** and other dashboards to analyze:

| Metric | Description |
|--------|-------------|
| IP Reputation | Known attacker / mass scanner / bot / Tor exit node |
| Geographic Breakdown | Top attacking countries |
| Attack Volume | Time-series attack frequency |
| Honeypot Breakdown | Which services are targeted most |
| Port Targeting | Top destination ports |

**Example KQL Query** — Find top attacking IPs:
```kql
tags: "honeypot" AND NOT src_ip: "10.*"
| stats count by src_ip
| sort count desc
| head 20
```

---

## 🔐 Security Notes

- Never expose admin ports (64294–64297) to the public internet
- Rotate your web interface password regularly
- Monitor your cloud billing — high traffic = higher costs
- This is for **observation only** — do not use a honeypot for active defense without legal clearance

---

## 💡 Key Takeaway

> *"Running a honeypot is one of the fastest ways to see real-world attack patterns. Within hours of going live, automated scanners from across the globe will probe every open port — proving that **everybody is just scanning everybody**."*

This lab is excellent preparation for:
- SOC Analyst L1 interviews (demonstrates hands-on SIEM & threat analysis)
- Blue team skill building
- Understanding attacker TTPs before you need to respond to them

---

## 🛠️ Tools Used

- [T-Pot by Telekom Security](https://github.com/telekom-security/tpotce)
- [Kibana / Elastic Stack](https://www.elastic.co/kibana)
- [CyberChef](https://gchq.github.io/CyberChef/)
- [Spiderfoot](https://www.spiderfoot.net/)

---

## 📁 Lab Series

This project is part of a broader SOC home lab series:

| Lab | Description |
|-----|-------------|
| **01 — Active Directory Lab** | STARK.local domain on Windows Server |
| **02 — Honeypot Deployment** | T-Pot multi-honeypot with Kibana (this lab) |
| **03 — SIEM Log Ingestion** | Splunk log pipeline & detection rules |
| **04 — Incident Response** | Playbook design for SOC-IR-MAL-004 |

---

*Built by [Balaji Bodicharla](https://balaji-s-protfolio-alpha.vercel.app) | B.Tech CSE 2025 | Cybersecurity & SOC*
