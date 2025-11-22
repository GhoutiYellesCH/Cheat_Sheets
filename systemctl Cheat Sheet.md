---
tags:
  - cheat-sheet
  - linux
  - systemd
  - basics
---
# 🛰️ systemctl Cheat Sheet

## 📌 systemctl Basics

- **Command:** `systemctl`  
- **Purpose:** Control and manage `systemd` services, sockets, targets, and system state.  
- **Available on:** Linux systems using `systemd` (e.g., Arch, Ubuntu, Fedora, Debian).  
- **Replaces:** Older commands like `service`, `chkconfig`.  

---

## ⚙️ Service Management

```bash
# Start a service immediately
systemctl start <service>

# Stop a service
systemctl stop <service>

# Restart a service
systemctl restart <service>

# Reload configuration without restarting
systemctl reload <service>

# Show status of a service
systemctl status <service>
````

---

## 🚦 Enable & Disable Services

```bash
# Enable service at boot
systemctl enable <service>

# Disable service at boot
systemctl disable <service>

# Enable and start immediately
systemctl enable --now <service>

# Disable and stop immediately
systemctl disable --now <service>
```

---

## 🔍 Querying

```bash
# List all loaded services
systemctl list-units --type=service

# List all enabled services
systemctl list-unit-files --state=enabled

# Check if a service is enabled
systemctl is-enabled <service>

# Check if a service is active (running)
systemctl is-active <service>

# Show service dependencies
systemctl list-dependencies <service>
```

---

## 🧩 System Targets (Runlevels)

```bash
# Show default target (runlevel)
systemctl get-default

# Set default target
systemctl set-default <target>

# Change to a different target
systemctl isolate <target>
```

- **Common Targets:**
    
    - `graphical.target` → Multi-user + GUI
        
    - `multi-user.target` → Multi-user, no GUI (like runlevel 3)
        
    - `rescue.target` → Single-user (like runlevel 1)
        
    - `emergency.target` → Minimal shell, emergency mode
        

---

## ⚙️ System Management

```bash
# Reboot system
systemctl reboot

# Power off system
systemctl poweroff

# Suspend system
systemctl suspend

# Hibernate system
systemctl hibernate

# Hybrid sleep (suspend + hibernate)
systemctl hybrid-sleep
```

---

## 🛠️ Unit Files

```bash
# Show location of a service unit file
systemctl show -p FragmentPath <service>

# Edit service unit (persistent override)
systemctl edit <service>

# Reload systemd manager configuration
systemctl daemon-reload
```

---

## 🧠 Key Notes

- **Unit types:** `service`, `socket`, `target`, `timer`, `mount`, etc.
    
- `systemctl daemon-reexec` → Restart systemd itself without rebooting.
    
- Use `journalctl -u <service>` to view logs for a service.
    
- Services end with `.service` but you can omit it when running commands.
