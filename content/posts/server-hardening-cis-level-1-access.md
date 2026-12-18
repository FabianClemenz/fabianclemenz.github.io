+++
title = "Server Hardening to CIS Level 1, Part 1: Accounts, SSH and Firewall"
authors = ["Fabian Clemenz"]
description = "How to take an Ubuntu server from the basics to the CIS Level 1 benchmark: personal accounts, sudo, password policy, strict SSH, locking root, ufw, Docker and fail2ban"
tags = ["Security", "Server", "Ubuntu", "CIS"]
categories = ["Infrastructure", "Security"]
series = ["server security 101"]
slug = "server-hardening-cis-level-1-access"
date = 2026-12-18T09:00:00+01:00
draft = false
+++
#### *or: Who gets in, and through which door*

If you just want the commands - scroll to the [TL;DR](#tldr) section at the end of the article.

In [Basic Server Security](/posts/basic-server-security/) I showed the steps we take on every server before installing anything. They are a good start, but "a good start" is hard to argue about. Is a server secure enough? Compared to what?

The answer most auditors, customers and security teams accept is the **CIS Benchmark**. The Center for Internet Security publishes a hardening guide per operating system, with hundreds of numbered controls in two profiles:

- **Level 1** - settings that every server should have and that rarely break anything.
- **Level 2** - defence in depth for high-security environments, with a real chance of breaking things.

This series takes an Ubuntu server to **CIS Ubuntu Linux 24.04 LTS, Level 1 - Server**. This first part covers who can log in and how: accounts, sudo, SSH, root and the firewall. [Part 2](/posts/server-hardening-cis-level-1-system/) covers the system underneath: kernel, filesystems, logging, file integrity and how to prove all of it with an audit.

**Disclaimer**: Written for Ubuntu Server 24.04 and 26.04 LTS on a cloud VM (DigitalOcean, Hetzner, AWS - the steps are the same). CIS published a 26.04 benchmark (v1.0.0) in October 2026, but most tooling still targets 24.04 (v2.0.0), and the controls carry over almost one-to-one. The section numbers in brackets refer to the 24.04 benchmark.

## Why bother?

Besides "it's a good idea": in the EU, the GDPR (Art. 32) requires "appropriate technical measures, taking into account the state of the art", and NIS2 asks for the same in risk-management terms. No law names a specific benchmark, but CIS is one of the most common ways to show what "state of the art" means for a server. If a customer asks how your servers are hardened, "CIS Level 1, here is the audit report" is a short conversation.

## Ground rules

Before touching anything:

- **Never lock yourself out.** Keep a second SSH session open while you change SSH, PAM, sudo or the firewall. Test a *new* login before closing the old one. Know where your provider's web console is - that is your emergency exit.
- **Drop-in files, not edits.** Put your settings into files you own (`/etc/ssh/sshd_config.d/10-hardening.conf`, `/etc/sysctl.d/60-cis.conf`, ...). Package updates never overwrite them, and a single `ls` shows what you changed.
- **Least privilege.** As many rights as needed, as few as possible - for people, service users and tokens.
- **Document deviations.** You will skip some controls on purpose. Write down which, why, and what compensates for them.

## What changed since the basic guide

A few things in the first article were not good enough, and CIS made them visible:

| Basic guide | Now | Why |
| --- | --- | --- |
| Edit `/lib/systemd/system/ssh.socket` for the port | Set `Port` in `sshd_config.d` only | Files under `/lib` belong to the package. The next `openssh-server` update resets the port to 22 |
| One `sudoers.d` line per user | Keep Ubuntu's `%sudo` group rule | Per-user lines are easy to forget when someone leaves |
| Edit `/etc/passwd` by hand to disable the root shell | `usermod -s /usr/sbin/nologin root` | Hand-editing `/etc/passwd` is one typo away from a broken system |
| `adduser --force-badname` | `adduser --allow-bad-names` | `--force-badname` is the old, deprecated spelling |
| ufw only | ufw **and** the provider's firewall | Docker bypasses ufw (see below) |

## Create the server

- **Region** close to your users and, for personal data, inside the EU.
- **Authentication: SSH key**, never a password. The key is only needed for the first login as `root`.
- **Private network (VPC)**: databases and caches talk only over the private network, never over a public IP.
- **Provider firewall** (DigitalOcean Cloud Firewall, Hetzner Firewall, AWS Security Group): inbound only the SSH port - from known IPs if you can - and 80/443 if the server serves the web directly. Everything else is denied. Attach it by tag so new servers get it automatically.
- **Hostname** that says what the server is - project, role and environment - so nobody runs a command on the wrong one.

## Base setup

### Patch first

```bash
apt update && apt full-upgrade -y && apt autoremove -y
[ -f /var/run/reboot-required ] && reboot
```

### Automatic security updates

`unattended-upgrades` ships with Ubuntu Server. Make sure it runs, and let it reboot in a fixed window - a kernel patch is useless until the new kernel runs (CIS 1.2).

```bash
apt install -y unattended-upgrades apt-listchanges
dpkg-reconfigure -plow unattended-upgrades   # answer: Yes
```

`/etc/apt/apt.conf.d/52unattended-local`

```bash
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "<HH:MM>";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
```

A single-instance service will be down for a minute in that window now and then. Pick a time with little traffic. Test with `unattended-upgrade --dry-run --debug`.

### Time

Ubuntu's `systemd-timesyncd` is on by default. CIS only asks that exactly one time sync daemon runs (CIS 2.3) - don't add `chrony` or `ntp` on top.

### Remove what you don't need

A server runs only what its role needs (CIS 2.1, 2.2):

```bash
apt purge -y telnet ftp tnftp rsh-client talk nis ldap-utils rpcbind avahi-daemon cups
systemctl list-unit-files --state=enabled --type=service   # what runs, and why?
ss -tulpn                                                  # what listens on which port?
```

Packages that aren't installed are simply skipped. The two review commands are the interesting part: every line should have an answer to "why is this here?".

## Accounts

### A personal account for every person

No shared accounts, and only for people who need a shell on *this* server. The new part compared to the basic guide is the `ssh-users` group: only its members may log in via SSH, which we enforce in the SSH config below.

```bash
groupadd --system ssh-users                      # once per server
adduser --allow-bad-names <user>     # needed if the name contains a dot; sets the sudo password
usermod -aG sudo,ssh-users <user>

install -d -m 700 -o <user> -g <user> /home/<user>/.ssh
install -m 600 -o <user> -g <user> /dev/null /home/<user>/.ssh/authorized_keys
# paste the person's public key(s) into authorized_keys - one line per device
```

`install` creates the directory and file with the right owner and permissions in one go, so there is no need to `su` into the account.

Login is **key-only**. The password only protects `sudo`, but it still has to be strong and unique per server - store it in your password manager.

### Service accounts

One account per purpose (deployment, backups, ...). Never in `sudo`, no password (`adduser --disabled-password`), shell `/usr/sbin/nologin` unless it has to log in.

A CI/CD deploy user is the usual exception: it logs in via SSH, so it goes into `ssh-users` with its own key that lives only in the CI secret store. It gets exactly the commands it needs via sudoers, never `ALL`:

```bash
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp
```

### sudo (CIS 5.2)

Members of `sudo` may run everything **with their password** - that is Ubuntu's default `%sudo ALL=(ALL:ALL) ALL`. Keep it and don't add per-user lines. Add the CIS defaults, always via `visudo`, which refuses to save a broken file:

```bash
visudo -f /etc/sudoers.d/10-hardening
```

```bash
Defaults use_pty
Defaults logfile="/var/log/sudo.log"
Defaults timestamp_timeout=15
```

- `use_pty` runs commands in a pseudo terminal, so a background process can't hijack your terminal after sudo returns.
- `logfile` writes a separate sudo log - who ran what, when.
- No `NOPASSWD` for people, no `!authenticate` (CIS 5.2.4, 5.2.5).

If you followed the basic guide, delete `/etc/sudoers.d/10-default-user-config` - the group rule covers it.

### Password policy and lockout (CIS 5.3, 5.4)

The password only protects sudo here, but CIS Level 1 still asks for a policy - and a stolen SSH key plus a weak sudo password is root.

```bash
apt install -y libpam-pwquality
```

`/etc/security/pwquality.conf.d/50-local.conf`

```bash
minlen = 14
minclass = 4
maxrepeat = 3
dictcheck = 1
enforce_for_root
```

Lockout after failed attempts: `/etc/security/faillock.conf` with `deny = 5` and `unlock_time = 900`. Password history: `pam_pwhistory` with `remember = 24`.

The catch: Ubuntu ships no `pam-auth-update` profiles for `pam_faillock` and `pam_pwhistory`. CIS (5.3.2.2 - 5.3.2.4) gives the exact profiles to create under `/usr/share/pam-configs/` and enable with `pam-auth-update --enable ...`. With Ubuntu Pro, `usg fix` (see Part 2) applies them for you. **Never edit `/etc/pam.d/common-*` by hand** - `pam-auth-update` overwrites them, and a broken PAM stack means nobody can sudo. Keep that second session open.

Password aging and defaults in `/etc/login.defs`:

```bash
PASS_MAX_DAYS 365
PASS_MIN_DAYS 1
PASS_WARN_AGE 7
UMASK 027
```

`login.defs` only applies to new accounts. For existing ones: `chage --maxdays 365 --mindays 1 --warndays 7 <user>`. Inactive accounts lock after 45 days: `useradd -D -f 45`.

Finally, idle shells close after 15 minutes - `/etc/profile.d/99-tmout.sh`:

```bash
readonly TMOUT=900
export TMOUT
```

## SSH (CIS 5.1)

The basic guide set four options. CIS wants about thirty. All of them go into one drop-in file.

One thing to know first: **for `sshd`, the first value it reads wins**. Files in `sshd_config.d/` are read in alphabetical order, before the rest of `sshd_config`. So `10-hardening.conf` beats the `50-cloud-init.conf` that cloud images often bring - and that one may contain `PasswordAuthentication yes`.

`/etc/ssh/sshd_config.d/10-hardening.conf`

```bash
Port <SSH Port>

# Who may log in, and how
PermitRootLogin no
AllowGroups ssh-users
AuthenticationMethods publickey
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
HostbasedAuthentication no
IgnoreRhosts yes
GSSAPIAuthentication no
PermitUserEnvironment no
UsePAM yes

# Limits
MaxAuthTries 3
MaxSessions 10
MaxStartups 10:30:60
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 3

# No forwarding
DisableForwarding yes
X11Forwarding no

# Crypto: no weak algorithms
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512
Ciphers aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com

# Logging and banner
LogLevel VERBOSE
Banner /etc/issue.net
DebianBanner no
```

The interesting lines:

- `AllowGroups ssh-users` - a user who exists but isn't in the group can't log in, even with a valid key. Accounts created by a package or by mistake stay locked out.
- `AuthenticationMethods publickey` - keys only, no matter what PAM or cloud-init say.
- `DisableForwarding yes` - no TCP, agent or X11 forwarding. A compromised account can't turn the server into a tunnel into your private network. If you *need* tunnels (e.g. to reach a private database), allow them only on a dedicated jump host and document it.
- `LogLevel VERBOSE` - logs the fingerprint of the key used for each login, so you know *which* key logged in, not only which user.
- `mlkem768x25519-sha256` is the post-quantum hybrid key exchange. It protects today's sessions against "record now, decrypt later". It needs OpenSSH 9.9 or newer - Ubuntu 26.04 ships 10.2, where it is already the default. **Ubuntu 24.04 ships OpenSSH 9.6: remove it from the list there**, otherwise `sshd -t` fails.

### Apply it safely

```bash
sshd -t                                   # syntax check - must print nothing
sshd -T | grep -Ei 'port|passwordauth|permitroot|allowgroups|kexalg'   # effective values
systemctl daemon-reload                   # regenerates ssh.socket from the Port setting
systemctl restart ssh.socket ssh.service
ss -tlnp | grep <SSH Port>
```

Since Ubuntu 24.04, a systemd generator reads `Port` from the SSH config and builds the socket from it. That is why editing `/lib/systemd/system/ssh.socket` is no longer needed - and why it was a bad idea in the first place. If you did it on an older server, set the port in `sshd_config.d`, then restore the original file with `apt install --reinstall openssh-server`.

Now log in from a **new** terminal: `ssh -p <SSH Port> <user>@<host>`. Only close the root session once that works.

Permissions (CIS 5.1.1 - 5.1.3):

```bash
chmod 600 /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf
chmod 600 /etc/ssh/ssh_host_*_key        # private host keys
chmod 644 /etc/ssh/ssh_host_*_key.pub    # public host keys
```

## Lock root

```bash
passwd -l root                       # no password login
usermod -s /usr/sbin/nologin root    # no root shell
groupadd sugroup                     # stays empty
```

Then add this line to `/etc/pam.d/su`:

```bash
auth required pam_wheel.so use_uid group=sugroup
```

- `PermitRootLogin no` is already set. Remove root's `~/.ssh/authorized_keys` once your personal login works.
- With `pam_wheel` and an empty `sugroup`, *nobody* can use `su` (CIS 5.2.7). Admins use `sudo`, which is logged per person - that is the whole point of personal accounts.
- `sudo -i` no longer gives you a root shell, because root's shell is `nologin`. Use `sudo <command>`, or `sudo -s` if you really need a shell.
- Emergency access: your provider's recovery console.

## Firewall

### ufw (CIS 4.2)

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow <SSH Port>/tcp comment 'ssh'   # FIRST - otherwise you lock yourself out
ufw allow 80,443/tcp comment 'web'       # only if this server serves HTTP directly
ufw logging on
ufw enable
ufw status verbose
```

ufw already allows loopback traffic and drops spoofed `127.0.0.0/8` packets (CIS 4.2.4). Outbound stays open by default here - restricting it is possible, but package mirrors and APIs change their IPs often. Do it where the data is sensitive enough to justify the maintenance.

### Docker bypasses ufw

This one surprises almost everyone. A port published with `docker run -p 8080:8080` is **reachable from the internet even if ufw denies it**. Docker writes its own iptables rules, and they are evaluated before ufw's ([Docker docs](https://docs.docker.com/engine/network/packet-filtering-firewalls/)).

The old advice "with Docker you don't need to open ports in ufw" describes exactly this problem. What to do instead:

- Publish only the reverse proxy (80/443).
- Bind everything else to loopback: `-p 127.0.0.1:5432:5432`, or use internal Docker networks only.
- Always have the **provider firewall** in front of the server. It sits outside the VM, so Docker can't touch it.

### fail2ban

CIS doesn't require it, but it costs nothing and keeps the logs readable. The jail must watch **your** SSH port, not 22 - the most common fail2ban mistake after changing the port.

```bash
apt install -y fail2ban python3-systemd
```

`/etc/fail2ban/jail.d/10-local.local`

```ini
[DEFAULT]
bantime   = 1h
findtime  = 10m
maxretry  = 5
backend   = systemd
banaction = ufw

[sshd]
enabled = true
port    = <SSH Port>
```

```bash
systemctl enable --now fail2ban
fail2ban-client status sshd
```

## Conclusion

After this part, only named people get in, only with a key, only through one port, with modern crypto - and everything they do with sudo is logged under their name. The server still runs with a default kernel and filesystem configuration, though. That is [Part 2](/posts/server-hardening-cis-level-1-system/), together with the audit that proves the whole thing.

## TL;DR

Keep a second SSH session open for all of this.

### Base setup

1. `apt update && apt full-upgrade -y && apt autoremove -y` → patch
2. `apt install -y unattended-upgrades && dpkg-reconfigure -plow unattended-upgrades` → automatic security updates, plus a reboot window in `/etc/apt/apt.conf.d/52unattended-local`
3. `apt purge -y telnet ftp rsh-client talk nis rpcbind avahi-daemon cups` → remove what you don't need
4. `ss -tulpn` → review what listens

### Accounts

1. `groupadd --system ssh-users` → once per server
2. `adduser --allow-bad-names <user> && usermod -aG sudo,ssh-users <user>` → personal account
3. `install -d -m 700 -o <user> -g <user> /home/<user>/.ssh` → `.ssh` directory, then add the public key to `authorized_keys` (mode 600)
4. `visudo -f /etc/sudoers.d/10-hardening` → `Defaults use_pty`, `Defaults logfile="/var/log/sudo.log"`, `Defaults timestamp_timeout=15`
5. `apt install -y libpam-pwquality` → `minlen = 14`, `minclass = 4` in `/etc/security/pwquality.conf.d/50-local.conf`
6. `/etc/login.defs` → `PASS_MAX_DAYS 365`, `PASS_MIN_DAYS 1`, `UMASK 027`; `useradd -D -f 45`
7. `/etc/profile.d/99-tmout.sh` → `readonly TMOUT=900; export TMOUT`

### SSH

1. `/etc/ssh/sshd_config.d/10-hardening.conf` → the config [above](#ssh-cis-51)
2. `sshd -t` → must print nothing
3. `systemctl daemon-reload && systemctl restart ssh.socket ssh.service` → apply
4. `ssh -p <SSH Port> <user>@<host>` → test from a **new** terminal

### Root

1. `passwd -l root && usermod -s /usr/sbin/nologin root` → lock root
2. `groupadd sugroup` and `auth required pam_wheel.so use_uid group=sugroup` in `/etc/pam.d/su` → nobody can `su`

### Firewall

1. `ufw default deny incoming && ufw default allow outgoing`
2. `ufw allow <SSH Port>/tcp` → **before** enabling
3. `ufw enable`
4. Docker: publish only 80/443, bind the rest to `127.0.0.1`, and use the provider firewall
5. `apt install -y fail2ban python3-systemd` → jail on **your** SSH port with `banaction = ufw`
