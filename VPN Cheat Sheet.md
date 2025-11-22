---
tags:
  - cheat-sheet
  - vpn
  - tunneling
  - networking
  - security
  - basics
---
# 🛡️ VPN Cheat Sheet

## 📌 VPN Basics

- **Definition:** Virtual Private Network (VPN) → creates a secure, encrypted tunnel between client and server across an untrusted network (like the Internet).
    
- **Layer:** Can operate at different OSI layers (2–7).
    
- **Benefits:**
    
    - Confidentiality (encryption)
        
    - Integrity (protection from tampering)
        
    - Authentication (identity check)
        
    - Remote access & site-to-site networking
        
    - Bypass geo-restrictions / censorship
        

---

## 📑 Common VPN Protocols

### 🔒 IPsec (Layer 3)

- Uses **AH (Authentication Header)** + **ESP (Encapsulating Security Payload)**.
    
- Two modes:
    
    - **Transport mode** → encrypts payload only
        
    - **Tunnel mode** → encrypts entire packet
        
- Often combined with **IKEv2** for key exchange.
    

### 🔒 OpenVPN (Layer 5–7)

- Uses **SSL/TLS** for authentication & encryption.
    
- Works on **TCP or UDP**.
    
- Highly configurable, supports certificates, pre-shared keys.
    

### ⚡ WireGuard (Layer 3)

- Modern, lightweight, kernel-based.
    
- Uses **ChaCha20, Poly1305, Curve25519** crypto.
    
- Fast and easy to configure, UDP-only.
    

### 🔑 L2TP/IPsec (Layer 2/3)

- Layer 2 Tunneling Protocol + IPsec for encryption.
    
- More stable than PPTP, but slower than WireGuard/OpenVPN.
    

### 🛑 PPTP (Layer 2)

- Old and insecure. Should **not** be used anymore.
    

---

## ⚙️ Configuration Examples

### 🔍 OpenVPN

```bash
# Start OpenVPN with config
openvpn --config myvpn.ovpn

# Example client.conf snippet
client
dev tun
proto udp
remote vpn.example.com 1194
cipher AES-256-CBC
auth SHA256
```

### 🔍 WireGuard

```bash
# Generate keys
wg genkey | tee privatekey | wg pubkey > publickey

# Example wg0.conf
[Interface]
PrivateKey = <client_private_key>
Address = 10.0.0.2/24
DNS = 1.1.1.1

[Peer]
PublicKey = <server_public_key>
Endpoint = vpn.example.com:51820
AllowedIPs = 0.0.0.0/0
```

```bash
# Start interface
wg-quick up wg0
```

### 🔍 StrongSwan (IPsec)

```bash
# Example /etc/ipsec.conf
config setup
conn myvpn
    keyexchange=ikev2
    left=%defaultroute
    leftid=@client
    right=vpn.example.com
    rightid=@server
    auto=start
```

---

## 📊 VPN Ports

- **1194/UDP** → OpenVPN (default)
    
- **51820/UDP** → WireGuard
    
- **500/UDP & 4500/UDP** → IPsec/IKE
    
- **1701/UDP** → L2TP
    
- **1723/TCP** → PPTP (deprecated)
    
- **443/TCP/UDP** → OpenVPN over HTTPS (bypass firewalls)
    

---

## 🧩 Advanced Features

- **Split tunneling** → Route only some traffic through VPN.
    
- **Full tunnel** → Route all traffic through VPN.
    
- **MPLS VPN** → Used by ISPs for enterprise WANs.
    
- **SSL VPNs** → Web-based access portals for remote workers.
    

---

## 🛡️ Security Best Practices

- Prefer **WireGuard** or **OpenVPN** over older protocols.
    
- Disable **PPTP** → weak encryption, easily cracked.
    
- Use **TLS 1.2/1.3** for OpenVPN.
    
- Rotate keys regularly.
    
- Restrict access with firewalls (e.g., only allow specific VPN clients).
    
- Use **multi-factor authentication** (MFA).
    

---

## 🔍 Useful Commands

```bash
# Check VPN tunnel interfaces
ip a | grep tun

# Show WireGuard status
wg show

# Show OpenVPN logs
journalctl -u openvpn

# Test if traffic goes through VPN
curl ifconfig.me
```

---

## 🧠 Key Notes

- VPNs can **hide your IP**, but the **VPN provider can still see your traffic**.
    
- Always use **trusted providers** or self-host your VPN.
    
- VPN ≠ anonymity → use with Tor if you need full anonymity.
    
- Modern standard: **WireGuard** for speed, **OpenVPN** for compatibility, **IPsec** for enterprise.
    
