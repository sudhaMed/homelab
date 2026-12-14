# Windows Enterprise Home Lab (Proxmox VE)

A self-directed lab for practising service desk and Windows systems administration: Active Directory, DNS/DHCP, Group Policy, file server permissions, PowerShell automation, and Entra ID / Intune device management.

> **Status:** 🟢 Weeks 1–2 complete: Proxmox host built, and DC01 running AD DS, DNS and DHCP for `samlab.internal`. Work in progress. See [Progress](#progress).

## Hardware

| Item | Detail |
|---|---|
| Host | MSI GF63 laptop (2018), running headless with the lid closed |
| CPU / RAM | Intel 8th-gen Core, 6 cores / 12 threads, 16 GB |
| Storage | 128 GB SSD (`local`: Proxmox + fast VMs) and 1 TB HDD (`hdd`: ISOs, backups, slower VMs) |
| Network | Wired gigabit to the home router |
| Hypervisor | Proxmox VE 9.2 |

## Lab layout

```mermaid
flowchart TB
    laptop["Daily laptop<br/>browser :8006 + RDP"] --- router["Home router<br/>192.168.1.0/24"]
    router --- vmbr0
    subgraph host["Proxmox host: pve-gf63"]
        vmbr0["vmbr0<br/>192.168.1.50"]
        vmbr1["vmbr1 lab network<br/>10.10.10.1 (NAT gateway)"]
        vmbr1 -- NAT --> vmbr0
        vmbr1 --- dc01["DC01<br/>10.10.10.10<br/>AD DS, DNS, DHCP"]
        vmbr1 --- client01["CLIENT01<br/>Windows 11 (DHCP)"]
        vmbr1 --- srv02["SRV02<br/>10.10.10.11<br/>File server"]
    end
```

The lab VMs sit on an isolated internal network (`10.10.10.0/24`) behind NAT on the Proxmox host, so the lab's DHCP server never conflicts with the home router.

| VM | OS | Role | Storage |
|---|---|---|---|
| DC01 | Windows Server 2025 (eval) | Domain controller: AD DS, DNS, DHCP | SSD |
| CLIENT01 | Windows 11 Enterprise (eval) | Domain-joined workstation | SSD |
| SRV02 | Windows Server 2025 (eval) | File server, AGDLP shares | HDD |
| CLIENT02 | Windows 11 Enterprise (eval) | Entra-joined, Intune-managed device | HDD |

Domain: `samlab.internal`

## Progress

- [x] **Week 1:** Proxmox install, storage layout, headless setup → [docs/01-proxmox-setup.md](docs/01-proxmox-setup.md)
- [x] **Week 2:** Lab network (NAT bridge) and DC01: AD DS, DNS, DHCP → [docs/02-dc01-ad-dns-dhcp.md](docs/02-dc01-ad-dns-dhcp.md)- Session 4: reverse DNS, manual records, DNS caches, DHCP exclusions → [docs/02b-dns-dhcp-practice.md](docs/02b-dns-dhcp-practice.md)
- [ ] **Week 3:** OU design, users and groups, bulk provisioning with PowerShell
- [ ] **Week 4:** Windows 11 client, domain join, Group Policy
- [ ] **Week 5:** File server, NTFS/share permissions (AGDLP), drive mapping
- [ ] **Week 6:** Break/fix troubleshooting tickets → [tickets/](tickets/)
- [ ] **Weeks 7–8:** Entra ID sync, Intune enrolment, compliance, apps, Autopilot

## Repo structure

```
docs/      Step-by-step build notes for each stage
scripts/   PowerShell automation (user provisioning, admin tasks)
configs/   Proxmox and network configuration snippets
tickets/   Simulated incidents: symptom, diagnosis, root cause, fix
```

## Notes

- All users and data in this lab are fictional.
- No passwords, keys or licence information are stored in this repo.
