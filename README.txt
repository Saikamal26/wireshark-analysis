# Network Traffic Analysis using Wireshark

## Objective
To capture and analyze live network traffic and identify different network protocols.

---

## Tool Used
- Wireshark

---

## Steps Performed
1. Started packet capture on active interface (eth0)
2. Generated traffic using:
   - Web browsing (Google search)
   - Ping command
3. Stopped capture after sufficient traffic was collected
4. Applied filters to analyze protocols

---

## Protocols Identified

### 1. DNS (Domain Name System)
- Observed DNS queries for domains like `kit.fontawesome.com`
- DNS response included:
  - CNAME redirection to Cloudflare
  - IP address resolution

---

### 2. TCP (Transmission Control Protocol)
- Observed TCP 3-way handshake:
  - SYN → SYN-ACK → ACK
- Used to establish reliable connection

---

### 3. TLS (Transport Layer Security)
- Observed TLSv1.3 handshake:
  - Client Hello
  - Server Hello
- Ensures encrypted communication

---

### 4. QUIC Protocol
- Observed QUIC traffic (UDP-based)
- Used for HTTP/3 communication
- Faster than traditional TCP-based HTTPS

---

### 5. ICMP (Ping)
- Observed ICMP request and reply packets
- Used for connectivity testing

---

## Observations
- DNS resolution happens before communication
- TCP establishes connection before data transfer
- TLS encrypts communication
- Modern websites use QUIC for performance
- Most web traffic is encrypted and cannot be read

---

## Conclusion
The packet capture demonstrates how multiple protocols work together in real-world network communication. DNS resolves domain names, TCP establishes connections, TLS secures communication, and QUIC improves performance.

---

## Files Included
- capture.pcapng
- screenshots/