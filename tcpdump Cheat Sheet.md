---
tags:
  - cheat-sheet
  - networking
  - tcpdump
  - cli
---

# 🐚 tcpdump Cheat Sheet

## 🎯 Overview

- **tcpdump** → Command-line packet analyzer.  
- Captures and displays packets for debugging, analysis, and troubleshooting.  
- Supports **BPF (Berkeley Packet Filters)** for powerful filtering.  
- Equivalent GUI tool → **Wireshark**.  

---

## 🏷️ Basic Syntax

```bash
tcpdump [options] [expression]
````

Example:

```bash
tcpdump -i eth0 tcp port 80
```

---

## 📦 Common Options

- `-i eth0` → Capture on interface eth0
    
- `-i any` → Capture on all interfaces
    
- `-c 10` → Capture only 10 packets
    
- `-n` → Don’t resolve hostnames
    
- `-nn` → Don’t resolve hostnames or ports
    
- `-v`, `-vv`, `-vvv` → Increase verbosity
    
- `-q` → Less verbose (quiet)
    
- `-X` → Show packet contents in hex + ASCII
    
- `-A` → Show packet contents in ASCII only
    
- `-xx` → Show headers in hex
    
- `-s 0` → Capture full packet (not truncated)
    
- `-w file.pcap` → Write to file (for Wireshark)
    
- `-r file.pcap` → Read from capture file
    

---

## 🔍 Filters (Expressions)

- **Host Filters**
    
    - `host 192.168.1.10` → Capture traffic from/to IP
        
    - `src host 10.0.0.1` → Capture traffic from source IP
        
    - `dst host 8.8.8.8` → Capture traffic to destination IP
        
- **Port Filters**
    
    - `port 80` → Capture traffic on port 80
        
    - `src port 22` → Capture packets from source port 22
        
    - `dst port 53` → Capture packets to port 53
        
- **Protocol Filters**
    
    - `tcp` → Only TCP packets
        
    - `udp` → Only UDP packets
        
    - `icmp` → Only ICMP (ping) packets
        
    - `arp` → Only ARP packets
        
- **Logical Operators**
    
    - `and` → Both conditions
        
    - `or` → Either condition
        
    - `not` → Exclude condition
        

Example:

```bash
tcpdump -i eth0 src host 192.168.1.10 and dst port 22
```

---

## 📊 Common Use Cases

```bash
# Capture all packets on eth0
tcpdump -i eth0

# Capture HTTP traffic
tcpdump -i eth0 tcp port 80

# Capture DNS traffic
tcpdump -i eth0 udp port 53

# Capture traffic from specific IP
tcpdump -i eth0 host 192.168.1.100

# Capture only TCP SYN packets (handshake)
tcpdump 'tcp[tcpflags] & tcp-syn != 0'

# Capture traffic between two hosts
tcpdump -i eth0 host 192.168.1.10 and host 192.168.1.20

# Capture only 100 packets
tcpdump -c 100 -i eth0
```

---

## 🧰 Advanced Examples

```bash
# Save capture to file for Wireshark
tcpdump -i eth0 -w capture.pcap

# Read from saved file
tcpdump -r capture.pcap

# Capture packets > 1000 bytes
tcpdump -i eth0 greater 1000

# Capture packets on multiple ports
tcpdump 'port 22 or port 80 or port 443'

# Show full packet contents
tcpdump -i eth0 -s 0 -X

# Capture traffic on subnet
tcpdump net 192.168.1.0/24
```

---

## ⚡ Pro Tips

- Use `-nn` to avoid slow DNS lookups.
    
- Combine with `grep` for filtering output:
    
    ```bash
    tcpdump -i eth0 -nn | grep "192.168.1.10"
    ```
    
- Always run with `sudo` for full packet capture.
    
- Store large captures with `-w file.pcap` and analyze in **Wireshark**.
    
