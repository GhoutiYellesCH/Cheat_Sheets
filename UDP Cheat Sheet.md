---
tags:
  - cheat-sheet
  - networking
  - udp
  - basics
---
# 📡 UDP Cheat Sheet

## 🎯 Overview

- **UDP (User Datagram Protocol)** is a **connectionless**, lightweight transport protocol.  
- Faster than TCP, but **unreliable** (no acknowledgment, retransmission, or ordering).  
- Commonly used in **real-time applications**: DNS, VoIP, streaming, gaming.  

---

## 🏷️ Key Properties

- **Protocol Number** → 17  
- **Header Size** → 8 bytes  
- **Max Datagram Size** → 65,535 bytes (including header)  
- **No flow control** → Packets may be dropped  
- **No error correction** → Only checksum  

---

## 📦 UDP Header Format (8 bytes total)

| Field           | Size | Description |
|-----------------|------|-------------|
| Source Port     | 16 b | Sending app’s port |
| Destination Port| 16 b | Receiving app’s port |
| Length          | 16 b | Header + data |
| Checksum        | 16 b | Error detection (optional in IPv4, mandatory in IPv6) |

---

## 🔢 Common UDP Ports

- **53** → DNS  
- **67/68** → DHCP  
- **69** → TFTP  
- **123** → NTP  
- **161/162** → SNMP  
- **500** → ISAKMP (IPSec VPNs)  
- **1701** → L2TP  
- **1812/1813** → RADIUS  
- **514** → Syslog  
- **1194** → OpenVPN  

---

## 🔍 Wireshark Filters (UDP)

- `udp` → Show all UDP packets  
- `udp.port == 53` → Only DNS traffic  
- `udp.srcport == 123` → NTP responses  
- `udp.dstport == 67 || udp.dstport == 68` → DHCP  
- `ip.addr == 192.168.1.10 && udp` → UDP traffic from/to host  

---

## 🛠️ Linux Networking Commands

```bash
# Check open UDP ports
netstat -anu

# Using ss (modern netstat)
ss -u -a

# Test UDP connectivity with netcat
nc -u -v 192.168.1.10 12345

# Listen on UDP port
nc -u -l 12345
```

## ⚡ When to Use UDP

✅ **Low latency** needed  
✅ **Streaming media** (video/audio)  
✅ **Gaming** (fast updates, packet loss tolerable)  
✅ **Broadcast/Multicast** communication  
❌ **Not suitable** for applications needing guaranteed delivery (use TCP instead).

---

## 🧰 Pro Tips

- Combine UDP with **application-level checks** if reliability is required.
    
- For **high performance networking**, UDP is often wrapped with protocols like **QUIC**.
    
- Use `tcpdump udp` or `wireshark` to analyze real-time UDP traffic.
    
