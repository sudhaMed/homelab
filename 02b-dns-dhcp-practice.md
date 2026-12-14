# 02b: DNS and DHCP in depth (Week 2, Session 4)

**Goal:** go beyond the automatic setup and practise the DNS and DHCP tasks a service desk does by hand: reverse lookups, manual records, cache troubleshooting, and scope management.

## 1. Reverse lookup zone

A **forward** lookup turns a name into an IP. A **reverse** lookup turns an IP into a name, using **PTR** records. It's what lets you identify a machine when a log or firewall shows only its IP.

- Created an **AD-integrated primary** reverse zone for `10.10.10.x`, named `10.10.10.in-addr.arpa` (the IP is written backwards under the reserved `in-addr.arpa` domain).
- Replication scope: all DNS servers on DCs in the domain. Dynamic updates: secure only, so only domain-joined machines can register.
- Added a PTR record for DC01 (via the A record's "Update associated pointer (PTR) record" option).

```powershell
nslookup 10.10.10.10              # Name: dc01.samlab.internal
nslookup 10.10.10.10 10.10.10.10  # also shows "Server: dc01.samlab.internal"
```

`Server: UnKnown` in a plain `nslookup` is cosmetic: nslookup queries DC01 over IPv6 (`::1`), and there's no reverse record for `::1`. Pointing nslookup at `10.10.10.10` shows the real server name.

## 2. Records created by hand

| Name | Type | Points to | Purpose |
|---|---|---|---|
| `intranet` | A | `10.10.10.11` | A friendly name for the future file server (SRV02) |
| `files` | CNAME | `intranet.samlab.internal` | An alias. If SRV02 changes IP, only the `intranet` A record needs updating. |

```powershell
Add-DnsServerResourceRecordA -ZoneName samlab.internal -Name intranet -IPv4Address 10.10.10.11 -CreatePtr
Add-DnsServerResourceRecordCName -ZoneName samlab.internal -Name files -HostNameAlias intranet.samlab.internal

Resolve-DnsName files.samlab.internal
Get-DnsServerResourceRecord -ZoneName samlab.internal -Name intranet
```

Resolving `files` shows the alias chain: `files` → CNAME → `intranet` → A → `10.10.10.11`.

Removing records (preview with `-WhatIf` first; delete a CNAME before its target, or it's left dangling):

```powershell
Remove-DnsServerResourceRecord -ZoneName samlab.internal -RRType CName -Name files -WhatIf
```

## 3. DNS caches: client vs server

Every lookup tries four places in order and stops at the first that has the answer:

1. **Client cache** on the PC that asked
2. DC01's **own zone** (`samlab.internal`), answered authoritatively and never cached
3. DC01's **server cache** (internet answers fetched earlier)
4. The **forwarder**, `1.1.1.1`

So an internet answer can be cached in two places, and a stale answer can hide on either side.

Viewing the client cache after resolving `files` and `google.com`:

```
Entry                  RecordName                Type   TimeToLive  Data
files.samlab.internal  files.samlab.internal     CNAME  3122        intranet.samlab.internal
files.samlab.internal  intranet.samlab.internal  A      3122        10.10.10.11
google.com             google.com                A      269         172.217.209.100
login.microsoftonline… login.mso.msidentity.com  CNAME  200         …
```

- Both steps of the CNAME chain are cached. The TTL counts down from the zone's 3600 seconds.
- Google sets a short TTL (about 5 minutes) because its IPs change often.
- Entries like `login.microsoftonline.com` are Windows' own background lookups (activation, updates, sign-in). The cache also shows what a machine has been talking to.

### When each command is the right fix

| Symptom | Side | Fix |
|---|---|---|
| One PC reaches an old IP; others are fine | Client cache | `ipconfig /flushdns` on that PC |
| Nobody can reach a PC by name, but its IP works | That PC's registration | `ipconfig /registerdns` on that PC (Admin) |
| Every PC gets an old answer for an internet site | DC01 server cache | `Clear-DnsServerCache -Force` on DC01, then flush affected PCs |
| Every PC gets a wrong answer for an internal name | The zone record | Fix the record; the server cache doesn't hold internal zones |
| Internal names work, websites don't | Forwarder | `Get-DnsServerForwarder` / `Add-DnsServerForwarder -IPAddress 1.1.1.1` |

**Which-side test:** `nslookup` asks DC01 directly and skips the PC's cache. If `nslookup` is right but the PC still misbehaves, the problem is the client cache. If `nslookup` is wrong, the problem is on the server.

### Troubleshooting note: `ipconfig /displaydns` on DC01

On DC01, `ipconfig /displaydns` returned "Could not display the DNS Resolver Cache" even after lookups. Checks:

| Check | Result |
|---|---|
| `Get-Service Dnscache` | Running |
| `MaxCacheTtl` / `MaxNegativeCacheTtl` in the registry | Not set (defaults, caching enabled) |
| `Get-DnsClientCache` | Lists cached entries correctly |

**Conclusion:** the cache works; only `ipconfig`'s display failed on this server. `Get-DnsClientCache` is the reliable way to read it.

## 4. DHCP scope management

| Change | Setting | Why |
|---|---|---|
| Exclusion range | `10.10.10.100` to `10.10.10.110` | Addresses inside the scope that DHCP never hands out, kept for devices with fixed IPs. Prevents IP conflicts. The first client lease becomes `.111`. |
| Lease duration | 1 day (was 8 days) | Shorter leases recycle addresses faster. Clients renew at half the lease time (every 12 hours). |

```powershell
Add-DhcpServerv4ExclusionRange -ScopeId 10.10.10.0 -StartRange 10.10.10.100 -EndRange 10.10.10.110
Set-DhcpServerv4Scope -ScopeId 10.10.10.0 -LeaseDuration 1.00:00:00
Get-DhcpServerv4Lease -ScopeId 10.10.10.0
```

**Exclusion vs reservation:** an exclusion means *no one* gets the address from DHCP; a reservation means *only one specific device* (by MAC) gets it. A reservation for CLIENT01 follows once it exists (Week 4).

The Address Leases list is empty until the first client joins. That will confirm the exclusion (first lease at `.111`) and the 1-day expiry.

## PowerShell vs Command Prompt

| Job | PowerShell | Command Prompt |
|---|---|---|
| Look up a name | `Resolve-DnsName` | `ping` (not `nslookup`, which skips the cache) |
| View client cache | `Get-DnsClientCache` | `ipconfig /displaydns` |
| Logon server | `$env:LOGONSERVER` | `echo %LOGONSERVER%` |

`ipconfig`, `ping` and `nslookup` are programs, so they work in both shells. Anything named `Verb-Noun` is PowerShell only.
