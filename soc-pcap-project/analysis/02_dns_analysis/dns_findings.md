# Step 2: DNS Analysis

## Objective
Identify suspicious DNS queries that may indicate malware C2 communication, DGA domains, or data exfiltration.

---

## Wireshark Steps

### 2.1 Filter all DNS traffic
```
dns
```

### 2.2 Look for unusual domains
```
dns.qry.name contains "."
```
Sort by name — look for:
- Very long domain names (possible DGA)
- Unusual TLDs (.xyz, .top, .tk, .ru)
- Domains with many subdomains
- Domains you don't recognize

### 2.3 Find failed DNS lookups (NXDOMAIN)
```
dns.flags.rcode == 3
```
NXDOMAIN responses can indicate DGA malware trying random domains.

### 2.4 Find DNS queries to unusual IPs
```
dns && ip.dst != 8.8.8.8 && ip.dst != 8.8.4.4 && ip.dst != 1.1.1.1
```
If DNS is going to non-standard resolvers, that's suspicious.

### 2.5 Export DNS queries
```
File → Export Packet Dissections → As CSV
Filter: dns
```

---

## Red Flags to Look For

| Red Flag | What it means |
|---|---|
| Long random-looking domain | Possible DGA (Domain Generation Algorithm) |
| Subdomain query to known malware domain | Active C2 communication |
| DNS over non-standard port | DNS tunneling |
| Rapid repeated queries | Malware polling C2 |
| PTR (reverse) lookups to suspicious IPs | Malware mapping its environment |

---

## Findings Template

| Domain Queried | Query Type | Response | Suspicious? | Reason |
|---|---|---|---|---|
| | A | | | |

---

## Notes
*(Add your DNS observations here)*
