# PCAP Analysis with Wireshark

Analysed suspicious network traffic from a captured PCAP file using Wireshark and tshark.

## Findings

- **Port Scan** – Identified TCP SYN scan patterns from a single source IP
- **DNS Exfiltration** – Unusual DNS queries with encoded subdomains
- **HTTP Credential Theft** – Cleartext credentials captured over HTTP POST
- **ICMP Tunneling** – Large ICMP packets with payload data
- **ARP Spoofing** – Duplicate ARP replies indicating MITM activity

## Tools Used

- Wireshark / tshark
- Python (Scapy) for packet parsing
- Excel for IOC aggregation

## Indicators of Compromise

| Type | Value |
|------|-------|
| Source IP | 192.168.1.105 |
| Malicious Domain | exfil.evil.com |
| MAC Spoof | 00:11:22:33:44:55 |

## Report

Full analysis details are in [pcap_analysis.md](pcap_analysis.md).
