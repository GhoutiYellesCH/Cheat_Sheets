---
tags:
  - cheat-sheet
  - tunneling
  - networking
  - basics
---
# 🌐 Tunneling Cheat Sheet

## 📌 Tunneling Basics

- **Definition:** Encapsulating one protocol inside another to bypass restrictions, secure traffic, or extend networks.
    
- **Layers:** Can occur at multiple OSI layers (2–7).
    
- **Use Cases:**
    
    - VPNs (remote access, site-to-site)
        
    - Bypassing firewalls & censorship
        
    - Secure remote access
        
    - Port forwarding
        
    - Encrypted communication
        

---

## 📑 Common Tunneling Protocols

### 🔒 SSH Tunneling

- **Local forwarding:** Map local port → remote service
    
    ```bash
    ssh -L 8080:localhost:80 user@server
    ```
    
- **Remote forwarding:** Expose local service on remote host
    
    ```bash
    ssh -R 9090:localhost:22 user@server
    ```
    
- **Dynamic forwarding (SOCKS proxy):**
    
    ```bash
    ssh -D 1080 user@server
    ```
    

---

### 🔑 VPN Protocols

- **PPTP** → Outdated, insecure (avoid).
    
- **L2TP/IPsec** → Better but can be blocked.
    
- **OpenVPN** → SSL/TLS-based, highly configurable.
    
- **WireGuard** → Lightweight, modern crypto, UDP-only.
    
- **IPsec** → Network-layer security (AH, ESP).
    

---

### 🌍 HTTP/HTTPS Tunneling

- Encapsulate traffic inside HTTP(S) requests → useful for **firewall evasion**.
    
- Tools: `corkscrew`, `hts`, `proxytunnel`.
    

---

### 📡 GRE (Generic Routing Encapsulation)

- Encapsulates Layer 3 packets.
    
- Used for VPNs and routing protocols.
    
- Often combined with IPsec for encryption.
    

---

### 📨 ICMP Tunneling

- Encapsulates data inside ICMP echo (ping) requests.
    
- Tools: `icmptunnel`, `ptunnel`.
    
- Mostly used for **covert channels & red team ops**.
    

---

### 🖧 DNS Tunneling

- Encodes data inside DNS queries/responses.
    
- Tools: `iodine`, `dnscat2`.
    
- Often abused for **data exfiltration & C2**.
    

---

## ⚙️ Useful Commands

### 🔍 OpenVPN

```bash
openvpn --config myvpn.ovpn
```

### 🔍 WireGuard

```bash
wg genkey | tee privatekey | wg pubkey > publickey
wg-quick up wg0
```

### 🔍 socat (general tunneling tool)

```bash
# Forward local port 8080 to remote 10.0.0.5:22
socat TCP-LISTEN:8080,fork TCP:10.0.0.5:22
```

---

## 🧠 Key Notes

- **Encapsulation adds overhead** → more latency, less throughput.
    
- Some tunnels provide **encryption (SSH, VPNs)** while others don’t (GRE, raw).
    
- Tunneling can be used for **legitimate purposes (VPNs)** or **malicious ones (data exfiltration, bypassing controls)**.
    
- Firewalls/IDS can detect tunnels → use **obfuscation (stunnel, obfsproxy, Shadowsocks)** to hide them.
