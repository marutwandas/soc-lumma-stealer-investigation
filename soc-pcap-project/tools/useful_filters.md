# Wireshark Display Filters — Quick Reference

## Basic Protocol Filters

```wireshark
http              # All HTTP traffic
dns               # All DNS traffic
tcp               # All TCP traffic
udp               # All UDP traffic
ssl || tls        # All encrypted traffic
ftp               # FTP traffic
smtp              # Email traffic
kerberos          # Kerberos authentication traffic
dhcp              # DHCP traffic
arp               # ARP traffic
```

## IP / Host Filters

```wireshark
ip.src == 10.1.21.58                 # Traffic FROM infected host
ip.dst == 153.92.1.49                # Traffic TO suspicious external IP
ip.addr == 153.92.1.49               # Traffic TO or FROM suspicious IP
!(ip.addr == 10.1.21.1)              # Exclude gateway traffic
ip.src == 10.1.21.0/24               # Entire internal subnet
```

## HTTP-Specific Filters

```wireshark
http.request                          # HTTP requests only
http.response                         # HTTP responses only
http.request.method == "POST"         # POST requests only
http.request.method == "GET"          # GET requests only
http.host contains "whitepepper"      # Suspicious host header
http.user_agent contains "Mozilla"    # User-Agent filter
http.response.code == 200             # Successful responses
http.response.code == 404             # Not found responses
http contains "password"              # Search cleartext HTTP content
```

## DNS Filters

```wireshark
dns.qry.name contains "whitepepper"   # DNS query contains suspicious domain
dns.flags.rcode == 3                  # NXDOMAIN responses
dns.qry.type == 1                     # A record queries
dns.qry.type == 28                    # AAAA record queries
dns.qry.type == 16                    # TXT record queries
```

## TCP Connection Filters

```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0    # SYN only (new connections)
tcp.flags.fin == 1                           # Connection termination
tcp.flags.rst == 1                           # Reset packets
tcp.stream == 5                              # Specific TCP stream
tcp.port == 80                               # HTTP traffic
tcp.port == 80 || tcp.port == 443            # Web traffic
tcp.port == 4444                             # Common malware port
```

## Malware-Hunting Filters

```wireshark
# Executable downloads
http && frame contains "MZ"

# PowerShell in user-agent
http.user_agent contains "PowerShell"

# Non-standard DNS
dns && ip.dst != 8.8.8.8 && ip.dst != 1.1.1.1

# Large POST bodies (possible exfiltration)
http.request.method == "POST" && http.content_length > 1000

# SSL/TLS on non-standard ports
ssl && tcp.port != 443

# DHCP traffic for hostname identification
dhcp

# ARP traffic for MAC-IP mapping
arp

# Kerberos authentication traffic
kerberos

# Suspicious external IP
ip.addr == 153.92.1.49

# Suspicious domain
dns.qry.name contains "whitepepper.su"

# HTTP POST traffic to C2
http.request.method == "POST" && ip.addr == 153.92.1.49
```

## Useful Statistics Menus

```text id="5rq7yl"
Statistics → Conversations → IPv4    (Top communicating hosts)
Statistics → Protocol Hierarchy      (Protocols observed in traffic)
Statistics → DNS                     (All DNS queries)
Statistics → HTTP → Requests         (All HTTP requests)
File → Export Objects → HTTP         (Extract downloadable files)
```

## Investigation Notes

* The infected Windows host was identified as `DESKTOP-ES9F3ML`.
* Internal infected IP address: `10.1.21.58`
* Suspicious external IP address: `153.92.1.49`
* Malicious domain identified during analysis: `whitepepper.su`
* User account identified from Kerberos authentication traffic: `WIN11OFFICE\gwyatt`
* HTTP POST requests over TCP port 80 were consistent with Lumma Stealer victim fingerprinting activity.
* DNS and HTTP analysis confirmed communication with suspected command-and-control infrastructure.
