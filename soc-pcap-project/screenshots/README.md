# Screenshots

![alt text](Screenshot_2026-06-10_17-37-12.png) ![alt text](Screenshot_2026-06-10_18-23-59.png) ![alt text](Screenshot_2026-06-10_18-05-56.png) ![alt text](Screenshot_2026-06-10_17-58-30.png) ![alt text](Screenshot_2026-06-10_17-39-10.png) ![alt text](Screenshot_2026-06-10_17-38-27.png)
## Naming Convention

Use this format for consistency:

```text id="e3n8vt"
01_wireshark_protocol_hierarchy.png
02_top_talkers_conversations.png
03_dns_suspicious_queries.png
04_http_requests_list.png
05_infected_host_dhcp.png
06_c2_tcp_stream.png
07_malware_http_post_requests.png
08_kerberos_username_identification.png
09_ioc_virustotal_verification.png
```

## Screenshots Captured During Analysis

| Screenshot Filename                     | Description                                                       |
| --------------------------------------- | ----------------------------------------------------------------- |
| 01_wireshark_protocol_hierarchy.png     | Protocol hierarchy showing HTTP, DNS, TCP, Kerberos traffic       |
| 02_top_talkers_conversations.png        | IPv4 conversations identifying top communicating hosts            |
| 03_dns_suspicious_queries.png           | DNS query for `whitepepper.su` resolving to `153.92.1.49`         |
| 04_http_requests_list.png               | HTTP requests filtered view showing suspicious POST traffic       |
| 05_infected_host_dhcp.png               | DHCP packet revealing hostname `DESKTOP-ES9F3ML`                  |
| 06_c2_tcp_stream.png                    | Follow TCP Stream window displaying suspicious HTTP communication |
| 07_malware_http_post_requests.png       | HTTP POST requests associated with Lumma Stealer activity         |
| 08_kerberos_username_identification.png | Kerberos authentication traffic identifying `WIN11OFFICE\gwyatt`  |
| 09_ioc_virustotal_verification.png      | VirusTotal verification screenshot for suspicious IOC             |

## Analysis Notes

* Screenshots were captured to preserve forensic evidence and document investigation workflow.
* DNS screenshots confirmed suspicious communication with `whitepepper.su`.
* HTTP stream screenshots showed outbound POST requests to `153.92.1.49`.
* DHCP analysis screenshots identified the infected host as `DESKTOP-ES9F3ML`.
* Kerberos screenshots confirmed the logged-in Windows user account `WIN11OFFICE\gwyatt`.
* All screenshots were stored inside the `screenshots/` directory following consistent naming conventions.
* Screenshots support IOC verification and incident response documentation.
