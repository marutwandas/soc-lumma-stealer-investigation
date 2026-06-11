# 🔍 SOC Investigation: Malware Traffic Analysis

## 📌 Project Overview

A hands-on SOC-style malware traffic investigation conducted using a real-world PCAP file sourced from https://malware-traffic-analysis.net. This project simulates the workflow of a Tier-1 SOC Analyst performing alert triage, network forensics, IOC extraction, and incident reporting using Wireshark.

The investigation focused on identifying malicious network behavior associated with Lumma Stealer malware activity, including suspicious DNS requests, HTTP POST callbacks, and command-and-control (C2) communication.

**Exercise Date:** January 31, 2026
**Analyst:** Marutwan Das
**Environment:** Windows Active Directory Lab
**Tools Used:** Wireshark, NetworkMiner (optional), manual packet analysis

---

## 🎯 Investigation Objectives

* Identify the infected Windows endpoint
* Determine hostname, MAC address, and logged-in user
* Detect suspicious DNS queries and malicious domains
* Analyze HTTP traffic for malware beaconing activity
* Extract Indicators of Compromise (IOCs)
* Produce a SOC-style professional incident report
* Map observed activity to MITRE ATT&CK techniques

---

## 📁 Repository Structure

```text id="e6k2xz"
soc-malware-traffic-analysis/
│
├── README.md
│
├── pcap/
│   └── 2026-01-31-traffic-analysis-exercise.pcap
│
├── analysis/
│   ├── 01_network_overview/
│   │   └── network_overview.md
│   │
│   ├── 02_dns_analysis/
│   │   └── dns_findings.md
│   │
│   ├── 03_http_analysis/
│   │   └── http_findings.md
│   │
│   ├── 04_malware_traffic/
│   │   └── malware_findings.md
│   │
│   └── 05_ioc_extraction/
│       └── ioc_extraction_steps.md
│
├── iocs/
│   ├── ip_addresses.txt
│   ├── domains.txt
│   └── ioc_master.csv
│
├── reports/
│   └── SOC_Incident_Report.md
│
├── screenshots/
│   └── README.md
│
└── tools/
    └── useful_filters.md
```

---

## 🔑 Key Findings Summary

| Category           | Finding                                                 |
| ------------------ | ------------------------------------------------------- |
| Infected Host IP   | 10.1.21.58                                              |
| Infected Host MAC  | 00:21:5d:c8:0e:f2                                       |
| Hostname           | DESKTOP-ES9F3ML                                         |
| Logged-in User     | WIN11OFFICE\gwyatt                                      |
| Malware Family     | Lumma Stealer                                           |
| Malicious Domain   | whitepepper.su                                          |
| Malicious IP       | 153.92.1.49                                             |
| Communication Type | HTTP POST Beaconing                                     |
| Alert Signature    | ET MALWARE Lumma Stealer Victim Fingerprinting Activity |

---

## 🛠️ Tools & Techniques Used

| Tool / Technique           | Purpose                                 |
| -------------------------- | --------------------------------------- |
| Wireshark                  | Primary packet analysis                 |
| Display Filters            | Traffic isolation and protocol analysis |
| TCP Stream Follow          | Inspect full HTTP conversations         |
| Statistics → Conversations | Identify top communicating hosts        |
| Protocol Hierarchy         | Determine protocol usage                |
| DHCP Analysis              | Identify hostname and MAC address       |
| Kerberos Analysis          | Identify authenticated Windows user     |
| HTTP Object Export         | Recover downloaded objects              |
| IOC Correlation            | Validate suspicious infrastructure      |

---

## 📖 Investigation Workflow

### Step 1 — Network Overview

* Identified internal subnet and top talkers
* Located infected Windows endpoint
* Determined hostname and MAC address through DHCP traffic

### Step 2 — DNS Analysis

* Investigated suspicious DNS queries
* Identified domain `whitepepper.su`
* Mapped suspicious domain to external IP `153.92.1.49`

### Step 3 — HTTP Traffic Analysis

* Reviewed HTTP POST requests
* Followed suspicious TCP streams
* Observed malware beaconing behavior over TCP port 80

### Step 4 — Malware Traffic Identification

* Correlated IDS alert:
  `ET MALWARE Lumma Stealer Victim Fingerprinting Activity`
* Confirmed outbound communication with suspicious infrastructure
* Identified patterns consistent with information-stealing malware

### Step 5 — IOC Extraction

* Extracted malicious IPs and domains
* Documented suspicious HTTP indicators
* Produced structured SOC incident report

---

## 📚 Skills Demonstrated

* SOC alert triage
* Network traffic analysis
* PCAP forensics
* DNS anomaly detection
* HTTP protocol analysis
* IOC extraction and documentation
* Wireshark display filtering
* Incident response reporting
* Threat hunting fundamentals
* MITRE ATT&CK mapping

---

## ⚠️ Disclaimer

This project is intended strictly for educational and research purposes. All PCAP files were obtained from publicly available malware traffic analysis exercises. No malware was executed on production systems. Analysis was performed in an isolated lab environment.

---

## 👨‍💻 Author

**Marutwan Das**
B.Tech CSE — KIIT University
SOC Analyst (Learning)

LinkedIn: https://linkedin.com/in/marutwan-das-977a97339/
