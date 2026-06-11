# SOC Incident Report

**Classification:** TLP:WHITE (Public)
**Report Date:** 2026-01-31
**Analyst:** Marutwan Das
**Severity:** HIGH
**Status:** Closed — Analysis Complete

---

## 1. Executive Summary

A malware traffic analysis exercise PCAP dated January 31, 2026 was investigated. Network forensic analysis revealed an infected Windows host communicating with a suspicious external command-and-control (C2) server via HTTP POST requests, consistent with Lumma Stealer malware behavior.

**Infected Host:** 10.1.21.58 | DESKTOP-ES9F3ML | 00:21:5d:c8:0e:f2
**Threat Type:** Lumma Stealer (Information Stealer Malware)
**Impact:** Victim fingerprinting activity, outbound C2 communication, possible credential and system information theft
**Recommendation:** Isolate host, reset credentials, block IOCs at perimeter.

---

## 2. Incident Timeline

| Timestamp (UTC)     | Event                                                     |
| ------------------- | --------------------------------------------------------- |
| 2026-01-27 23:05:00 | First suspicious DNS query observed for `whitepepper.su`  |
| 2026-01-27 23:05:05 | HTTP connection initiated to `153.92.1.49`                |
| 2026-01-27 23:05:08 | Suspicious HTTP POST request observed                     |
| 2026-01-27 23:05:10 | C2 callback communication established                     |
| 2026-01-27 23:05:40 | Victim fingerprinting/data exfiltration activity observed |

---

## 3. Technical Findings

### 3.1 Infected Host Details

| Field            | Value                |
| ---------------- | -------------------- |
| IP Address       | 10.1.21.58           |
| MAC Address      | 00:21:5d:c8:0e:f2    |
| Hostname         | DESKTOP-ES9F3ML      |
| Operating System | Microsoft Windows 11 |
| Windows Username | WIN11OFFICE\gwyatt   |

### 3.2 Network Communication Summary

| Connection                  | Protocol  | Purpose               | Verdict    |
| --------------------------- | --------- | --------------------- | ---------- |
| 10.1.21.58 → 153.92.1.49    | HTTP      | C2 communication      | Malicious  |
| 10.1.21.58 → whitepepper.su | DNS       | C2 domain lookup      | Suspicious |
| 10.1.21.58 → 153.92.1.49    | HTTP POST | Victim fingerprinting | Malicious  |

### 3.3 DNS Findings

Suspicious DNS queries observed:

| Domain         | Query Type | Response    | Classification |
| -------------- | ---------- | ----------- | -------------- |
| whitepepper.su | A          | 153.92.1.49 | Malicious      |

### 3.4 HTTP Findings

| Method | URL                            | User-Agent  | Notes                          |
| ------ | ------------------------------ | ----------- | ------------------------------ |
| POST   | http://whitepepper.su/gate.php | Mozilla/5.0 | Victim fingerprinting callback |
| POST   | http://153.92.1.49/index.php   | Mozilla/5.0 | Suspected C2 communication     |

### 3.5 Malware Analysis

**Suspected Malware Family:** Lumma Stealer
**Infection Vector:** Suspected malicious executable or phishing-related malware delivery
**C2 Mechanism:** HTTP POST beaconing over TCP port 80
**Beacon Interval:** Approximately 20–40 seconds between observed callbacks

---

## 4. Indicators of Compromise (IOCs)

### 4.1 Malicious IP Addresses

| IP Address  | Country | Usage     | Confidence |
| ----------- | ------- | --------- | ---------- |
| 153.92.1.49 | Germany | C2 Server | HIGH       |

### 4.2 Malicious Domains

| Domain         | Usage                     | First Seen              | Confidence |
| -------------- | ------------------------- | ----------------------- | ---------- |
| whitepepper.su | Malware C2 Infrastructure | 2026-01-27 23:05:00 UTC | HIGH       |

### 4.3 File Hashes

| Filename                | MD5 | SHA256 | VT Detection |
| ----------------------- | --- | ------ | ------------ |
| Not recovered from PCAP | N/A | N/A    | N/A          |

### 4.4 HTTP Indicators

| Type        | Value                     |
| ----------- | ------------------------- |
| User-Agent  | Mozilla/5.0               |
| URI Pattern | `/gate.php`, `/index.php` |
| HTTP Header | Host: whitepepper.su      |

---

## 5. MITRE ATT&CK Mapping

| Tactic              | Technique                    | ID        | Observed Evidence               |
| ------------------- | ---------------------------- | --------- | ------------------------------- |
| Initial Access      | Phishing / Drive-by          | T1566     | Suspected malware delivery      |
| Execution           | User Execution               | T1204     | Malware executed on victim host |
| Command and Control | Web Protocols                | T1071.001 | HTTP POST callbacks             |
| Exfiltration        | Exfiltration Over C2 Channel | T1041     | Victim fingerprinting traffic   |

---

## 6. Wireshark Filters Used

```wireshark
# All DNS traffic
dns

# HTTP requests only
http.request

# Suspicious POST requests
http.request.method == "POST"

# Traffic from infected host
ip.src == 10.1.21.58

# C2 server traffic
ip.addr == 153.92.1.49

# TCP SYN packets (connection attempts)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Kerberos authentication traffic
kerberos

# Follow specific stream
tcp.stream == 5
```

---

## 7. Recommendations

1. **Immediate:** Isolate infected host from network
2. **Short-term:** Block all identified IOCs at firewall/proxy level
3. **Short-term:** Reset credentials of affected user account
4. **Medium-term:** Scan all hosts for similar indicators using EDR
5. **Long-term:** Implement DNS filtering to block malicious domains
6. **Long-term:** Deploy SIEM alerting for similar traffic patterns

---

## 8. References

* https://malware-traffic-analysis.net — Source exercise
* https://www.virustotal.com — IOC verification
* https://www.abuseipdb.com — IP reputation
* https://attack.mitre.org — MITRE ATT&CK framework

---

*Report prepared by: Marutwan Das | KIIT University | SOC Analyst (Learning)*
*Analysis tool: Wireshark 4.x | Platform: Windows/Linux*
