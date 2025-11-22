---
tags:
  - cheat-sheet
  - wireguard
  - vpn
  - networking
  - security
---
# ⚡ WireGuard Cheat Sheet

## 📌 WireGuard Basics

- **Protocol:** WireGuard (VPN)
    
- **Layer:** Network (Layer 3, OSI model)
    
- **Transport:** UDP-only
    
- **Encryption:** Modern crypto → ChaCha20, Poly1305, Curve25519, BLAKE2s
    
- **Design Goals:** Simplicity, speed, minimal code (~4,000 lines)
    
- **Use Cases:** Remote access, site-to-site VPNs, mobile VPNs
    

---

## 📑 Key Features

- Extremely fast (kernel module integration)
    
- Small codebase → easier auditing & higher security
    
- Uses **public/private keys** (like SSH)
    
- Stateless → supports roaming (mobile clients)
    
- Cross-platform (Linux, macOS, Windows, iOS, Android, BSD)
    

---

## 🔑 Key Management

### Generate keys

```bash
wg genkey | tee privatekey | wg pubkey > publickey
```

### Show QR code for mobile

```bash
qrencode -t ansiutf8 < wg0.conf
```

---

## ⚙️ Example Config

### 🔧 Server (`/etc/wireguard/wg0.conf`)

```ini
[Interface]
Address = 10.0.0.1/24
PrivateKey = <server_private_key>
ListenPort = 51820

[Peer]
PublicKey = <client_public_key>
AllowedIPs = 10.0.0.2/32
```

### 🔧 Client (`/etc/wireguard/wg0.conf`)

```ini
[Interface]
Address = 10.0.0.2/24
PrivateKey = <client_private_key>
DNS = 1.1.1.1

[Peer]
PublicKey = <server_public_key>
Endpoint = vpn.example.com:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

---

## 📊 Common Commands

```bash
# Start VPN
wg-quick up wg0

# Stop VPN
wg-quick down wg0

# Show interface and peers
wg show

# Show running interfaces
ip a | grep wg

# Restart WireGuard
systemctl restart wg-quick@wg0
```

---

## 🔒 Firewall & NAT

On server (Linux):

```bash
# Enable IP forwarding
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
sysctl -p

# Allow forwarding and NAT
iptables -A FORWARD -i wg0 -j ACCEPT
iptables -A FORWARD -o wg0 -j ACCEPT
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

---

## 📂 Useful Ports

- **51820/UDP** → Default WireGuard port
    
- Can run on any port (useful for stealth / firewall evasion)
    

---

## 🧩 Advanced Features

- **Split tunneling:** Control with `AllowedIPs`
    
    - `0.0.0.0/0` → Route all traffic
        
    - `10.0.0.0/24` → Route only VPN subnet
        
- **Roaming support:** Clients can move between networks without dropping tunnel
    
- **MFA / Extra security:** Combine with firewalls or SSO solutions
    

---

## 🧠 Key Notes

- WireGuard **does not have a built-in user management system** → handled by configs.
    
- Very lightweight → excellent for embedded systems, Raspberry Pi, VPS.
    
- Recommended for **mobile VPNs** due to quick reconnects.
    
- Use **PersistentKeepalive = 25** for NAT-traversal & mobile clients.
    
- Audit-friendly: far less code than OpenVPN/IPsec.
    