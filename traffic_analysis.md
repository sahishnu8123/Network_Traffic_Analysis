# Network Traffic Analysis

## 1. Introduction

Wireshark is a network analysis tool used to capture and inspect network packets

## 2. Packet Capture

I used Wireshark in Kali Linux to capture live network traffic

I generated traffic by browsing websites and using the ping command

After capturing for around one minute, I stopped and saved the packets as `network-traffic.pcap`

## 3. Protocol Analysis

I used display filters to identify different protocols in the captured traffic

### DNS

Filter used: `dns`

Observed DNS packets related to domain name queries and responses

### TCP

Filter used: `tcp`

Observed TCP packets used for communication between network devices

### UDP

Filter used: `udp`

Observed UDP packets used for connectionless communication

### HTTP

Filter used: `http`

Checked for HTTP packets in the captured traffic

## 4. Findings

- Captured live network packets using Wireshark
- Identified DNS, TCP and UDP traffic
- Applied display filters to examine specific protocols
- Saved the packet capture for further analysis

## 5. Conclusion

This task helped me understand how network traffic works and how different protocols can be identified using Wireshark

I also learned how to capture packets, apply filters and inspect packet details
