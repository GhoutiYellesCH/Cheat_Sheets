---
tags:
  - cheat-sheet
  - sockets
  - tcp
  - udp
  - networking
  - programming
---
# 🛰️ Socket Programming Cheat Sheet

## 📌 Socket Basics

- **Definition:** An endpoint for sending/receiving data across a network.  
- **Layer:** Transport (TCP/UDP, OSI Layer 4) & Application (API).  
- **Types:**
  - **Stream (SOCK_STREAM)** → TCP (reliable, connection-oriented).  
  - **Datagram (SOCK_DGRAM)** → UDP (fast, connectionless).  
  - **Raw Sockets** → Direct access to IP packets (requires root/admin).  

---

## ⚙️ Common Socket APIs

### In C (POSIX)

```c
int socket(int domain, int type, int protocol);
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
int listen(int sockfd, int backlog);
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
ssize_t send(int sockfd, const void *buf, size_t len, int flags);
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
int close(int sockfd);
````

### In Python

```python
import socket

# TCP Client
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(("127.0.0.1", 8080))
s.sendall(b"Hello")
data = s.recv(1024)
s.close()

# UDP Client
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.sendto(b"Hello", ("127.0.0.1", 8080))
data, addr = s.recvfrom(1024)
s.close()
```

### In JavaScript (Node.js)

```javascript
// TCP Client
const net = require('net');
const client = new net.Socket();
client.connect(8080, '127.0.0.1', () => {
  client.write("Hello");
});
client.on('data', data => console.log(data.toString()));
client.on('close', () => console.log("Connection closed"));

// UDP Client
const dgram = require('dgram');
const client = dgram.createSocket('udp4');
client.send("Hello", 8080, "127.0.0.1");
```

---

## 📑 Socket Options

- **SO_REUSEADDR** → Reuse local addresses.
    
- **SO_KEEPALIVE** → Enable TCP keepalive probes.
    
- **SO_RCVBUF / SO_SNDBUF** → Set buffer sizes.
    
- **TCP_NODELAY** → Disable Nagle’s algorithm (send small packets immediately).
    

```c
int opt = 1;
setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));
```

---

## 🔑 TCP vs UDP (Socket Use)

|Feature|TCP (SOCK_STREAM)|UDP (SOCK_DGRAM)|
|---|---|---|
|Connection|Yes (3-way handshake)|No (connectionless)|
|Reliability|Reliable, ordered, error-checked|Best effort, unordered|
|Speed|Slower (overhead)|Faster (low latency)|
|Use Cases|HTTP, SSH, FTP|DNS, VoIP, gaming|

---

## 🛠️ Useful Commands

```bash
# Test TCP connection
nc -v 127.0.0.1 8080

# Listen for TCP connections
nc -lvp 8080

# Send UDP packet
echo "hi" | nc -u 127.0.0.1 8080

# Show open sockets
ss -tuln
```

---

## ⚠️ Common Issues

- **“Address already in use”** → Use `SO_REUSEADDR` or change port.
    
- **Blocking sockets** → Use non-blocking or `select/poll/epoll` for scalability.
    
- **Firewalls/NAT** → May block inbound/outbound socket connections.
    
- **Partial sends/receives** → Always check return values and loop until complete.
    

---

## 🧠 Key Notes

- A **socket = IP + Port + Protocol**.
    
- TCP sockets require `listen()` + `accept()`.
    
- UDP sockets use `sendto()` / `recvfrom()` (no connection).
    
- Use **select/epoll** for scalable, multiplexed I/O.
    
- Insecure by default → wrap in **TLS (SSL sockets)** for encryption.
    