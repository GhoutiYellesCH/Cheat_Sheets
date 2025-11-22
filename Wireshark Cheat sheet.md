---
tags:
  - cheat-sheet
  - networking
  - wireshark
  - basics
---

# 🐬 Wireshark Cheat Sheet

## 🎯 Basics

- **Start Capture** → `Ctrl + E`  
- **Stop Capture** → `Ctrl + E` again  
- **Restart Capture** → `Ctrl + R`  
- **Open Capture File** → `Ctrl + O`  
- **Save Capture** → `Ctrl + S`  
- **Apply Display Filter** → `Ctrl + /`  
- **Clear Filter** → `Ctrl + Shift + C`  

---

## 🔍 Display Filter Examples

- `ip.addr == 192.168.1.1` → Show packets to/from IP  
- `tcp.port == 80` → Show TCP traffic on port 80  
- `udp.port == 53` → DNS traffic  
- `http` → Only HTTP packets  
- `dns` → Only DNS packets  
- `arp` → Only ARP packets  
- `icmp` → Ping packets  
- `tcp.flags.syn == 1 && tcp.flags.ack == 0` → SYN packets  
- `tcp.flags.reset == 1` → RST packets  

---

## 📦 Protocol Filters

- `ftp` → File Transfer Protocol  
- `smtp` → Mail traffic  
- `tls` → Encrypted HTTPS  
- `dhcp` → DHCP packets  
- `ssh` → Secure Shell  
- `ntp` → Network Time Protocol  

---

## ⚡ Useful Properties

- **Follow TCP Stream** → Right click > Follow > TCP Stream  
- **Packet Details Panel** → Expand headers (Ethernet, IP, TCP/UDP, Data)  
- **Color Coding** → Helps visualize protocols  
- **Expert Info** → Analysis of warnings, errors, malformed packets  

---

## 🛠️ Common Tasks

- **Find Handshake** → Filter: `tcp.flags.syn == 1`  
- **Check Retransmissions** → `tcp.analysis.retransmission`  
- **SSL/TLS Handshake** → Filter: `tls.handshake`  
- **Malformed Packets** → `malformed`  

---

## ⌨️ Keyboard Shortcuts

- **Zoom In** → `Ctrl + +`  
- **Zoom Out** → `Ctrl + -`  
- **Next Packet** → `↓`  
- **Previous Packet** → `↑`  
- **Expand All Packet Details** → `Shift + →`  
- **Collapse All Packet Details** → `Shift + ←`  

---

## 🧰 Pro Tips

- Use **capture filters** (Berkeley Packet Filter) to reduce file size.  
  - Example: `host 192.168.1.1` (only traffic from host)  
  - Example: `port 22` (only SSH traffic)  
- Save filters for quick access in **Filter Toolbar**.  
- Use **Statistics → Protocol Hierarchy** for overview.  
- Export packet objects (HTTP, SMB, etc.) via `File → Export Objects`.  

---
