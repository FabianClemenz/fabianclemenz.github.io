+++
title = "Server Hardening to CIS Level 1, Part 2: Kernel, Filesystems, Logging and Audit"
authors = ["Fabian Clemenz"]
description = "The second half of CIS Level 1 on Ubuntu: kernel modules, mount options, sysctl, AppArmor, banners, cron, logging, AIDE, file permissions - and how to prove it with an audit"
tags = ["Security", "Server", "Ubuntu", "CIS"]
categories = ["Infrastructure", "Security"]
series = ["server security 101"]
slug = "server-hardening-cis-level-1-system"
date = 2026-12-18T09:30:00+01:00
draft = false
+++
#### *or: Hardened is what you can prove*

If you just want the commands - scroll to the [TL;DR](#tldr) section at the end of the article.

[Part 1](/posts/server-hardening-cis-level-1-access/) locked the doors: personal accounts, key-only SSH with modern crypto, no root, a firewall. This part hardens what is behind them - the kernel, the filesystems, logging - and ends with the step that turns "I think it's hardened" into "here is the report".

Same disclaimer as before: Ubuntu Server 24.04 / 26.04 LTS on a cloud VM, CIS Ubuntu Linux 24.04 LTS Level 1 - Server, section numbers in brackets. Use drop-in files for everything, and keep a second session open.

## Unused kernel modules (CIS 1.1.1, 3.2)

Every filesystem driver and network protocol the kernel can load is attack surface. A cloud server never mounts an HFS+ disk or speaks SCTP, so it shouldn't be able to.

`/etc/modprobe.d/60-cis.conf`

```bash
# Filesystems we never mount
install cramfs /bin/false
install freevxfs /bin/false
install hfs /bin/false
install hfsplus /bin/false
install jffs2 /bin/false
install usb-storage /bin/false
# Rare network protocols
install dccp /bin/false
install tipc /bin/false
install rds /bin/false
install sctp /bin/false

blacklist cramfs
blacklist freevxfs
blacklist hfs
blacklist hfsplus
blacklist jffs2
blacklist usb-storage
blacklist dccp
blacklist tipc
blacklist rds
blacklist sctp
```

`install ... /bin/false` stops explicit loading, `blacklist` stops automatic loading - CIS checks both. Leave `squashfs` and `udf` alone: they are Level 2, and snap needs `squashfs`.

## Temporary filesystems (CIS 1.1.2)

`/tmp` and `/dev/shm` are writable for everyone, which makes them the classic place to drop and run a payload. Mount them with `nodev,nosuid,noexec`:

```bash
# /tmp as tmpfs
cp /usr/share/systemd/tmp.mount /etc/systemd/system/tmp.mount
sed -i 's/^Options=.*/Options=mode=1777,strictatime,nosuid,nodev,noexec,size=50%%/' /etc/systemd/system/tmp.mount
systemctl daemon-reload && systemctl enable --now tmp.mount

# /dev/shm
echo 'tmpfs /dev/shm tmpfs defaults,rw,nosuid,nodev,noexec,relatime 0 0' >> /etc/fstab
mount -o remount /dev/shm

findmnt /tmp /dev/shm
```

The `%%` is not a typo: in a systemd unit, `%` is a specifier, so a literal percent sign has to be doubled.

If an installer insists on running from `/tmp`, run it with `TMPDIR=/var/tmp` instead of dropping `noexec`. Separate partitions for `/var`, `/var/log` and `/home` are Level 2 - not worth it on a cloud VM.

## Process hardening and AppArmor (CIS 1.3, 1.5)

- **AppArmor** is on by default. `aa-status` should show it loaded, all profiles in *enforce* or *complain* mode, and no process that has a profile running unconfined.
- **Remove `apport`** (`apt purge -y apport`). Crash reports contain process memory, and process memory contains secrets.
- **No core dumps**: `/etc/security/limits.d/60-local.conf` with `* hard core 0`, plus `fs.suid_dumpable = 0` below.

## Network and kernel parameters (CIS 1.5, 3.3)

A web server is not a router. Most of these settings make sure the kernel doesn't act like one, and doesn't believe packets that claim it should.

`/etc/sysctl.d/60-cis.conf`

```bash
# Process hardening
kernel.randomize_va_space = 2
kernel.yama.ptrace_scope = 1
fs.suid_dumpable = 0

# Not a router
net.ipv4.ip_forward = 0              # Docker hosts: see deviations
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0

# Ignore redirects and source routes
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_source_route = 0
net.ipv6.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_ra = 0
net.ipv6.conf.default.accept_ra = 0

# Spoofing and flooding
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.tcp_syncookies = 1
```

```bash
sysctl --system
```

Then check that nothing overrides your values. ufw has its own sysctl file, and later files win:

```bash
grep -r ip_forward /etc/sysctl.d /usr/lib/sysctl.d /etc/ufw/sysctl.conf
```

**IPv6 router advertisements:** `accept_ra = 0` is fine on most cloud VMs, which get IPv6 by static config or DHCP. If your provider uses SLAAC, you lose IPv6 - check `ip -6 addr` after applying.

## Login banners (CIS 1.6)

The banner before login should say nothing about the OS or its version - that only helps an attacker pick an exploit.

```bash
echo 'Authorised access only. Activity is logged.' | tee /etc/issue /etc/issue.net
chmod 644 /etc/issue /etc/issue.net
chmod -x /etc/update-motd.d/*   # optional: silence the motd scripts that print versions
```

## Bootloader (CIS 1.4)

`chmod 600 /boot/grub/grub.cfg` (owner root). CIS also wants a GRUB password. On a cloud VM there is no physical console - only the provider's web console, which already requires a provider login. I skip it and document that (see deviations).

## Scheduled jobs (CIS 2.4)

Cron is a favourite way to persist after a break-in. Only root should be able to see the system crontabs, and only named users should be able to create their own:

```bash
chmod og-rwx /etc/crontab /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly /etc/cron.d
rm -f /etc/cron.deny /etc/at.deny
touch /etc/cron.allow /etc/at.allow && chmod 640 /etc/cron.allow /etc/at.allow
# list users allowed to use crontab, one per line (e.g. the app's service user)
```

An allow-list beats a deny-list: a new user can't use cron until someone adds them.

## Logging (CIS 6.1, 6.2)

- **journald**: `/etc/systemd/journald.conf.d/60-local.conf`

  ```ini
  [Journal]
  Storage=persistent
  Compress=yes
  SystemMaxUse=1G
  ```

  Then `systemctl restart systemd-journald`. Without `Storage=persistent`, logs may disappear on reboot - exactly when you want to read them.
- **One logging path.** journald, plus rsyslog if it is installed - CIS checks that the one you use is configured properly, not that you run both.
- **Ship logs off the server.** An attacker with root can delete local logs. Logs that already went to a central service (Graylog, Loki, Datadog, your provider's logging, ...) survive the compromise.
- **Permissions**: `find /var/log -type f -exec chmod g-wx,o-rwx {} +`.

Logs contain IP addresses and user names, so in the EU they are personal data. Security logging is a legitimate interest under the GDPR, but keep only what you need, and not forever.

## File integrity with AIDE (CIS 6.1)

AIDE takes a snapshot of system binaries and configs and reports every change. If someone replaces `/usr/bin/sudo`, you find out the next morning instead of never.

```bash
apt install -y aide aide-common
aideinit && mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
systemctl enable --now dailyaidecheck.timer
```

`aideinit` takes a while on the first run. After planned changes (updates, new packages), re-initialise the database, otherwise the daily report drowns in noise. If your monitoring tool has file integrity monitoring (Wazuh, Datadog Workload Protection, ...), it can replace AIDE with central alerting - document which one a server uses.

## File permissions and accounts (CIS 7)

A set of sanity checks. Each command after the `chmod`s should print nothing except where noted:

```bash
chmod 644 /etc/passwd /etc/group
chmod 640 /etc/shadow /etc/gshadow && chown root:shadow /etc/shadow /etc/gshadow

awk -F: '($3 == 0) {print $1}' /etc/passwd           # only "root" may have UID 0
awk -F: '($2 == "") {print $1}' /etc/shadow           # accounts with empty passwords
find / -xdev -type f -perm -0002 2>/dev/null           # world-writable files
find / -xdev \( -nouser -o -nogroup \) 2>/dev/null     # files without owner
```

## Verify and record

This is the step that matters most for anyone who asks. A server counts as hardened only with a **stored audit report**.

| Tool | Notes | Command |
| --- | --- | --- |
| **Ubuntu Security Guide (USG)** | Canonical's official CIS tooling. Needs Ubuntu Pro (free for personal use on up to 5 machines). Available for 24.04; on 26.04, check `usg list-profiles` for a CIS profile. USG can lag behind the newest benchmark version. | `pro enable usg && apt install -y usg && usg audit cis_level1_server` |
| **Lynis** | Open source, not CIS-specific, works on every release. | `apt install -y lynis && lynis audit system` |
| **Quick checks** | After every change. | `sshd -T`, `ss -tulpn`, `ufw status verbose`, `fail2ban-client status sshd`, `aa-status`, `sysctl net.ipv4.conf.all.accept_redirects` |

USG produces an HTML report under `/var/lib/usg/` with every control as pass or fail. `usg fix cis_level1_server` can also apply what is missing - convenient, but run it on a test server first and read what it changed. With Lynis, a reasonable target is a hardening index of 80 or more, no warnings, and every suggestion either applied or consciously rejected.

Store the report with the date, the tool, the score and the list of deviations. Repeat it regularly - for example twice a year - and after every major upgrade. The GDPR calls this "regularly testing, assessing and evaluating the effectiveness" of your measures (Art. 32(1)(d)) - and if you run servers for customers, their data processing agreement usually asks you to prove it.

## Accepted deviations

Nobody passes 100 % of CIS Level 1 on a real server, and that is fine - as long as every gap is a decision, not an accident. These are common ones on cloud servers, with what can compensate for them:

| CIS control | Deviation | Why | Compensation |
| --- | --- | --- | --- |
| 3.3 `ip_forward = 0` | `1` on Docker hosts | Docker networking needs forwarding and sets it itself | Provider firewall, ports bound to loopback, CIS Docker Benchmark |
| 5.1 `DisableForwarding yes` | `AllowTcpForwarding local` on jump hosts | Developers reach private databases via SSH tunnel | Only on named hosts, `ssh-users` only, `LogLevel VERBOSE` |
| 1.4 GRUB password | Not set | No physical console; the web console needs a provider login | Provider account with 2FA, as few people with access as possible |
| 4.2 Outbound default allow | Allowed | Package mirrors, monitoring and APIs change IPs | Egress allow-list for high-protection servers |
| 6.1 AIDE | Replaced by the monitoring tool's FIM | Same goal, central alerting | FIM rules active and alerting |
| Non-standard SSH port | Not a CIS control at all | Less noise from automated scans | Not a security boundary - keys only and fail2ban are |

## What's next: make it code

Doing all of this by hand on every server takes an hour and is easy to get slightly wrong. The obvious next step is to turn both parts into code: Terraform (or your provider's API) for the server and firewall, Ansible for everything else, and the audit as the last task of the playbook. Until then, a checklist and a stored report are already far more than most servers get.

## TL;DR

Keep a second SSH session open. Everything goes into drop-in files.

### Kernel and filesystems

1. `/etc/modprobe.d/60-cis.conf` → `install <module> /bin/false` + `blacklist <module>` for cramfs, freevxfs, hfs, hfsplus, jffs2, usb-storage, dccp, tipc, rds, sctp
2. `/tmp` as tmpfs and `/dev/shm` with `nosuid,nodev,noexec` → check with `findmnt /tmp /dev/shm`
3. `apt purge -y apport`, `* hard core 0` in `/etc/security/limits.d/60-local.conf`, `aa-status` → AppArmor loaded
4. `/etc/sysctl.d/60-cis.conf` → the parameters [above](#network-and-kernel-parameters-cis-15-33), then `sysctl --system`

### Banners, boot, cron

1. `echo 'Authorised access only. Activity is logged.' | tee /etc/issue /etc/issue.net`
2. `chmod 600 /boot/grub/grub.cfg`
3. `chmod og-rwx /etc/crontab /etc/cron.*`, remove `cron.deny`/`at.deny`, create `cron.allow`/`at.allow` (mode 640)

### Logging and integrity

1. `/etc/systemd/journald.conf.d/60-local.conf` → `Storage=persistent`, `Compress=yes`, `SystemMaxUse=1G`
2. Ship logs off the server
3. `apt install -y aide aide-common && aideinit` → move `aide.db.new` to `aide.db`, enable `dailyaidecheck.timer`
4. `chmod 640 /etc/shadow /etc/gshadow`, then run the checks for UID 0, empty passwords, world-writable and unowned files

### Audit

1. `usg audit cis_level1_server` (Ubuntu Pro) or `lynis audit system`
2. Store the report with date, tool, score and deviations
3. Repeat regularly and after major upgrades
