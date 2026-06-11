# Step 5: IOC Extraction

## Objective

Extract all Indicators of Compromise in a structured format for threat intelligence sharing.

---

## IOC Types to Extract

| IOC Type                 | Description                      | How to Find                     |
| ------------------------ | -------------------------------- | ------------------------------- |
| IP addresses             | Malicious external IPs           | Top talkers, C2 connections     |
| Domains                  | C2 domains, malware distribution | DNS queries, HTTP Host headers  |
| URLs                     | Full malicious URLs              | HTTP request URIs               |
| File hashes (MD5/SHA256) | Downloaded malware               | Export Objects → hash the files |
| User-Agents              | Malware-specific UA strings      | HTTP requests                   |
| Email addresses          | If found in traffic              | Search streams                  |
| Registry keys            | If found in exfil data           | Follow TCP streams              |

---

## Extraction Steps in Wireshark

### IPs

```text id="y6v3xq"
Statistics → Conversations → IPv4
Export as CSV, filter for external IPs
```

### Domains

```text id="r9n5bt"
dns.qry.name
File → Export → CSV with filter: dns
```

### Full URLs

```text id="g2m8qd"
http.request
Right-click column → Apply as Column → http.host + http.request.uri
```

### File Hashes

```text id="j4w7ka"
File → Export Objects → HTTP
Save files → run: sha256sum filename
```

---

## Extracted Indicators of Compromise (IOCs)

| IOC Type           | IOC Value          | Notes                                   |
| ------------------ | ------------------ | --------------------------------------- |
| External IP        | 153.92.1.49        | Suspected Lumma Stealer C2 server       |
| Domain             | whitepepper.su     | Associated malicious infrastructure     |
| Internal Victim IP | 10.1.21.58         | Infected Windows endpoint               |
| Hostname           | DESKTOP-ES9F3ML    | Victim workstation                      |
| MAC Address        | 00:21:5d:c8:0e:f2  | Victim device MAC                       |
| User Account       | WIN11OFFICE\gwyatt | Logged-in user identified from Kerberos |
| HTTP Method        | POST               | Used for outbound malware communication |
| Destination Port   | TCP 80             | HTTP-based C2 communication             |
| Malware Family     | Lumma Stealer      | Alert signature match                   |
| Protocol           | HTTP               | Malware communication channel           |

---

## Verification Steps

After extracting IOCs, verify them:

1. VirusTotal — https://www.virustotal.com — check IPs, domains, hashes
2. AbuseIPDB — https://www.abuseipdb.com — check IP reputation
3. URLScan.io — https://urlscan.io — analyze domains
4. MalwareBazaar — https://bazaar.abuse.ch — look up file hashes

---

## Notes

* IOC extraction confirmed outbound communication between the infected host and suspicious external infrastructure.
* The IP address `153.92.1.49` was identified as the primary suspicious destination associated with Lumma Stealer activity.
* DNS analysis linked the IP address to the domain `whitepepper.su`.
* HTTP POST requests were observed from the infected workstation to the suspected C2 infrastructure.
* Kerberos authentication traffic identified the user account as `WIN11OFFICE\gwyatt`.
* No additional malicious payload hashes were conclusively recovered from the available HTTP objects.
* No malicious email addresses or registry keys were directly observed in the captured network traffic.
* Traffic indicators strongly align with information-stealing malware behavior and victim fingerprinting activity.
