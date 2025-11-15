“Project 2 – Nmap Scanning & TryHackMe”


 Network Scanning with Nmap & TryHackMe

This project demonstrates foundational cybersecurity skills using Nmap, the industry-standard network scanning tool, and the TryHackMe Nmap room for hands-on learning.

🔧 Tools Used

Nmap (Kali/TryHackMe AttackBox)

Windows PowerShell + Nmap

TryHackMe Nmap Learning Room

🥇 Part A — Local Network Scanning (Nmap)

Performed multiple Nmap scans on the local network to identify devices, open ports, running services, operating system fingerprints, and potential vulnerabilities.

Commands used:

nmap -sn 192.168.1.0/24          # Discover devices on network
nmap -sV 192.168.1.120           # Service version scan
nmap -O 192.168.1.120            # OS detection
nmap --script vuln 192.168.1.120 # Vulnerability detection


Screenshots:

Nmap ping sweep

Service/version scan

OS detection scan

Vulnerability script scan

(All added inside /screenshots/ folder.)

🧪 Part B — TryHackMe Nmap Room (Completed Tasks)

Completed the essential learning tasks from the TryHackMe “Nmap” room:

Task 1: Deploy

Task 2: Introduction

Task 3: Nmap Switches

Task 10: NSE Scripts Overview

Plus basic practical Nmap scanning inside AttackBox

Screenshots from TryHackMe are included in /screenshots/.


🎯 Skills Demonstrated

Network scanning & enumeration

Reconnaissance techniques

Service & OS fingerprinting

NSE script usage

Vulnerability discovery basics

Understanding of scan types (Syn, UDP, Xmas, etc.)

📄 Project Evidence

Screenshots of Nmap scans

Screenshot of TryHackMe room progress

GitHub repository folder /screenshots/ contains all results


📂 GitHub Folder Structure 

Inside your GitHub repo, create:

project-2-nmap/
   ├── screenshots/
   │      ├── nmap-sn.png
   │      ├── nmap-sv.png
   │      ├── nmap-os.png
   │      ├── nmap-vuln.png
   │      └── tryhackme-progress.png
   └── README-project2.md  (or add to main README)


(Or simply keep everything in your main /screenshots/ folder — that’s also fine.)
