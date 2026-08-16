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
| Network | NAT (or Bridged, if instructed) |
| Optical drive | Ubuntu Server LTS ISO |

## Installation Summary
- **Language:** English
- **Keyboard layout:** English (US)
- **Hostname:** `server01`
- **User account:** [your admin username]
- **Disk partition:** Guided – Use Entire Disk
  - Partition scheme: [fill in after install]
  - File system: [fill in — typically ext4]
  - Disk size: 40 GB
- **SSH server:** OpenSSH Server installed during setup

## Configuration Summary
[Summarize any post-install configuration you performed — network confirmation, hostname verification, package updates, etc.]

## Verification Results
| Task | Command | Result |
|---|---|---|
| Login | — | ✅ / ❌ [fill in] |
| Hostname | `hostname` | [output] |
| IP address | `ip addr` | [output] |
| Internet connectivity | `ping -c 4 google.com` | ✅ / ❌ [fill in] |
| System update | `sudo apt update && sudo apt upgrade -y` | ✅ / ❌ [fill in] |
| SSH service | `systemctl status ssh` | active (running) — [fill in] |

*(Insert verification screenshots here.)*

## BIOS vs UEFI Highlights
UEFI replaces BIOS's 16-bit real-mode boot with a faster, GPT-based system that supports drives over 2 TB and adds Secure Boot for verified, tamper-resistant startup. See [`BIOS_vs_UEFI.md`](../BIOS_vs_UEFI.md) for the full comparison table and discussion.

## Boot Process Flowchart
*(Embed `BootProcessFlowchart.png` here once exported.)*

Power on → BIOS/UEFI initialization → boot device detection → boot loader (GRUB) → Linux kernel → init/systemd → services start → login prompt.

## Challenges Encountered
*(Fill in with your actual experience — document at least three real issues and how you solved them, e.g. VM networking not getting a DHCP lease, disk space miscalculation, SSH not starting automatically.)*

1. **[Challenge 1]**
2. **[Challenge 2]**
3. **[Challenge 3]**

## Reflection (300–500 words)
Deploying this Ubuntu Server end to end made clear how much of system administration happens before a single service is even running. Getting the VM specifications right — RAM, CPU, disk sizing — isn't a formality; undersizing any of them would have caused problems once the server actually had to host file sharing, a database, or web traffic under load. The installation wizard's choices (guided partitioning, hostname, SSH-at-install) all had real consequences downstream: enabling OpenSSH during setup meant I could immediately move to remote administration instead of needing physical/console access for every task, which is exactly how a real production server would be managed.

The verification phase reinforced a habit I want to carry forward: never assume an installation succeeded just because it completed. Explicitly checking hostname, IP address, connectivity, and service status with `hostname`, `ip addr`, `ping`, and `systemctl status ssh` turns "I think it worked" into documented proof — which matters both for troubleshooting later and for handing this server off to another administrator.

Researching BIOS vs UEFI in parallel with the install gave the abstract firmware concepts a concrete anchor. Understanding *why* GPT and UEFI are the correct modern defaults — not just that they are — makes it easier to make good infrastructure decisions later, like recognizing when Legacy/CSM boot mode is actually the wrong choice on new hardware. The same is true of comparing Ubuntu Server, Windows Server, and Rocky Linux: rather than treating "which OS" as a preference question, this project forced me to reason about licensing cost, workload fit, and long-term maintainability — the kind of decision a Junior System Administrator would actually be asked to justify to a supervisor.

Writing documentation meant to be usable by *someone else* was the most valuable part of the exercise. It's easy to document a process well enough for yourself to remember; it's harder to document it well enough that a stranger with no context can reproduce your exact server state. That discipline — clear step-by-step procedures, recorded configuration values, verification evidence, and an honest account of what went wrong and how it was fixed — is precisely what separates ad hoc IT work from professional system administration, and it's the same standard I'll be expected to meet in an OJT or entry-level sysadmin role.

*(Personalize this with your actual install experience, adjust to hit 300–500 words.)*

## References
- Ubuntu Server documentation: https://ubuntu.com/server/docs
- OpenSSH documentation: https://www.openssh.com/manual.html
- Microsoft UEFI documentation: https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/uefi-firmware
- Rocky Linux documentation: https://docs.rockylinux.org
