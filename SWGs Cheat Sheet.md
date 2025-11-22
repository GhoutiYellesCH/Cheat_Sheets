---
tags:
  - cheat-sheet
  - swg
  - proxy
  - networking
  - security
---
# 🛰️ Secure Web Gateway (SWG) Cheat Sheet

## 📌 SWG Basics

- **Definition:** A security solution that filters and monitors web traffic between users and the internet.  
- **Purpose:** Protects users from malware, enforces corporate policies, prevents data leaks.  
- **Layer:** Application layer (L7).  
- **Deployment:** On-premise appliance, cloud-hosted, or hybrid.  
- **Examples:** Zscaler, Cisco Umbrella, Forcepoint, Symantec, Netskope, Palo Alto Prisma.  

---

## ⚙️ Core Functions

- **URL Filtering** → Blocks access to malicious/inappropriate websites.  
- **Malware Detection** → Scans downloads and traffic for threats.  
- **SSL Inspection** → Decrypts and inspects HTTPS traffic.  
- **Data Loss Prevention (DLP)** → Monitors sensitive data leaving the org.  
- **CASB Integration** → Secures SaaS usage and shadow IT apps.  
- **Policy Enforcement** → Enforces acceptable use policies per user/group.  
- **Application Control** → Blocks or restricts risky web apps (e.g., torrents, unauthorized cloud storage).  

---

## 🔑 Key Features

- **Cloud-native protection** → Users protected anywhere (no backhauling).  
- **Identity-based rules** → Policies tied to users/groups via SAML/AD/SSO.  
- **Granular logging** → Detailed web activity logs for auditing.  
- **Threat Intelligence** → Uses global threat feeds to detect emerging risks.  
- **Sandboxing** → Suspicious files opened in isolated environments.  
- **Integration** → Works with CASB, ZTNA, SIEM, and EDR tools.  

---

## 📑 Typical SWG Workflow

1. User requests a website (HTTP/HTTPS).  
2. Traffic is redirected through SWG (proxy, agent, VPN tunnel).  
3. SWG evaluates request against **policies + threat feeds**.  
4. If allowed → traffic is forwarded; if denied → block page shown.  
5. Logging/alerting occurs for compliance and monitoring.  

---

## 🛠️ Traffic Forwarding Methods

- **Agent-based (e.g., Zscaler Client Connector, AnyConnect Umbrella)**.  
- **Proxy Auto-Config (PAC) Files**.  
- **GRE / IPsec tunnels** (from branch offices).  
- **VPN redirection** through SWG.  

---

## 🔍 Admin Portal Tips

- Create **policy groups** (execs, developers, guests).  
- Use **category-based filtering** (gambling, adult, social media).  
- Enable **SSL inspection** selectively to avoid breaking pinned apps.  
- Regularly review **logs and blocked activity**.  
- Integrate with **Active Directory/SSO** for user-based rules.  

---

## ⚠️ Common Issues

- **Certificate Errors** → If SSL inspection root CA isn’t installed.  
- **App Breakage** → Some SaaS apps fail with SSL decryption (certificate pinning).  
- **Latency** → Improper data center assignment can slow browsing.  
- **Shadow IT** → Users may bypass SWG if not properly enforced.  
- **Privacy Concerns** → Over-inspection of personal browsing may cause compliance issues.  

---

## 🧠 Key Notes

- SWG = **next-gen proxy with security intelligence**.  
- Essential for enterprises with **remote workers & cloud-first strategy**.  
- Best used alongside **ZTNA + CASB + DLP** for full coverage.  
- Focus on **visibility + control + compliance**.  
- Acts as a **core part of SASE (Secure Access Service Edge)** architecture.  
