# SOC Network Traffic Investigation Using Wireshark

## 1. Project Overview

This project focuses on network traffic investigation using Wireshark. The main objective is to capture, monitor and analyse network packets to understand communication between devices and identify unusual network activities.

This project demonstrates basic network monitoring and investigation techniques performed by Security Operations Center (SOC) analysts.

## 2. Project Objectives

- Capture network traffic using Wireshark.
- Understand different network protocols.
- Analyse DNS requests and TCP connections.
- Examine TLS encrypted communication.
- Investigate source and destination IP addresses.
- Identify unusual network communication patterns.
- Document network investigation findings.

## 3. Tools and Technologies Used

| Tool | Purpose |
|------|---------|
| Wireshark | Network traffic analysis |
| Windows 11 | Operating system |
| PCAPNG | Packet capture file format |

## 4. Project Methodology

**Step 1: Network Traffic Capture**

Selected the active Wi-Fi network interface in Wireshark and captured network packets while browsing websites.

**Step 2: DNS Traffic Analysis**

Used the "dns" display filter to examine DNS requests and domain name resolution.

**Step 3: TCP Traffic Analysis**

Used the "tcp" display filter to inspect TCP communication between source and destination IP addresses.

**Step 4: TLS Traffic Analysis**

Used the "tls" display filter to examine encrypted network communication.

**Step 5: HTTP Traffic Analysis**

Used the "http" display filter to inspect HTTP packets, if available in the capture.

**Step 6: Network Investigation**

Reviewed captured packets, examined communication patterns and documented observations.

## 5. Wireshark Display Filters Used

| Display Filter | Purpose |
|----------------|---------|
| "dns" | Analyse DNS traffic |
| "tcp" | Analyse TCP packets |
| "tls" | Analyse encrypted traffic |
| "http" | Analyse HTTP traffic |

## 6. Investigation Findings

The following observations were recorded during the network traffic investigation:

- **Total packets captured:** 4,500+ (highest frame number observed: 4523)
- **Protocols identified:** DNS, TCP, TLSv1.2, HTTP/1.1 (over IPv6)
- **DNS analysis:** The client sent DNS queries (A and AAAA) to the local router (fe80::1) and received responses for Microsoft domains such as download.windowsupdate.com, fe2cr.update.microsoft.com, definitionupdates.microsoft.com and v10.events.data.microsoft.com. The CNAME chain for download.windowsupdate.com led to a Fastly CDN server.
- **TCP analysis:** Normal connections were observed, including a SYN followed by ACK packets from the client to a server on port 80, and long HTTPS sessions to port 443 with ACK packets and reassembled segments. One connection (port 49982) was closed with an RST, ACK packet in frame 4490.
- **TLS analysis:** HTTPS traffic used TLS 1.2 and showed as "Application Data", so the content is encrypted and cannot be read. Some TLS packets were flagged with "TCP Previous segment not captured", "TCP Out-Of-Order" and "Ignored Unknown Record" (frames 867, 877 and 878).
- **Unusual activity:** No malicious activity was identified. The traffic was mainly Windows Update downloads (.cab files over HTTP from download.windowsupdate.com, with the Windows-Update-Agent user agent). The only anomalies were the TCP out-of-order and missing-segment warnings and the RST, ACK in frame 4490, which are most likely caused by packet loss during Wi-Fi capture or an idle connection being closed.

## 7. Skills Gained

- Network traffic monitoring
- Packet inspection
- DNS analysis
- TCP/IP fundamentals
- Network protocol analysis
- Basic threat investigation
- Security monitoring
- Technical documentation

## 8. Project Outcome

Successfully captured and analysed network traffic using Wireshark. The investigation provided practical experience in understanding network protocols, examining communication patterns and documenting network activity.
  

## 9. Conclusion

This project provided hands-on experience in network traffic investigation using Wireshark. It helped develop foundational skills relevant to SOC analyst roles, particularly network monitoring, packet analysis and security investigation.

**Project Status:** Completed
