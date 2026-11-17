# 01: Proxmox VE host setup

**Goal:** turn a spare laptop with no external display into a headless hypervisor, managed entirely from another machine's web browser.

## Hardware choices

| Decision | Reason |
|---|---|
| Proxmox VE instead of VMware ESXi | The GF63 uses a Qualcomm Atheros AR8171 ethernet controller (`alx` driver), which ESXi 8 does not support. Proxmox (Debian-based) detects it natively. |
| Wired ethernet, not Wi-Fi | The installer has no Wi-Fi setup, and standard Wi-Fi cannot carry bridged VM traffic (the access point only accepts frames from the client's own MAC address). |
| Static IP `192.168.1.50/24` | A server needs a fixed address outside the router's DHCP pool. |
| Hostname `pve-gf63.home.arpa` | `home.arpa` is reserved for home networks (RFC 8375), so it can't clash with a real domain. Kept separate from the lab AD domain (`samlab.internal`). |

## Install

1. Downloaded the Proxmox VE 9.2 ISO and flashed it to USB with balenaEtcher.
2. Booted with **F11** (MSI boot menu), with Secure Boot and Fast Boot disabled in the BIOS.
3. Filesystem: **ext4** on the 128 GB SSD. ZFS was skipped because it uses significant RAM for caching, and the RAID options need multiple disks.
4. Management network: interface `nic0` (`alx`), IP `192.168.1.50/24`, gateway and DNS `192.168.1.1`.

## Post-install

### Boot order
The first boot landed on a Windows recovery screen (`winload.efi`, error `0xc000000e`). The BIOS was still trying the old **Windows Boot Manager** entry, whose files had been removed. Fixed by moving the Proxmox entry to Boot Option #1 in the BIOS.

### Repositories
Disabled the enterprise repositories (they return `401 Unauthorized` without a paid subscription), enabled the **No-Subscription** repository, then ran a full update.

### Headless operation with the lid closed
```bash
mkdir -p /etc/systemd/logind.conf.d
cat > /etc/systemd/logind.conf.d/lid.conf <<'EOF'
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
EOF
systemctl restart systemd-logind
```
Verified by closing the lid and confirming the web UI at `https://192.168.1.50:8006` still responded.

### Power check
```bash
cat /sys/class/power_supply/*/status /sys/class/power_supply/*/capacity /sys/class/power_supply/*/online
```
Result: `Not charging`, `99`, `1`, meaning mains power is connected and the battery is full (and acts as a built-in UPS).

### Storage layout
| Pool | Disk | Size | Use |
|---|---|---|---|
| `local` | 128 GB SSD | ~115 GB | Proxmox, plus VM disks for DC01 and CLIENT01 (qcow2) |
| `hdd` | 1 TB HDD | ~950 GB | ISOs, backups, VM template, SRV02, CLIENT02 |

Steps:
1. Merged the default `local-lvm` thin pool into `local` while no VMs existed, to use the whole SSD:
   ```bash
   lvremove /dev/pve/data
   lvresize -l +100%FREE /dev/pve/root
   resize2fs /dev/mapper/pve-root
   ```
   Then enabled **Disk image** and **Container** content on `local`.
2. Wiped the old 1 TB disk (`/dev/sdb` only, which held leftover NTFS, swap and EFI partitions) and created a Directory storage named `hdd` (ext4).

## Troubleshooting: USB would not boot

**Symptom:** the USB appeared in the F11 boot menu as a UEFI entry, but selecting it did nothing and the laptop fell back to Windows. This persisted after re-flashing with Rufus (DD mode) and balenaEtcher, disabling Secure Boot, and verifying the SHA256 checksum, which matched.

**Root cause:** the downloaded ISO was the **ARM64** build (`proxmox-ve_9.2-1-arm64.iso`). The GF63 has an Intel x86-64 CPU, so the firmware could not execute the ARM bootloader and silently fell through to the next boot entry.

**Fix:** downloaded the x86-64 (amd64) ISO, re-flashed it, and it booted first time.

**Lesson:** a matching checksum proves a file is intact, not that it's the right file. Check the CPU architecture of any installer first.

## Result
- Proxmox runs headless with the lid closed, on mains power.
- Managed from the daily laptop at `https://192.168.1.50:8006`.
- ~115 GB of SSD and ~950 GB of HDD storage ready for VMs.
