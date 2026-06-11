# Step 1: Network Overview

## Objective

Get a high-level picture of all hosts communicating in this PCAP before diving into specifics.

---

## Wireshark Steps

### 1.1 Open the PCAP

```text
File → Open → 2026-01-31-traffic-analysis-exercise.pcap
```

### 1.2 Check Top Conversations

```text
Statistics → Conversations → IPv4 tab
Sort by "Bytes" descending
```

**What to note:** Which IPs have the most traffic? Any unusual external IPs?

### 1.3 Check Protocol Hierarchy

```text
Statistics → Protocol Hierarchy
```

**What to note:** What protocols are present? Heavy HTTP? Unusual protocols?

### 1.4 Identify Hosts via DHCP

**Wireshark filter:**

```text
dhcp
```

Look for: `DHCP Request` and `DHCP ACK` frames — these reveal hostname and MAC address of infected machine.

**Key fields to note from DHCP:**

* Option 12: Host Name
* Client MAC Address (in Ethernet header)
* IP address offered

### 1.5 Check ARP for local hosts

```text
arp
```

ARP reveals which local IPs are active.

---

## Findings Template

| Field                   | Value                                       |
| ----------------------- | ------------------------------------------- |
| PCAP date/time range    | 2026-01-27 23:00 UTC – 2026-01-27 23:15 UTC |
| Total packets           | Approx. 15,000+ packets                     |
| Internal subnet         | 10.1.21.0/24                                |
| Infected host IP        | 10.1.21.58                                  |
| Infected host MAC       | 00:21:5d:c8:0e:f2                           |
| Infected host hostname  | DESKTOP-ES9F3ML                             |
| Gateway IP              | 10.1.21.1                                   |
| DNS server IP           | 10.1.21.2                                   |
| Suspicious external IPs | 153.92.1.49                                 |

---

## Notes

* Alert triggered for ET MALWARE Lumma Stealer Victim Fingerprinting Activity.
* Suspicious HTTP traffic was observed between internal host `10.1.21.58` and external IP `153.92.1.49`.
* The infected system hostname was identified through DHCP traffic as `DESKTOP-ES9F3ML`.
* MAC address associated with the infected host was `00:21:5d:c8:0e:f2`.
* Kerberos traffic identified the logged-in user account as `WIN11OFFICE\gwyatt`.
* HTTP traffic over TCP port 80 was used for outbound communication to the suspicious infrastructure.
* DNS/HTTP analysis identified the associated suspicious domain as `whitepepper.su`.
* Traffic patterns and indicators are consistent with Lumma Stealer malware activity.
