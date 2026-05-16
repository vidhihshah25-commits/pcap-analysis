# PCAP Analysis Report

## Overview
Captured network traffic was analyzed to identify malicious activity.

## 1. Port Scan Detection
- **Source**: 192.168.1.105
- **Target**: 10.0.0.1
- **Ports Scanned**: 1–1024 (TCP SYN)
- **Evidence**: Sequential SYN packets with no ACK follow-up

## 2. DNS Exfiltration
- **Observation**: Repeated DNS TXT queries to `exfil.evil.com`
- **Subdomain Pattern**: Base64-encoded strings in subdomain labels
- **Decoded**: Contains system hostname and user data

## 3. HTTP Credential Theft
- **Packet**: POST to `http://evil.com/login`
- **Body**: `username=admin&password=secret123` (cleartext)
- **Recommendation**: Enforce HTTPS and disable HTTP basic auth

## 4. ICMP Tunneling
- **Abnormal**: ICMP echo packets with payload > 1000 bytes
- **Content**: Hidden data tunnel using ICMP echo-request/reply

## 5. ARP Spoofing
- **Alert**: Two MAC addresses claiming the same IP (192.168.1.1)
- **Impact**: Potential MITM position for traffic interception

## Remediation
- Segment network with VLANs
- Enable DNS filtering and monitoring
- Deploy ARP spoofing detection (e.g., arpwatch)
- Enforce encrypted protocols (HTTPS, DNSSEC, SSH)
