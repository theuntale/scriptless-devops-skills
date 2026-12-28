---
name: os-hardening
description: "Harden a Linux or Windows machine you own: patching, listening services, SSH, local admin, firewall, disk encryption, audit logs, with read-only checks first and a rollback for each change. Use when setting up or reviewing a server, NAS, build runner or workstation baseline. Not for network design, containers or Kubernetes, or Active Directory."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# OS hardening

Checked: 2026-12. Linux commands assume systemd and OpenSSH (service is `ssh` on Debian/Ubuntu, `sshd` elsewhere); Windows commands assume PowerShell 5.1+ on a supported Windows 11 or Server release (Windows 10 reached end of support on 2025-10-14; check Microsoft's lifecycle page for any extended-update path). BitLocker cmdlets need an edition with BitLocker; Home editions have device encryption only. Exact command and cmdlet syntax below follows common vendor documentation but was not re-fetched in this pass: `unverified`, read `man` pages and Microsoft Learn before running. Use the vendor's current hardening benchmark (CIS Benchmarks, Microsoft security baselines, distribution guides) as the full checklist; this skill is the order and the gates.

## Purpose and boundaries
Reduce attack surface and make compromise visible, without locking yourself out. Own machines, with authorization. Not a compliance audit.

Risk labels: R0 read-only, R1 reversible locally, R2 reversible with effort, R3 irreversible or external; R2 needs a plan, a rollback and the human's yes on shared or production systems, R3 the human's yes first, every time. Steps marked R2 or R3 are mutating.

## Inputs to ask for
OS and version, role (server, runner, workstation), how you log in (console, SSH, RDP), whether it is remote-only, backup and snapshot state, who else uses it.

## Steps
1. **Read-only baseline (R0).** Linux: `cat /etc/os-release`, `ss -tulpn` (what listens), `systemctl list-unit-files --state=enabled`, `sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'`, `getent group sudo wheel`, `lsblk -f`. Windows: `Get-ComputerInfo | Select OsName,OsVersion`, `Get-NetTCPConnection -State Listen`, `Get-LocalGroupMember Administrators`, `Get-NetFirewallProfile`, `Get-BitLockerVolume`, `Get-MpComputerStatus`. Add Linux `sudo ufw status verbose` (or `firewall-cmd --list-all`), `sudo auditctl -s`, `cryptsetup status <name>`, and the package manager's pending-updates list. Save the output as the "before". **Stop rule:** unknown listeners, accounts, scheduled tasks or persistence mean possible compromise: stop hardening and go to security-incident-response.
2. **Make sure you can undo and get back in.** Fresh backup or snapshot; a second open session or console access before touching SSH, firewall or RDP. Schedule a change window.
3. **Patching.** Turn on automatic security updates (Linux: the distribution's unattended-upgrade mechanism; Windows: Windows Update with active hours). Reboot policy decided. Mark: mutating, R2.
4. **Remove exposure.** For each listener from step 1 decide: needed, bind to localhost, or disable the service. Remove unused packages, accounts and shares. Mutating, one service at a time.
5. **Accounts.** Personal accounts, no shared logins; admin only for named people; no routine work as root or Administrator; disable or remove stale accounts; strong unique passwords in a manager. Windows: a standard user for daily work; Linux: sudo with logging, root login disabled.
6. **SSH (Linux).** First prove that a key login works in a new session for every account that needs access; do not disable passwords before that. Then keys only: `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitRootLogin no`, limit users with `AllowUsers` or groups. Check `/etc/ssh/sshd_config.d/*.conf`: drop-ins can override your edit (first value wins). Validate before reload: `sudo sshd -t`, then reload the service and test a NEW session before closing the old one, then confirm the effective values with `sudo sshd -T`. Never expose SSH on the open internet if a VPN or bastion is possible; if you must, add rate limiting and alerts.
7. **Firewall, default deny inbound.** Allow only the listeners you decided to keep, scoped to source networks (Linux: ufw, nftables or firewalld; Windows Defender Firewall, all profiles on). Allow SSH or RDP from your address before enabling the firewall. ufw has no auto-revert: keep console access or a second session, or schedule a manual disable via the host's own scheduler.
8. **Disk encryption.** Laptops and anything portable: BitLocker (Windows) or LUKS (Linux) on, recovery key stored offline or in the manager, not on the same disk. Servers in locked rooms: decide and record.
9. **Logging.** Keep authentication, sudo and service logs with sane retention and forward them off-host where possible; Windows: audit logon, account management, process creation as the benchmark lists; Linux: enable auditd with a baseline ruleset if you need file or exec audit. Sync time (NTP).
10. **Endpoint protection.** Windows: Defender on, tamper protection on. Linux: decide on an anti-malware or integrity tool for hosts that handle untrusted files.
11. **Re-run step 1** and compare with the "before".

## Verify
After output shows: only intended listeners, SSH password login rejected (a test attempt fails, quoted), firewall profiles enabled with deny-inbound default, encryption status "on", updates current, logs arriving. Store before/after in the change record.

## Failure modes
Lockout after a firewall or SSH change; disabling a service something quietly needs; hardening script copied without reading it; recovery key lost; settings reset by a feature update (re-check quarterly); drift between machines.

## Human gate
Every mutating step on a shared, remote or production machine; anything touching remote access, firewall, accounts, encryption keys or reboots. Own assets, with authorization only.

## Ask your AI
"Generate a hardening runbook and a read-only audit script for <OS and role>, following the current CIS or vendor benchmark. Required: audit mode changes nothing; every change has a dry-run, is idempotent, and has a rollback line; SSH and firewall changes validate before reload and auto-revert; no secrets in arguments; output a before/after diff. Do not run it."
