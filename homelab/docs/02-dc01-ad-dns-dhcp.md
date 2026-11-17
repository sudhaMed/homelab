# 02: Lab network and DC01 (AD DS, DNS, DHCP)

**Goal:** build an isolated lab network inside the Proxmox host, then turn a fresh Windows Server 2025 VM into the domain controller for `samlab.internal`, providing Active Directory, DNS and DHCP.

## 1. Isolated lab network with NAT

The lab runs on its own network (`10.10.10.0/24`) on an internal bridge, `vmbr1`, so the lab's DHCP server can never hand out addresses to devices on the home network. The Proxmox host routes and NATs lab traffic out through `vmbr0`.

Appended to `/etc/network/interfaces` on the host (see [configs/vmbr1-interfaces.txt](../configs/vmbr1-interfaces.txt)), then applied with `ifreload -a`:

```
auto vmbr1
iface vmbr1 inet static
    address 10.10.10.1/24
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
    post-up   iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
    post-down iptables -t nat -D POSTROUTING -s '10.10.10.0/24' -o vmbr0 -j MASQUERADE
```

| Line | Purpose |
|---|---|
| `bridge-ports none` | Internal-only switch, not attached to any physical port |
| `ip_forward = 1` | Allows the host to route between `vmbr1` and `vmbr0` |
| `MASQUERADE` | NAT: rewrites lab source addresses to the host's `192.168.1.50`, so the home router can return replies |

Verified on the host:

```
$ ip route
default via 192.168.1.1 dev vmbr0 proto kernel onlink
10.10.10.0/24 dev vmbr1 proto kernel scope link src 10.10.10.1
192.168.1.0/24 dev vmbr0 proto kernel scope link src 192.168.1.50
```

Plus `cat /proc/sys/net/ipv4/ip_forward` (expect `1`) and `iptables -t nat -L POSTROUTING -n` (expect the MASQUERADE rule).

To reach lab VMs from the management laptop, a persistent static route sends `10.10.10.0/24` traffic to the Proxmox host:

```
route -p add 10.10.10.0 mask 255.255.255.0 192.168.1.50
```

## 2. DC01 virtual machine

| Setting | Value | Reason |
|---|---|---|
| Machine / firmware | q35, OVMF (UEFI), EFI disk with pre-enrolled keys | Modern chipset, UEFI and Secure Boot |
| Disk | 40 GB qcow2 on `local` (SSD), VirtIO SCSI single, Discard + SSD emulation + IO thread | Fast, thin-provisioned, snapshot-capable |
| CPU / RAM | 2 cores, 4 GB | Plenty for a single DC, leaves room for other VMs |
| Network | VirtIO on `vmbr1` | Paravirtualised NIC on the lab network |
| QEMU guest agent | Enabled | Proxmox can read the VM's IP and shut it down cleanly |

Install notes:
- Windows setup sees no disk until the **vioscsi** driver is loaded from `virtio-win.iso` (`vioscsi\2k25\amd64`).
- After install, `virtio-win-guest-tools` installed the network driver and guest agent.
- Install media ejected from the VM afterwards (Hardware → CD/DVD → Do not use any media).

## 3. Base build

- Renamed to `DC01` **before** promotion (renaming a DC afterwards is painful).
- Static IP `10.10.10.10/24`, gateway `10.10.10.1`.
- DNS temporarily set to `1.1.1.1`: the server isn't a DNS server yet, so pointing at itself would leave it with no name resolution for activation and updates.
- Connectivity tested one hop at a time:

| Test | Proves |
|---|---|
| `ping 10.10.10.1` | VM network and gateway (Proxmox host) |
| `ping 1.1.1.1` | NAT out to the internet |
| `ping google.com` | DNS resolution |

- Snapshot `clean-os` taken before installing any roles.

## 4. Active Directory Domain Services

- Added the **AD DS** role and promoted DC01 to a **new forest**.
- Root domain: `samlab.internal` (`.internal` is reserved for private networks). NetBIOS name: `SAMLAB`.
- DNS Server and Global Catalog installed with the DC. The "cannot create a delegation" warning was expected: there is no parent zone for a private domain.
- After promotion, DC01's preferred DNS is itself (`127.0.0.1` / `::1`).

## 5. DNS

- Added **1.1.1.1 as a forwarder**, so DC01 answers for `samlab.internal` itself and forwards everything else.

```
Before promotion:  DC01 ──► 1.1.1.1
After promotion:   DC01 ──► itself (::1)
                            ├─ samlab.internal → answered locally (authoritative)
                            └─ anything else   → forwarded to 1.1.1.1
```

Checked with `Get-DnsServerForwarder` and:

```
> nslookup google.com
Server:  UnKnown
Address:  ::1

Non-authoritative answer:
Name:    google.com
Addresses:  ... 172.217.209.101 ...
```

`Server: UnKnown` is cosmetic: nslookup does a reverse lookup on the DNS server's address (`::1`), and no PTR record exists for it. "Non-authoritative" means the answer came via the forwarder rather than from a zone DC01 owns.

## 6. DHCP

- Added the **DHCP Server** role and completed post-install configuration, which **authorises** the server in AD. (An unauthorised Windows DHCP server will not lease addresses, which protects against rogue DHCP servers.)
- Scope `Lab clients`:

| Setting | Value |
|---|---|
| Range | `10.10.10.100` to `10.10.10.200` (/24) |
| Lease | 8 days |
| Option 003 (Router) | `10.10.10.1` |
| Option 006 (DNS servers) | `10.10.10.10` |
| Option 015 (DNS domain) | `samlab.internal` |

Addresses below `.100` are reserved for static servers (DC01 `.10`, SRV02 `.11`) and reservations.

Verification commands:

```powershell
Get-DhcpServerInDC                               # DC01 listed as authorised
Get-DhcpServerv4Scope                            # scope Active, .100 to .200
Get-DhcpServerv4OptionValue -ScopeId 10.10.10.0  # options 3, 6, 15
```

## Troubleshooting log

### Domain name resolved with no address
**Symptom:** straight after promotion, `nslookup samlab.internal` returned the name but no `Address: 10.10.10.10` line.

**Cause:** the zone existed, but the DC hadn't yet registered its own host records in it.

**Fix:**
```
ipconfig /registerdns
net stop netlogon
net start netlogon
```
Restarting **Netlogon** makes the DC re-register all of its DNS records (the domain's A record and the `_ldap` / `_kerberos` SRV records clients use to find a DC). The full list it registers is in `C:\Windows\System32\config\netlogon.dns`.

### Reading `dcdiag /q` on a new DC
`dcdiag /q` prints only failures. All core tests (connectivity, advertising, Netlogon, DNS, Kerberos) passed; two event-log checks failed:

| Failure | Cause | Action |
|---|---|---|
| `DFSREvent` | Warnings logged while SYSVOL was first initialised. The test flags any DFSR warning in the last 24 hours. | None; clears after 24 hours. Confirm Event ID 4602 in the DFS Replication log. |
| `SystemLog`: DCOM error 1115 starting `wuauserv` | Windows Update was triggered during a reboot ("system shutdown in progress"). | None; one-off timing event. |
| `SystemLog`: Secure Boot certificates not applied to firmware | Microsoft's 2026 rollover of the 2011 Secure Boot certificates; the VM's virtual firmware hasn't received the new keys. | None for the lab; revisit with a Proxmox EFI key update later. |

**Lesson:** separate noise from real faults. Event-log failures on a freshly promoted DC are expected; failures in Connectivity, Advertising, NetLogons or DNS would not be.

## Result
- Isolated lab network `10.10.10.0/24` with NAT to the internet.
- DC01 is the domain controller for `samlab.internal`, with AD-integrated DNS, a 1.1.1.1 forwarder, and an authorised DHCP scope.
- Snapshots: `clean-os` (patched base OS) and `dc-promoted` (working DC).

> Note: in a multi-DC production environment, domain controllers should not be rolled back from snapshots (risk of USN rollback). In this single-DC lab it is safe.
