---
tags:
  - cheat-sheet
  - tcp
  - networking
  - basics
---
# 🛰️ TCP Cheat Sheet

## 📌 TCP Basics

- **Protocol:** Transmission Control Protocol (TCP)
    
- **Layer:** Transport (Layer 4, OSI model)
    
- **Type:** Connection-oriented, reliable
    
- **Port Range:** 0 – 65535
    
- **Common Ports:**
    
    - 20/21 → FTP
        
    - 22 → SSH
        
    - 23 → Telnet
        
    - 25 → SMTP
        
    - 53 → DNS (TCP for zone transfers)
        
    - 80 → HTTP
        
    - 443 → HTTPS
        

---

## 📑 TCP Header Fields

- **Source Port (16 bits)** – Sending process
    
- **Destination Port (16 bits)** – Receiving process
    
- **Sequence Number (32 bits)** – Order of segments
    
- **Acknowledgment Number (32 bits)** – Next expected byte
    
- **Data Offset (4 bits)** – Header length
    
- **Flags (6 bits)** – Control flow (see below)
    
- **Window Size (16 bits)** – Flow control
    
- **Checksum (16 bits)** – Error detection
    
- **Urgent Pointer (16 bits)** – Urgent data
    

---

## 🚦 TCP Flags

- **SYN** – Synchronize (initiate connection)
    
- **ACK** – Acknowledgment (confirm data receipt)
    
- **FIN** – Finish (terminate connection)
    
- **RST** – Reset (abort connection)
    
- **PSH** – Push (force delivery)
    
- **URG** – Urgent (priority data)
    

---

## 🔄 TCP Handshake (3-way)

1. **SYN** → Client → Server
    
2. **SYN + ACK** → Server → Client
    
3. **ACK** → Client → Server
    

---

## 🧩 TCP Termination (4-way)

1. Client → FIN
    
2. Server → ACK
    
3. Server → FIN
    
4. Client → ACK
    

---

## 📊 TCP States

- LISTEN
    
- SYN-SENT
    
- SYN-RECEIVED
    
- ESTABLISHED
    
- FIN-WAIT-1
    
- FIN-WAIT-2
    
- CLOSE-WAIT
    
- CLOSING
    
- LAST-ACK
    
- TIME-WAIT
    
- CLOSED
    

---

## ⚙️ Useful Commands

### 🔍 Linux

```bash
# Show TCP connections
netstat -tn

# Monitor TCP traffic
tcpdump -i eth0 tcp

# Show listening ports
ss -tuln
```

### 🖥️ Windows

```powershell
# Show TCP connections
netstat -ano | findstr "TCP"

# Test TCP port
Test-NetConnection -ComputerName 192.168.1.1 -Port 80
```

---

## 🧠 Key Notes

- TCP guarantees: **reliability, ordering, error checking**.
    
- Uses **sliding window** for flow control.
    
- Vulnerable to attacks: **SYN flood, RST injection**.
    
- Compared to UDP: **slower but reliable**.
    

---
