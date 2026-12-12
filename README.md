# DNS Traffic Analysis Using Wireshark

## Project Overview
This project investigates DNS traffic using Wireshark. It examines DNS queries, responses, record types, TTL values, response codes, UDP conversations, and multicast DNS (mDNS).

## Tools Used
- Wireshark
- Wi-Fi packet capture (PCAPNG)

## Key Findings
- Analysed 72,495 captured packets with zero dropped packets.
- Investigated DNS queries and responses.
- Identified an A record for youtube.com resolving to 172.217.20.238.
- Examined HTTPS DNS records (Type 65).
- Identified a CNAME response for cvr.inecnigeria.org.
- Investigated DNS TTL values.
- Analysed UDP DNS conversations.
- Examined multicast DNS service discovery.

## Security Assessment
The specific tests performed did not identify a confirmed malicious DNS indicator. The findings are limited to the captured traffic and do not establish that the entire network is free of threats.

## Project Deliverables
- Technical investigation report (PDF and DOCX).
- Wireshark DNS display filters and explanations.
- Evidence screenshots.
- Original packet capture, retained privately where appropriate.

## Skills Demonstrated
- Network traffic analysis
- DNS investigation
- Wireshark display filtering
- DNS record interpretation
- Basic network security investigation
