---
name: linux-triage
description: "Diagnose a slow, unresponsive or failing Linux host with read-only commands: load, CPU, memory, disk space and inodes, I/O, network, systemd units, journal. Use when a server or CI runner is slow, full, out of memory or a service will not start. Not for container or Kubernetes internals (containers-docker, kubernetes-ops) or security hardening."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Linux triage

Checked: 2026-12. Standard Linux tools (procps, util-linux, iproute2, systemd). Package names and some flags differ by distribution: check `man <tool>` on the host.

## Purpose and boundaries
Find the saturated or failing resource in minutes, with evidence, without changing the host. Fixing is a separate step after the cause is known.

## Inputs to ask for
Symptom and start time, what changed recently (deploy, update, new load), whether the host may be rebooted, whether you have root, and if it is production.

## Steps (read-only first: the fixes in step 6 change the host)
1. **Orient.** `uptime` (load against CPU count: `nproc`), `dmesg -T | tail -50` (OOM kills, disk or network errors, hardware faults), `journalctl -p err -b --no-pager | tail -50`.
2. **Check each resource: utilisation, saturation, errors.**
   - CPU: `top -b -n1 | head -20` or `mpstat -P ALL 1 3`; high `%iowait` means look at disk, high `%steal` means a noisy neighbour on a virtual machine.
   - Memory: `free -m`, `vmstat 1 5` (non-zero `si/so` means swapping), `dmesg | grep -i -E "out of memory|killed process"`. "Available" matters, not "free".
   - Disk space: `df -h` and **inodes** `df -i`: full inodes look like "no space left" with free space.
   - Disk I/O: `iostat -xz 1 3` (high `await` and `%util` near 100 on one device).
   - Network: `ss -s`, `ss -tulpn`, `ip -s link` (errors, drops), `ping` and `dig` to a known target.
3. **Find the top consumer.** `ps aux --sort=-%mem | head`, `ps aux --sort=-%cpu | head`, and for disk `du -xh --max-depth=1 /var | sort -h | tail`. Deleted-but-open files: `lsof +L1` (space not freed until the process closes them).
4. **If a service fails.** `systemctl status <unit> --no-pager`, `journalctl -u <unit> --since "30 min ago" --no-pager | tail -100`, `systemctl list-units --failed`. Read the first error, not the last.
5. **Go deeper only if needed.** `strace -p <pid> -f -tt -T` briefly (it slows the process: ask first on production), `perf top` or `perf record` for CPU hot spots, `ls -l /proc/<pid>/fd | wc -l` against the `Max open files` line of `/proc/<pid>/limits` for file descriptor exhaustion (`ulimit -n` shows only your own shell's limit).
6. **State the hypothesis with its evidence,** then the smallest fix. Mutating fixes (mark them): restart a service, clear logs, grow a disk, change a limit, kill a process. Each comes after step 1-5 are recorded, one at a time, never chained with `;`.

Stop if the host is production and the next command is intrusive (`strace`, `perf`) without a yes.

## Verify
After the fix, the same command that showed the problem now shows it gone (for example `df -h` below 80%, load back near baseline, `systemctl status` active, no new OOM lines in `dmesg`) and stays so for a few minutes.

## Failure modes
- Fixing the symptom: restarting a leaking service every night without finding the leak.
- Deleting a large log that a process still holds open: space does not return.
- Reading "free" memory as a problem when the page cache is just doing its job.
- Running `strace` or `perf` on a loaded production host and making it worse.
- Rebooting first and losing the evidence in memory and `dmesg`.

## Human gate
Ask before: any restart or kill on production, deleting files, changing kernel parameters or limits, rebooting, attaching `strace` to a live production process. Save the evidence (command output) to a file first.

## Ask your AI
"Give me a checklist of read-only commands for this symptom on this distribution, in order, with what each output would mean. Then, once I paste the output, rank the likely causes. Do not give a fix that deletes or restarts anything until I confirm the cause."
