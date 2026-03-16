# 🔍 **Project 2 – Nmap Scanning & TryHackMe**

## 🎖️ **Network Scanning Mastery**
This project demonstrates **foundational cybersecurity skills** using **Nmap** (industry-standard network scanning tool) and the **TryHackMe Nmap room** for hands-on learning.

<div align="center">
<img src="https://img.shields.io/badge/Nmap-Network%20Scanning-red?style=for-the-badge&logo=nmap&logoColor=white" alt="Nmap">
<img src="https://img.shields.io/badge/TryHackMe-Learning%20Platform-blue?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe">
<img src="https://img.shields.io/badge/Kali%20Linux-Pentesting-green?style=for-the-badge&logo=kali-linux&logoColor=white" alt="Kali Linux">
</div>

***

## 🔧 **Tools Used**
| Tool | Platform | Purpose |
|------|----------|---------|
| **Nmap** | Kali Linux / TryHackMe AttackBox | Network scanning & enumeration |
| **Windows PowerShell** | Windows | Nmap execution |
| **TryHackMe Nmap Room** | Browser-based | Hands-on learning |

***

## 🥇 **Part A – Local Network Scanning (Nmap)**

**🎯 Objective:** Identify devices, open ports, services, OS fingerprints, and vulnerabilities on local network.

### **Commands Executed:**

```bash
# 1. Ping Sweep (Device Discovery)
nmap -sn 192.168.1.0/24

# 2. Service Version Detection
nmap -sV 192.168.1.120

# 3. OS Fingerprinting
nmap -O 192.168.1.120

# 4. Vulnerability Scanning
nmap --script vuln 192.168.1.120
```

**📸 Screenshots Available:**
- ✅ **Nmap ping sweep**
- ✅ **Service/version scan**
- ✅ **OS detection scan**
- ✅ **Vulnerability script scan**

*All screenshots in `/screenshots/` folder* 👇

***

## 🧪 **Part B – TryHackMe Nmap Room**

**✅ Completed Tasks:**
- **Task 1:** Deploy
- **Task 2:** Introduction  
- **Task 3:** Nmap Switches
- **Task 10:** NSE Scripts Overview
- **Bonus:** Practical scanning in AttackBox

**📸 TryHackMe progress screenshots** included in `/screenshots/`

***

## 🎯 **Skills Demonstrated**

<div align="center">

| **Category** | **Skills** |
|--------------|------------|
| 🔎 **Scanning** | Network enumeration, port scanning |
| 🕵️ **Recon** | Reconnaissance techniques |
| 👤 **Fingerprinting** | Service & OS detection |
| 🐛 **Vulnerabilities** | NSE script usage, basic vuln discovery |
| 📡 **Scan Types** | SYN, UDP, Xmas, NULL scans |

</div>

***

## 📄 **Project Evidence**

| **Item** | **Location** |
|----------|--------------|
| 🖼️ **Nmap scan screenshots** | `/screenshots/` |
| 📊 **TryHackMe progress** | `/screenshots/tryhackme-progress.png` |
| 📁 **Complete repository** | [GitHub Repo](https://github.com/) |

***

## 📂 **GitHub Folder Structure**

```
project-2-nmap/
├── screenshots/
│   ├── nmap-sn.png              # Ping sweep
│   ├── nmap-sv.png              # Service scan
│   ├── nmap-os.png              # OS detection
│   ├── nmap-vuln.png            # Vuln scan
│   └── tryhackme-progress.png   # THM completion
└── README-project2.md
```

*Or keep everything in main `/screenshots/` folder – both work great!*

***

<div align="center">

# 🚀 **Ready to Scan?**

```bash
git clone https://github.com/[username]/cybersecurity-projects.git
cd project-2-nmap/screenshots/
# Check all the awesome scans! 🔥
```

**💻 Author:** *Venkata Varma Vatsavayi*  
**🛡️ Cybersecurity Enthusiast | Nmap Practitioner**

[
[

</div>

***

Would you like me to add specific badge colors, include a live TryHackMe profile link, or create a combined cybersecurity projects README?
