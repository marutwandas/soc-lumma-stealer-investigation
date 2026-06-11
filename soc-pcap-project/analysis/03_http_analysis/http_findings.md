# Step 3: HTTP Traffic Analysis

## Objective

Identify malicious HTTP requests, C2 callbacks, payload downloads, and suspicious user-agents.

---

## Wireshark Steps

### 3.1 Filter all HTTP traffic

```text id="s8q2vn"
http
```

### 3.2 View HTTP requests only

```text id="r7k1mz"
http.request
```

**Note all:** Method (GET/POST), Host, URI, User-Agent

### 3.3 Look for suspicious User-Agents

```text id="x4v8pa"
http.user_agent
```

Look for:

* Empty user agent
* Very old browser versions (IE 6.0 on Windows XP)
* Non-browser user agents (PowerShell, curl, python-requests)
* Malware-specific UA strings

### 3.4 Find POST requests (data exfiltration or C2)

```text id="9y6qbc"
http.request.method == "POST"
```

Follow TCP stream on any POST to see what data was sent.

### 3.5 Follow a suspicious HTTP stream

Right-click on suspicious packet → Follow → TCP Stream

This shows the complete HTTP request + response conversation.

### 3.6 Export HTTP objects (downloaded files)

```text id="6m2ztd"
File → Export Objects → HTTP
```

This extracts files downloaded during the session. Note filenames and sizes.

### 3.7 Check for Zerologon / unusual HTTP headers

Look for unusual or custom HTTP headers that malware sometimes uses for C2.

---

## Key HTTP Indicators

| Indicator        | Filter                                    | What to look for       |
| ---------------- | ----------------------------------------- | ---------------------- |
| C2 callback      | `http.request && http.host contains "."`  | Unknown hosts          |
| File download    | `http.response.code == 200` + export      | .exe, .dll, .ps1 files |
| Data exfil       | `http.request.method == "POST"`           | Large POST bodies      |
| Lateral movement | `http.request && ip.dst == [internal IP]` | HTTP to internal hosts |

---

## Findings Template

| Timestamp            | Source IP   | Destination    | Method      | URI           | User-Agent  | Notes                                          |
| -------------------- | ----------- | -------------- | ----------- | ------------- | ----------- | ---------------------------------------------- |
| 2026-01-27 23:05 UTC | 10.1.21.58  | 153.92.1.49    | POST        | /gate.php     | Mozilla/5.0 | Suspicious outbound malware communication      |
| 2026-01-27 23:05 UTC | 10.1.21.58  | whitepepper.su | POST        | /index.php    | Mozilla/5.0 | Possible Lumma Stealer fingerprinting activity |
| 2026-01-27 23:06 UTC | 153.92.1.49 | 10.1.21.58     | HTTP 200 OK | Response data | N/A         | Possible C2 server response                    |

---

## Notes

* HTTP analysis revealed suspicious outbound traffic from `10.1.21.58` to the external IP `153.92.1.49`.
* Communication occurred over TCP port 80 using HTTP POST requests.
* The associated domain identified during analysis was `whitepepper.su`.
* HTTP streams contained indicators consistent with Lumma Stealer victim fingerprinting behavior.
* The infected system hostname was identified as `DESKTOP-ES9F3ML`.
* The logged-in user associated with the infected host was `WIN11OFFICE\gwyatt`.
* No legitimate business justification was identified for communication with the suspicious infrastructure.
* HTTP response traffic suggested successful communication between the infected client and the suspected C2 infrastructure.
* Traffic patterns are consistent with credential-stealing malware beaconing activity.
