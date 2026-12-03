> Ref:
> https://oneuptime.com/blog/post/2026-03-02-how-to-harden-ubuntu-server-a-complete-security-checklist/view
> https://cubepath.com/docs/server-setup/initial-security-configuration-on-ubuntu-debian
>

```
Check server info
Check current loggedin user: whoami
View system details: hostnamectl
Check exact ubuntu version: lsb_release -a
Check current linux kernel version: uname -r

Check netwrok interfaces: ip a
Check server current ip address: hostaname -I

Verify ssh server: sudo systemctl status ssh
Verify ssh is listening on network: ss -tunpl | grep ssh(or custom port)

Linux stores user account info in:
cat /etc/passwd


sudo usermod -aG sudo username
groups username

```

Step 1 upadtes:

```bash
# Apply all pending updates

sudo apt-get update && sudo apt-get upgrade -y

# Install unattended-upgrades for automatic security updates
sudo apt-get install -y unattended-upgrades

# Configure automatic security updates
sudo dpkg-reconfigure --priority=low unattended-upgrades

# Verify configuration
cat /etc/apt/apt.conf.d/20auto-upgrades
# Should show:
# APT::Periodic::Update-Package-Lists "1";
# APT::Periodic::Unattended-Upgrade "1";

# Test the configuration
sudo unattended-upgrade --dry-run --debug
```

Step 2 ssh:

```bash
# Edit the SSH daemon configuration
sudo nano /etc/ssh/sshd_config
```

```txt
# /etc/ssh/sshd_config hardening settings

# Disable root login - always use a regular user with sudo
PermitRootLogin no

# Disable password authentication - use SSH keys only
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no

# Modern OpenSSH supports SSH protocol 2 only

# Change default port to reduce automated scan noise
# Port 2222  # uncomment if changing port

# Limit authentication attempts
MaxAuthTries 3
MaxSessions 3

# Disable X11 forwarding if not needed
X11Forwarding no

# Disable .rhosts and hosts.equiv
IgnoreRhosts yes
HostbasedAuthentication no

# Restrict user logins (whitelist specific users)
AllowUsers youruser admin

# Timeout inactive sessions after 5 minutes
ClientAliveInterval 300
ClientAliveCountMax 2

# Disable unused authentication methods
KerberosAuthentication no
GSSAPIAuthentication no

# Use strong ciphers and MACs
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org,diffie-hellman-group16-sha512
```

```bash
# Test the configuration before restarting
sudo sshd -t

# Restart SSH
sudo systemctl restart ssh
```

Step 3 firewall:

```bash
# Install UFW if not present
sudo apt-get install -y ufw

# Set default policies (deny all incoming, allow all outgoing)
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (use your custom port if you changed it)
sudo ufw allow 22/tcp    # or: sudo ufw allow 2222/tcp

# Allow only specific services you actually run
sudo ufw allow 80/tcp    # HTTP
sudo ufw allow 443/tcp   # HTTPS

# Enable the firewall
sudo ufw enable

# Verify rules
sudo ufw status verbose
```

Step 4 fail2ban:

```bash
sudo apt-get install -y fail2ban

# Create a local jail configuration (don't edit jail.conf directly)
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

jail.local
```txt
[DEFAULT]
# Ban for 1 hour
bantime = 3600

# 10-minute window
findtime = 600

# 5 failures = ban
maxretry = 5

# Email notifications (configure if you have SMTP)
destemail = admin@example.com
sendername = Fail2Ban

[sshd]
enabled = true
# Use 2222 here if you changed SSH to Port 2222
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
```

```bash
# Enable and start fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# Check status
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Step 5 user and permission management

```
# Disable unused system accounts
# List accounts with login shells
grep -vE '(false|nologin)$' /etc/passwd

# Lock accounts that shouldn't have login access
sudo usermod -L daemon
sudo usermod -L bin
sudo usermod -L sys

# Remove unused sudo permissions
sudo visudo  # review /etc/sudoers

# Check who is in the sudo group
getent group sudo

# Ensure no world-writable files in critical directories
sudo find /etc -xdev -type f -perm -0002 -print

# Check for files with no owner
sudo find / \( -path /proc -o -path /sys -o -path /run -o -path /dev \) -prune -o \( -nouser -o -nogroup \) -print 2>/dev/null

# Restrict su to sudo group
sudo dpkg-statoverride --update --add root sudo 4750 /bin/su
```

Step 6 Kernel Hardening via sysctl:

```# Create a custom sysctl configuration
sudo tee /etc/sysctl.d/99-hardening.conf << 'EOF'
# IP Spoofing protection
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Ignore ICMP broadcasts (Smurf attack prevention)
net.ipv4.icmp_echo_ignore_broadcasts = 1

# Disable source routing
net.ipv4.conf.all.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0

# Disable ICMP redirect acceptance
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0

# Disable sending ICMP redirects
net.ipv4.conf.all.send_redirects = 0

# Enable SYN flood protection
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 2048
net.ipv4.tcp_synack_retries = 2
net.ipv4.tcp_syn_retries = 5

# Disable IP forwarding (enable only if this server routes traffic)
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0

# Log suspicious packets
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1

# Protect against TIME-WAIT assassination
net.ipv4.tcp_rfc1337 = 1

# Disable IPv6 if not used
# net.ipv6.conf.all.disable_ipv6 = 1

# Prevent ptrace on processes not spawned by the tracer
kernel.yama.ptrace_scope = 1

# Restrict dmesg access to root
kernel.dmesg_restrict = 1

# Restrict /proc/sysrq-trigger
kernel.sysrq = 0

# Randomize virtual address space (ASLR)
kernel.randomize_va_space = 2
EOF

# Apply the settings
sudo sysctl -p /etc/sysctl.d/99-hardening.conf
```

