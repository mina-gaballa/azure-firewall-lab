# 🔥 Azure Firewall End-to-End Lab

This project demonstrates a full deployment and configuration of Azure Firewall including networking, routing, security rules, and internet access validation.

---

## 📌 Overview

In this lab, I built a secure Azure network environment with:

- Virtual Network (VNet)
- Subnets (AzureFirewallSubnet & Workload-SN)
- Azure Firewall + Firewall Policy
- Route Table (forced routing through firewall)
- Virtual Machine (Workload server)
- DNAT rule for RDP access
- Network & Application rules for internet access

---

## 🏗️ Architecture

- VNet: `10.0.0.0/16`
- AzureFirewallSubnet: `10.0.1.0/26`
- Workload-SN: `10.0.2.0/24`
- Firewall routes all outbound traffic
- VM traffic is inspected before reaching the internet

---

## 📸 Screenshots

### 🔹 All Resources Overview
![Resources](images/azure-firewall-lab-all-resources.png)

---

### 🔹 Firewall Rule Collections
![Rules](images/azure-firewall-rule-collections-configuration.png)

---

### 🔹 Internet Connectivity Test (Success)
![Internet](images/azure-firewall-internet-connectivity-test.png)

---

## ⚙️ Key Configurations

### 🔹 Route Table
- Address: `0.0.0.0/0`
- Next hop: Azure Firewall (Private IP)

---

### 🔹 Network Rule
- Source: `10.0.2.0/24`
- Destination: Internet (via IP test like 8.8.8.8)
- Protocol: Any
- Purpose: Allow outbound traffic

---

### 🔹 Application Rule
- Source: `10.0.2.0/24`
- Protocol: HTTP, HTTPS
- Destination: `*`
- Purpose: Allow web browsing

---

### 🔹 DNAT Rule
- Public IP → VM (RDP)
- Port: 3389

---

## 🧪 Validation

- ✅ Ping external IP (8.8.8.8)
- ✅ DNS resolution
- ✅ Web access (Google)
- ✅ Traffic flows through firewall

---

## 📁 ARM Templates

- 🔹 VM Deployment Template  
  👉 [firewall-centralindia.json](./firewall-centralindia.json)

- 🔹 Parameters File  
  👉 [firewall-centralindia.parameters.json](./firewall-centralindia.parameters.json)
---

## 🧠 Key Learnings

- Azure Firewall blocks all traffic by default
- Network Rules are required for IP-based traffic
- Application Rules are required for FQDN/web traffic
- Route Tables control traffic flow (forced tunneling)
- Troubleshooting requires isolating routing vs firewall issues

---


## 👨‍💻 Author

**Mina Gaballa**  
Azure | Networking | Cloud Engineer  

- 🔗 LinkedIn: https://linkedin.com/in/mina-gaballa

---
