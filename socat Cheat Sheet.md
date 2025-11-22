---
tags:
  - cheat-sheet
  - socat
  - sockets
  - networking
  - linux
---
# 🛰️ socat Cheat Sheet

## 📌 socat Basics

- **Definition:** `socat` = "SOcket CAT" → a multipurpose relay tool for bidirectional data transfer.  
- **Similar to:** `netcat (nc)` but more powerful (supports many protocols).  
- **Use Cases:** Port forwarding, proxying, tunneling, socket testing, serial comms.  
- **Layer:** Transport/Application.  

---

## ⚙️ Basic Usage

```bash
socat [options] <address1> <address2>
````

- **address1** → source (stdin, TCP, UDP, file, socket, etc.)
    
- **address2** → destination (stdout, TCP, UDP, socket, etc.)
    

---

## 🔑 Common Examples

### 1️⃣ TCP Client & Server

```bash
# TCP server listening on port 8080
socat TCP-LISTEN:8080,reuseaddr,fork -

# TCP client connecting to server
socat - TCP:127.0.0.1:8080
```

### 2️⃣ UDP Example

```bash
# UDP server
socat UDP-LISTEN:8080,fork -

# UDP client
socat - UDP:127.0.0.1:8080
```

### 3️⃣ Port Forwarding

```bash
# Forward local port 8080 to remote host:80
socat TCP-LISTEN:8080,fork TCP:example.com:80
```

### 4️⃣ File Transfer

```bash
# Send file
socat TCP-LISTEN:9000,reuseaddr,fork OPEN:file.txt

# Receive file
socat TCP:127.0.0.1:9000 OPEN:received.txt,creat
```

### 5️⃣ Serial to Network

```bash
socat TCP-LISTEN:1234,fork /dev/ttyUSB0,raw,echo=0
```

---

## 📑 Special Addresses

- **TCP:** `TCP:<host>:<port>`
    
- **UDP:** `UDP:<host>:<port>`
    
- **UNIX socket:** `UNIX:/path/socket`
    
- **File:** `OPEN:/path/to/file`
    
- **Standard I/O:** `-`
    
- **PTY (pseudo-terminal):** `PTY`
    

---

## 🔍 Useful Options

- **fork** → Handle multiple connections.
    
- **reuseaddr** → Allow rebinding to the same port.
    
- **crlf** → Convert LF → CRLF (useful for telnet).
    
- **raw** → Disable terminal line processing.
    
- **echo=0** → Disable echo.
    

---

## 🛠️ Debugging & Testing

```bash
# Echo server
socat TCP-LISTEN:1234,fork EXEC:/bin/cat

# Connect to HTTPS server
socat - OPENSSL:example.com:443,verify=0

# Test syslog over UDP
socat - UDP:127.0.0.1:514 <<< "<34>1 Test syslog message"
```

---

## ⚠️ Common Issues

- **Port in use** → Use `reuseaddr`.
    
- **Multiple clients** → Add `fork`.
    
- **SSL errors** → Use `verify=0` for testing only.
    
- **Permissions** → Root may be required for low ports (<1024) and raw sockets.
    

---

## 🧠 Key Notes

- `socat` = **netcat on steroids** (supports more protocols & chaining).
    
- Useful for **pivoting in pentests** (forwarding traffic through compromised hosts).
    
- Can act as **proxy, relay, or bridge** between different protocols.
    
- Combine with **SSL, UNIX sockets, serial ports** for advanced setups.
    

---

```

⚡ Would you like me to also create a **socat Pentester’s Cheat Sheet** (pivoting, reverse shells, tunneling over socat) — tailored for offensive security use cases?
```