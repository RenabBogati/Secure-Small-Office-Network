# Network Traffic Analysis

An offline study of how different Nmap scan types appear in packet captures and how to inspect those packets with Wireshark.

## What's included

- `.pcapng` examples for TCP, UDP, and SCTP scan types
- [`source-lab-notes.md`](source-lab-notes.md), the detailed notes supplied with the captures

## Review a capture

1. Open a capture in [Wireshark](https://www.wireshark.org/).
2. Try display filters such as `tcp`, `udp`, `sctp`, or `ip.addr == <lab-ip>`.
3. Inspect packet flags and responses, then compare them with the scan notes.

These are sample captures for offline analysis. Only run network discovery on systems you own or are explicitly authorized to assess. The original notes and captures are retained as supplied; add your own observations separately when extending this study.

## References

- [Nmap port scanning techniques](https://nmap.org/book/man-port-scanning-techniques.html)
- [Nmap service and version detection](https://nmap.org/book/vscan.html)
- [Nmap Scripting Engine](https://nmap.org/book/nse.html)
