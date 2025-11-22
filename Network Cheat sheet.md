---
tags:
  - network
  - cheat-sheet
  - basics
---
# 🌐 Networking Cheat Sheet

## 1. OSI Model (7 Layers)

1. **Physical** → Cables, hubs, signals
    
2. **Data Link** → MAC, switches, Ethernet (Frames)
    
3. **Network** → IP, routers (Packets)
    
4. **Transport** → TCP/UDP, ports (Segments/Datagrams)
    
5. **Session** → Communication management
    
6. **Presentation** → Data translation, encryption, compression
    
7. **Application** → HTTP, DNS, FTP, SMTP, etc.
    

👉 Mnemonic: **P lease D o N ot T ell S uch P eople A nything**

---

## 2. Common Protocols & Ports

- **HTTP** → 80
    
- **HTTPS** → 443
    
- **FTP** → 20 (data), 21 (control)
    
- **SSH** → 22
    
- **Telnet** → 23
    
- **SMTP** → 25
    
- **DNS** → 53
    
- **DHCP** → 67/68
    
- **TFTP** → 69
    
- **POP3** → 110
    
- **IMAP** → 143
    
- **SNMP** → 161/162
    
- **LDAP** → 389 (636 for LDAPS)
    
- **RDP** → 3389
    

---

## 3. IP Addressing

- **IPv4**: 32-bit (e.g., 192.168.1.1)
    
- **IPv6**: 128-bit (e.g., fe80::1)
    
- **Private Ranges (IPv4)**:
    
    - 10.0.0.0 – 10.255.255.255
        
    - 172.16.0.0 – 172.31.255.255
        
    - 192.168.0.0 – 192.168.255.255
        

**Subnetting Quick Reference**

- /8 → 255.0.0.0 (16M hosts)
    
- /16 → 255.255.0.0 (65K hosts)
    
- /24 → 255.255.255.0 (254 hosts)
    

---

## 4. TCP vs UDP

- **TCP**: Reliable, connection-oriented (HTTP, SSH, FTP, SMTP).
    
- **UDP**: Faster, connectionless (DNS, DHCP, VoIP, Streaming).
    

---

## 5. Important Networking Commands

### Linux / macOS

```bash
ifconfig           # Show interfaces (deprecated: use ip addr)
ip addr            # Show IPs
ping google.com    # Check connectivity
traceroute 8.8.8.8 # Show route
netstat -tulnp     # Show open ports
ss -tulnp          # Better netstat replacement
dig example.com    # DNS lookup
nslookup example.com # DNS lookup
curl -I example.com # Fetch headers
wget example.com   # Download file
```

### Windows

```powershell
ipconfig /all       # Show IP config
ping google.com     # Check connectivity
tracert 8.8.8.8     # Trace route
netstat -ano        # Show open ports
nslookup example.com # DNS lookup
```

---

## 6. Common Networking Devices

- **Hub** → Broadcasts to all
    
- **Switch** → Uses MAC address (Layer 2)
    
- **Router** → Routes packets via IP (Layer 3)
    
- **Firewall** → Filters traffic by rules
    
- **Proxy** → Acts as intermediary
    

---

## 7. Wireshark Filters

- `ip.addr == 192.168.1.1`
    
- `tcp.port == 80`
    
- `http`
    
- `dns`
    
- `tcp.flags.syn == 1 && tcp.flags.ack == 0` (SYN packets)
    

---

## 8. Useful Networking Tools

- **nmap** → Port scanning
    
- **netcat (nc)** → Debugging, reverse shells
    
- **tcpdump** → Packet capture CLI
    
- **Wireshark** → Packet analysis GUI
    
- **iperf** → Bandwidth testing
    

---

⚡Pro Tip: For security and system design, focus on **TCP/UDP basics, DNS, routing, subnetting, firewalls, and packet analysis**.
