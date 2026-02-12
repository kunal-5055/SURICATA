# 🔐 Suricata Configuration – Network Intrusion Detection System (IDS)

## 📌 Project Overview
This project demonstrates the installation, configuration, and testing of **Suricata** as a Network Intrusion Detection System (NIDS) for real-time traffic monitoring and threat detection.

Suricata was configured to analyze network traffic, generate alerts for suspicious activities, and simulate Security Operations Center (SOC) monitoring scenarios.

---

## 🎯 Objectives
- Install and configure Suricata
- Monitor live network traffic
- Detect malicious activities (port scanning, brute-force, ICMP flood, etc.)
- Create and test custom detection rules
- Analyze alerts and logs
- Simulate SOC-based incident investigation

---

## 🛠️ Tools & Technologies Used
- Suricata (IDS/IPS)
- Kali Linux / Ubuntu
- Wireshark (Traffic Analysis)
- hping3 (Attack Simulation)
- Nmap (Port Scanning Simulation)
- Linux CLI

---


sudo apt update
sudo apt install suricata -y
