# IT Security for Beginners: Practical Steps Without Deep Technical Knowledge

## Short Description

This guide provides practical, beginner-friendly security measures to protect your digital life and work environment. No advanced technical skills required—just simple best practices that defend against most common threats. Even if you fall victim to phishing, the recommended security layers make it difficult for attackers to compromise your accounts. All recommended tools are free or open-source.

## Table of Contents
- [Quick Start Checklist](#quick-start-checklist)
- [Password Management & Strong Passwords](#password-management--strong-passwords)
- [Two-Factor Authentication (2FA)](#two-factor-authentication-2fa)
- [Software Updates & Patch Management](#software-updates--patch-management)
- [Backup Strategies](#backup-strategies)
- [SSH Access: Only With Keys](#ssh-access-only-with-keys)
- [Long Passwords](#long-passwords)
- [User Rights & Limited Accounts](#user-rights--limited-accounts)
- [Open Only Necessary Ports](#open-only-necessary-ports)
- [Encrypt Linux Systems With LUKS](#encrypt-linux-systems-with-luks)
- [Remote Unlock With Dropbear](#remote-unlock-with-dropbear)
- [Access Services Only Via VPN](#access-services-only-via-vpn)
- [Restrict Direct Internet Access](#restrict-direct-internet-access)
- [License](#license)

---

## Quick Start Checklist
```bash
# Essential Steps For Fast Security Improvement
✔ Use strong, unique passwords (at least 16+ characters)
✔ Enable Two-Factor Authentication wherever possible
✔ Keep all software up-to-date
✔ Backup critical files regularly
✔ Limit user rights/disconnect admin when not needed
✔ Encrypt your system & restrict port access
✔ Use VPN for remote service access
✔ Never open more ports/services than necessary
✔ Always document installed services, created accounts, and instantiated certificates
```

---

## Password Management & Strong Passwords

### Why?
Weak or reused passwords are the most common entry point for attackers. Strong, unique passwords protect your accounts and data.

### How?
1. Use a password manager to create and store unique passwords for every service.
2. Avoid simple passwords and personal information (no birthdays or names).
3. Minimum length: 16 characters or more; longer is better.
4. Change default passwords immediately after installation.
5. Never share passwords over email or messengers.

### Warning Signs
- You receive password reset notifications you didn’t request.
- Accounts get locked or you see unfamiliar login activity.

### Recommended Tools
- Bitwarden (self-hosted instance)
- KeePassXC
- KeePass

---

## Two-Factor Authentication (2FA)

### Why?
2FA creates an extra layer of security beyond just passwords. Even if a password leaks, attackers still cannot enter without the second factor.

### How?
1. Activate 2FA on critical accounts: email, banking, cloud services.
2. Use authentication apps (like Authy, Aegis or Google Authenticator) instead of SMS if possible.
3. Store backup codes safely (in your password manager).
4. Never approve unexpected 2FA requests.

### Recommended Tools
- Authy
- Google Authenticator
- Microsoft Authenticator

---

## Software Updates & Patch Management

### Why?
Unpatched systems have known vulnerabilities that attackers can exploit easily.

### How?
1. Turn on automatic updates whenever possible (OS, browsers, apps).
2. Review update settings for every device and service.
3. Schedule routine manual updates for critical systems.
4. Remove unused software (less risk, less updating).

### Recommended Tools
- Unattended Upgrades (Linux)

#### Example (Windows)
```powershell
winget upgrade --all
```

---

## Backup Strategies

### Why?
Regular backups ensure you don’t lose important data after attacks, mistakes, or hardware failures.

### How?
1. Create backups of critical data at least weekly or montly depending on how often you change the data.
2. Use both local (USB hard drive) and cloud backup options.
3. Test restores regularly to ensure backups are functional.
4. Store backups in a secure, separate location.

### Recommended Tools
- rsync (Linux)

---

## SSH Access: Only With Keys

### Why?
Using only SSH keys for login (no passwords) to Linux systems drastically mitigates brute-force attack risks and credential theft.

### How?
1. Generate SSH key pairs for all system administrators/users.
2. Set long enryption passwords for the key.
2. Disable password authentication in `/etc/ssh/sshd_config` (`PasswordAuthentication no`).
3. Only allow SSH access via keys. Distribute keys securely.
4. Regularly recycle and audit SSH keys.

### Recommended Tools
- OpenSSH

#### Example
```bash
echo "TO-DO: commands for generating ssh keys"
```

```bash
# Disable password auth (on server):
echo 'PasswordAuthentication no' >> /etc/ssh/sshd_config
systemctl reload sshd
```

---

## Long Passwords

### Why?
The longer the password, the harder it is to crack by brute force.

### How?
1. Use passwords with 20+ characters for sensitive accounts (root, admin).
2. Prefer passphrases (a sentence or several random words).
3. Never reuse passwords.
4. Let your password manager generate long passwords.

---

## User Rights & Limited Accounts

### Why?
Limiting user rights minimizes impact if an account is compromised, enforcing "least privilege".

### How?
1. Create user accounts only for specific needs/functions.
2. Assign minimum possible rights (no unnecessary admin permissions).
3. Remove unused users promptly.
4. Audit user permissions regularly.

---

## Open Only Necessary Ports

### Why?
Each open port is a potential gateway for attackers. Restricting ports reduces the surface for attacks.

### How?
1. Identify services you need (web, SSH, VPN, etc).
2. Use firewalls (iptables, ufw, Windows Firewall) to only allow those ports.
3. Block/close all other ports.
4. Periodically scan your machine for open ports (`nmap`).

### Recommended Tools
- ufw (Linux)
- Windows Defender Firewall

#### Example
```bash
# Only allow SSH
ufw allow 22/tcp
ufw deny 1:21/tcp
ufw deny 23:65535/tcp
ufw enable
```

---

## Encrypt Linux Systems With LUKS

### Why?
Full disk encryption protects data if your device is lost, stolen, or physically compromised.

### How?
1. Use LUKS when installing Linux or encrypting disks.
2. Choose a passphrase of 20+ random characters.
3. Store recovery keys securely (usb hard drive, password manager).
4. Test unlocking before storing critical data.

### Recommended Tools
- cryptsetup (LUKS)

#### Example
```bash
# Encrypt new disk
dd if=/dev/urandom of=/dev/sdx bs=1M
cryptsetup luksFormat /dev/sdx
```

---

## Remote Unlock With Dropbear

### Why?
Unlock encrypted Linux servers remotely at boot via SSH, without physical presence.

### How?
1. Install Dropbear initramfs for remote SSH access early in boot.
2. Add your SSH public key for secure login.
3. Restrict access to trusted IPs/networks.

### Recommended Tools
- dropbear-initramfs (Debian/Ubuntu)

---

## Access Services Only Via VPN

### Why?
VPN restricts unauthorized users and encrypts traffic between trusted endpoints and your internal services.

### How?
1. Set up a VPN server (WireGuard, OpenVPN).
2. Configure services to only accept VPN IPs.
3. Disable public access to sensitive services.
4. Regularly review VPN user roles.

### Recommended Tools
- WireGuard
- OpenVPN

---

## Restrict Direct Internet Access

### Why?
Only expose services to the internet if absolutely necessary; every instance increases risk.

### How?
1. Map which services need external access, keep it minimal.
2. Place non-public services behind firewalls/VPNs.
3. Use IP allowlists for permitted connections.
4. Routinely audit externally exposed endpoints.

---

## License

This repository is released under the MIT License.