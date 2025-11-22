---
tags:
  - cheat-sheet
  - zscaler
  - vpn
  - proxy
  - security
---
# 🛰️ Zscaler Cheat Sheet

## 📌 Zscaler Basics

- **Type:** Cloud-based security platform  
- **Functions:** Secure Web Gateway (SWG), Cloud Firewall, CASB, Zero Trust Network Access (ZTNA)  
- **Replaces:** Traditional VPN + on-premise proxies/firewalls  
- **Deployment:** Agent-based (Zscaler Client Connector, aka ZCC) or agentless (traffic forwarding)  

---

## ⚙️ Core Components

- **ZIA (Zscaler Internet Access)**  
  - Protects users browsing the internet.  
  - URL filtering, malware protection, SSL inspection, DLP.  

- **ZPA (Zscaler Private Access)**  
  - Zero Trust VPN alternative.  
  - Provides secure access to internal apps without exposing them to the internet.  

- **ZDX (Zscaler Digital Experience)**  
  - Monitors performance of apps, networks, and devices.  
  - Helps troubleshoot slow SaaS/VPN performance.  

---

## 🔑 Key Features

- **SSL Inspection (SSL Bump)** → Decrypts & inspects TLS traffic.  
- **Cloud Sandbox** → Detonates suspicious files.  
- **CASB** → Controls SaaS usage & data security.  
- **ZTNA** → Application-level access control.  
- **Firewall-as-a-Service** → Cloud-native L3–L7 firewall.  
- **Always-on Protection** → Traffic routed via nearest Zscaler data center.  

---

## 📑 Traffic Forwarding Methods

- **Zscaler Client Connector (ZCC)** – Endpoint agent.  
- **PAC File / Proxy Settings** – Direct browser proxy config.  
- **GRE/IPsec Tunnel** – From branch firewall/router to Zscaler cloud.  
- **VPN Integration** – Forward traffic via VPN concentrator.  

---

## 🛠️ Useful CLI Commands (ZCC Agent)

```bash
# Show Zscaler agent status
zscaler diagnostics

# Collect logs for troubleshooting
zscaler logs --collect

# Reset client connector
zscaler reset
````

_(Exact command syntax may vary by OS/version — check `zscaler diagnostics`)_

---

## 🔍 Admin Portal Tips

- **Policy Management** → Configure URL filtering, SSL inspection, DLP, FW rules.
    
- **Analytics & Logs** → Review user activity, blocked connections, malware.
    
- **User Authentication** → Integrates with SAML, Azure AD, Okta, LDAP.
    
- **App Segmentation (ZPA)** → Map apps to specific user groups.
    

---

## ⚠️ Common Issues

- **Certificate Trust** → Users must trust Zscaler’s root CA for SSL inspection.
    
- **App Breakage** → Apps with **certificate pinning** (banking, some SaaS) may fail under SSL inspection.
    
- **Performance** → Wrong data center assignment can add latency.
    
- **Agent Conflicts** → ZCC may conflict with existing VPNs or security tools.
    

---

## 🧠 Key Notes

- Zscaler ≠ traditional VPN → It’s **cloud proxy + zero trust access**.
    
- Enforces **least privilege access** at the app level.
    
- All traffic is **forwarded to the nearest Zscaler node** → inspected → forwarded to destination.
    
- Strong **policy + identity integration** = critical for security.
    
- Popular in enterprises moving to **Zero Trust security model**.
    