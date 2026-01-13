# Manual Hostinger VPS Setup & Hardening

## Overview
If you prefer full control without a PaaS layer like Dokploy or Coolify, a manual setup is the way to go. This guide covers the essential first steps for a fresh Hostinger VPS.

## 1. Initial Access
1. **Login**: Use the terminal or PowerShell.
   ```bash
   ssh root@<your_vps_ip>
   ```
   *Note: Hostinger provides the initial root password in the hPanel dashboard.*

## 2. Security Hardening (Crucial)
### Update System
```bash
apt update && apt upgrade -y
```

### Create a New User
Avoid running as root.
```bash
adduser <username>
usermod -aG sudo <username>
```

### SSH Key Authentication
1. **Local Machine**: Generate a key if you haven't.
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```
2. **Copy to VPS**:
   ```bash
   ssh-copy-id <username>@<your_vps_ip>
   ```
3. **Disable Root Login**:
   Edit `/etc/ssh/sshd_config`:
   ```text
   PermitRootLogin no
   PasswordAuthentication no
   ```
   Restart SSH: `sudo systemctl restart ssh`

### Firewall (UFW)
Enable the firewall and allow only necessary ports.
```bash
ufw allow OpenSSH
ufw allow 80/tcp  # HTTP
ufw allow 443/tcp # HTTPS
ufw enable
```

## 3. Web Server Setup (Nginx)
```bash
sudo apt install nginx
sudo systemctl status nginx
```

## 4. Database (MySQL/MariaDB)
```bash
sudo apt install mariadb-server
sudo mysql_secure_installation
```
