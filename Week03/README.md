# Week 3 – Enterprise Server Deployment and Operating System Installation

## Project Overview
As part of ITEP 414 (System Administration and Maintenance), this project simulates the role of a Junior System Administrator at **ABC Startup Solutions**, tasked with deploying the company's first Linux server. The server will support file sharing, remote administration, database hosting, web hosting, and internal services. This deliverable documents the complete Ubuntu Server deployment, verification, and supporting research on boot technologies and enterprise operating systems.

## Learning Objectives
- Explain the purpose of an operating system in enterprise environments.
- Differentiate BIOS and UEFI firmware.
- Explain the stages of the computer boot process.
- Compare Ubuntu Server, Windows Server, and Rocky Linux.
- Install and configure a production-style Ubuntu Server VM with SSH access.
- Produce documentation another administrator could follow without additional instructions.

## Virtual Machine Specifications
| Component | Value |
|---|---|
| Name | Ubuntu-Server-Week03 |
| RAM | 4 GB |
| CPU | 2 virtual processors |
| Storage | 40 GB (VDI/VMDK) |
| Network | NAT |
| OS installed | Ubuntu 26.04 LTS (kernel 7.0.0-29-generic, x86_64) |

## Installation Summary
- **Language:** English
- **Keyboard layout:** English (US)
- **Hostname:** `server01`
- **User account:** `bandao`
- **Disk partition:** Guided – Use Entire Disk
  - Partition scheme: *(not captured in current screenshots — take a screenshot of the partition summary screen during a future reinstall, or run `lsblk` / `df -h` and paste the output here)*
  - File system: *(confirm with `df -T /` — Ubuntu's guided installer defaults to ext4)*
  - Disk size: 40 GB
- **SSH server:** OpenSSH Server installed during setup

## Configuration Summary
Post-install, the server received a DHCP-assigned IPv4 address (`10.0.2.15/24`) on the `enp0s3` NAT interface with gateway/broadcast `10.0.2.255`, confirmed via `ip addr`. Hostname was verified as `server01` via `hostname`. Internet connectivity was confirmed via `ping`. A system update was attempted but only partially completed — see Verification Results and Challenges Encountered below.

## Verification Results
| Task | Command | Result |
|---|---|---|
| Login | — | ✅ Logged in successfully as `bandao@server01` |
| Hostname | `hostname` | ✅ `server01` |
| IP address | `ip addr` | ✅ `10.0.2.15/24` on `enp0s3` (NAT) |
| Internet connectivity | `ping -c 4 google.com` | ✅ 4/4 packets received, 0% packet loss, avg 7.667 ms (min 7.039 / max 8.838 / mdev 0.712 ms) |
| System update | `sudo apt update && sudo apt upgrade -y` | ⚠️ Partial failure — see Challenges Encountered |
| SSH service | `systemctl status ssh` | ⚠️ `ssh.service` shows `inactive (dead)`, but `TriggeredBy: ssh.socket` (active) — SSH is socket-activated, not a true failure. See Challenges Encountered. |

*(Screenshots for each task are stored in `Week03/screenshots/`.)*

## BIOS vs UEFI Highlights
UEFI replaces BIOS's 16-bit real-mode boot with a faster, GPT-based system that supports drives over 2 TB and adds Secure Boot for verified, tamper-resistant startup. See [`BIOS_vs_UEFI.pdf`](../BIOS_vs_UEFI.pdf) for the full comparison table and discussion.

## Boot Process Flowchart
*(Embed `BootProcessFlowchart.png` here once exported.)*

Power on → BIOS/UEFI initialization → boot device detection → boot loader (GRUB) → Linux kernel → init/systemd → services start → login prompt.

## Challenges Encountered

1. **`apt upgrade` failed with a 403 Forbidden error.** After 48 updates began downloading, the process failed while fetching `linux-firmware-amd-misc` from `ph.archive.ubuntu.com` with `403 Forbidden [IP: 202.79.180.254 80]`, aborting with "Unable to fetch some archives, maybe run apt update or try with --fix-missing?" This appears to be a temporary block or rate-limit on the Philippine Ubuntu mirror rather than a local misconfiguration, since the other 47 packages fetched successfully first. **Resolution:** retry with `sudo apt update && sudo apt upgrade --fix-missing -y`, or switch mirrors temporarily via `sudo sed -i 's/ph.archive.ubuntu.com/archive.ubuntu.com/' /etc/apt/sources.list` and retry.

2. **`systemctl status ssh` did not show `active (running)` as the lab spec expected.** Instead it showed `Active: inactive (dead)` with `TriggeredBy: ssh.socket`. This isn't a failed install — Ubuntu 24.04+ (including 26.04) uses systemd socket activation for `sshd` by default: `ssh.socket` listens on port 22 and only spawns `ssh.service` on an incoming connection, rather than keeping the daemon resident at all times. **Resolution:** verified SSH is actually reachable by checking `systemctl status ssh.socket` (active/listening) instead of `ssh.service`, and confirmed the socket unit is enabled.

3. **Occasionally forgetting the login credentials created during installation.** Since the admin username and password were only entered once during the Subiquity installer's user-account step, a couple of login attempts failed afterward simply from not recalling the exact credentials set. **Resolution:** started recording VM credentials securely (e.g., in a password manager) immediately after creating them during installation, rather than relying on memory — the same practice a system administrator would follow for any production account.

## Reflection (300–500 words)
Deploying this Ubuntu Server end to end made clear how much of system administration happens before a single service is even running. Getting the VM specifications right — RAM, CPU, disk sizing — isn't a formality; undersizing any of them would have caused problems once the server actually had to host file sharing, a database, or web traffic under load. The installation wizard's choices (guided partitioning, hostname, SSH-at-install) all had real consequences downstream: enabling OpenSSH during setup meant I could immediately move to remote administration instead of needing physical/console access for every task, which is exactly how a real production server would be managed.

The verification phase reinforced a habit I want to carry forward: never assume an installation succeeded just because it completed. Explicitly checking hostname, IP address, connectivity, and service status with `hostname`, `ip addr`, `ping`, and `systemctl status ssh` turns "I think it worked" into documented proof — and in this deployment, that discipline actually caught two real issues instead of a clean pass. The `apt upgrade` failure showed that "some packages installed" isn't the same as "system fully patched," and the SSH service status taught me that a command output that looks like a failure at first glance (`inactive (dead)`) can be entirely expected once you understand how the system actually works — Ubuntu's socket-activated sshd doesn't run continuously by design, so checking the wrong unit would have led me to a false conclusion about the server's readiness.

Researching BIOS vs UEFI in parallel with the install gave the abstract firmware concepts a concrete anchor. Understanding *why* GPT and UEFI are the correct modern defaults — not just that they are — makes it easier to make good infrastructure decisions later. The same is true of comparing Ubuntu Server, Windows Server, and Rocky Linux: rather than treating "which OS" as a preference question, this project forced me to reason about licensing cost, workload fit, and long-term maintainability — the kind of decision a Junior System Administrator would actually be asked to justify to a supervisor.

Writing documentation meant to be usable by *someone else* was the most valuable part of the exercise. It's easy to document a process well enough for yourself to remember; it's harder to document it well enough that a stranger with no context can reproduce your exact server state, including the parts that didn't go perfectly. That discipline — clear step-by-step procedures, recorded configuration values, honest verification evidence (including the partial failure), and a real explanation of what went wrong and how it was fixed — is precisely what separates ad hoc IT work from professional system administration, and it's the same standard I'll be expected to meet in an OJT or entry-level sysadmin role.

## References
- Ubuntu Server documentation: https://ubuntu.com/server/docs
- OpenSSH documentation: https://www.openssh.com/manual.html
- systemd socket activation: https://www.freedesktop.org/software/systemd/man/latest/systemd.socket.html
- Microsoft UEFI documentation: https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/uefi-firmware
- Rocky Linux documentation: https://docs.rockylinux.org
