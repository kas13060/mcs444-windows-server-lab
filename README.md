# MCS 444 — Windows Server 2022 Lab: Step-by-Step Walkthrough (Parts A & B)

**University of Goroka · Dept. of Mathematics & Computer Science · Instructor: Ezekiel Arom (Mr)**

> [!NOTE]
> **OS build used for the screenshots.** The captures in this repo were taken on the **Windows Server 2025** evaluation ISO (build 26100). The lab sheet and the steps below are written for **Windows Server 2022**, which behaves the same for everything here. The only visible differences are the edition name on the install screen and the domain functional level (`Windows2025Domain` instead of `Windows2016Domain`). If your sheet requires 2022, install the 2022 ISO and re-capture.

A follow-along guide for:

- **Part A** — Install Windows Server 2022 (Server Core) in Oracle VM VirtualBox, attach it to a NAT Network, set a static IPv4 address and verify it.
- **Part B** — Turn that server into a Domain Controller with Active Directory Domain Services (AD DS) and DNS, create OUs/users/groups, and join a Windows client to the domain.

Everything on the server is done in **PowerShell**, because Server Core has no desktop, Server Manager, Control Panel or IPv4 Properties window.

> [!IMPORTANT]
> This repository contains documentation and screenshots only. It does **not** contain the Windows ISO, `.vdi`/`.vhd` disk files, VM exports, product keys or passwords. Every password in this guide is a placeholder you must replace with your own.

> [!NOTE]
> **Parts A and B are exactly the steps that were performed to capture the screenshots.** Improvements, alternatives and extra checks are kept out of those steps and collected in separate sections: [Suggestions and optional improvements](#suggestions-and-optional-improvements), [Real-world deployment notes](#real-world-deployment-notes) and [Part C — Security hardening](#part-c--security-hardening).

---

## Contents

1. [Lab values at a glance](#1-lab-values-at-a-glance)
2. [How each step is laid out](#2-how-each-step-is-laid-out)
3. [Notes on the assignment documents](#3-notes-on-the-assignment-documents)
4. [Part A — Install Windows Server and configure static IPv4](#part-a--install-windows-server-and-configure-static-ipv4)
5. [Part B — AD DS and DNS](#part-b--ad-ds-and-dns)
6. [Troubleshooting](#troubleshooting)
7. [Suggestions and optional improvements](#suggestions-and-optional-improvements)
8. [Real-world deployment notes](#real-world-deployment-notes)
9. [Part C — Security hardening](#part-c--security-hardening)
10. [Screenshot checklist](#screenshot-checklist)
11. [References](#references)

---

## 1. Lab values at a glance

| Item | Value |
|---|---|
| Hypervisor | Oracle VM VirtualBox |
| Server OS | Windows Server 2022 Standard, **Server Core** (no GUI). Screenshots were captured on the 2025 evaluation build (see the note above) |
| VM name | `MCS444-WindowsServer202x` (as created in Evidence 3) |
| VM resources | 2 vCPU, 4 GB RAM minimum (8 GB if the host can spare it), 60 GB+ dynamic disk |
| Virtual network | VirtualBox **NAT Network** named `MCS Nat`, `192.168.10.0/24` |
| Server name (Part A) | `MCSWS2022` |
| Server name (Part B) | `MCSLAB-DC01` |
| Server IPv4 / mask / gateway | `192.168.10.254` / `255.255.255.0` (/24) / `192.168.10.1` |
| Server DNS | Part A: none supplied (left unset). Part B: `192.168.10.254` (itself) |
| Client name / IPv4 | `MCSLAB-C01` / `192.168.10.10` (DNS `192.168.10.254`, gateway `192.168.10.1`) |
| AD domain / NetBIOS | `mcslab.uog.ac.pg` / `MCSLAB` |
| OUs | `MCSLAB-Student`, `MCSLAB-Lecturers`, `MCSLAB-IT`, `MCSLAB-Computer` |
| Users / group | `student01`, `lecturer01` / Global Security group `MCS444LAB-Students` |

---

## 2. How each step is laid out

Every step follows the same pattern:

1. **Configure** — the commands to run.
2. **What the commands do** — a short explanation with a link to the official documentation.
3. **Expected outcome** — your screenshot of the result.
4. **Prove it works** — the command(s) that verify the result, with a screenshot.

Screenshots live in the `mcs444-part_A/` and `mcs444-part_B/` subfolders. Each one is inserted in the section it belongs to, with the filename shown underneath so you can see which file to add if an image is missing. The full list is in the [screenshot checklist](#screenshot-checklist).

Run all PowerShell commands in an **elevated** PowerShell window.

---

## 3. Notes on the assignment documents

The lab sheets contain a few inconsistencies. This guide uses the values below; if your instructor says otherwise, follow the instructor.

| Issue | What this guide uses |
|---|---|
| Network name is written as both `MCA Nat` and `MCS Nat` in the Part A sheet | `MCS Nat` — the name actually shown in Evidence 2, used throughout this guide |
| Part B Activities 3–5 and 7 mention `ad.uog.example`; the design table and Activity 6 use `mcslab.uog.ac.pg` | `mcslab.uog.ac.pg` throughout. `ad.uog.example` is not used |
| Part A sheet suggests Desktop Experience, but this lab uses Server Core | Server Core. Evidence 7 and 8 use PowerShell/console output instead of Server Manager and the IPv4 Properties window |
| Part A renames the server to `MCSWS2022`; Part B needs `MCSLAB-DC01` | Rename in Part A, then rename again at the start of Part B |

---

# Part A — Install Windows Server and configure static IPv4

## A0. Prerequisites — Evidence 1

**Do:**

1. Check the host has enough free RAM and disk space.
2. Install [Oracle VM VirtualBox](https://www.virtualbox.org/).
3. Download the Windows Server 2022 ISO from the [Microsoft Evaluation Center](https://www.microsoft.com/evalcenter/) and note the file name and folder.

**Expected outcome — VirtualBox installed and the ISO available:**

![Evidence 1 — VirtualBox and Windows Server ISO ready](mcs444-part_A/a-01-virtualbox-and-iso.png)

*Screenshot file: `mcs444-part_A/a-01-virtualbox-and-iso.png`*

---

## A1. Create the `MCS Nat` NAT Network — Evidence 2

**Configure (GUI):** VirtualBox Manager → **Tools → Network** (or **File → Tools → Network Manager**) → **NAT Networks** tab → **Create**. Set the name to `MCS Nat` and the IPv4 network to `192.168.10.0/24`. For this static-address lab, disable DHCP (or make sure it never hands out `192.168.10.254`).

**What it does:** creates a VirtualBox *NAT Network*: a virtual network that several VMs can share while reaching the outside world through the host's NAT. This is different from ordinary *NAT* mode, where each VM is isolated in its own private NAT. See the Networking chapter of the [VirtualBox User Manual](https://www.virtualbox.org/manual/).

**Expected outcome:**

![Evidence 2 — MCS Nat configuration](mcs444-part_A/a-02-mca-nat-network.png)

*Screenshot file: `mcs444-part_A/a-02-mca-nat-network.png`*

**Prove it works:** the NAT Networks list shows `MCS Nat` with `192.168.10.0/24`. Record the gateway VirtualBox actually uses. The supplied gateway `192.168.10.1` must only be used if it matches the configured network.

> [!WARNING]
> If the NAT Network does not provide `192.168.10.1`, do not silently use another address. Capture the settings and ask the instructor.

---

## A2. Create the VM — Evidence 3

**Configure (GUI):** VirtualBox Manager → **New**.

| Setting | Value |
|---|---|
| Name | `MCS444-WindowsServer202x` |
| ISO image | your Windows Server 2022 ISO |
| Type / Version | Microsoft Windows / Windows 2022 (64-bit) |
| Unattended install | **Disable**, so you can document the setup screens |
| CPU / RAM | 2 vCPU / 4 GB (8 GB if available) |
| Disk | 60 GB or more, dynamically allocated |

**Expected outcome:**

![Evidence 3 — New VM configuration](mcs444-part_A/a-03-vm-configuration.png)

*Screenshot file: `mcs444-part_A/a-03-vm-configuration.png`*

---

## A3. Attach the VM to `MCS Nat` — Evidence 4

**Configure (GUI):** select the VM → **Settings → Network → Adapter 1** → tick **Enable Network Adapter** → **Attached to: NAT Network** → **Name: `MCS Nat`** → **OK**. Do not add a Bridged adapter or extra adapters.

**Expected outcome:**

![Evidence 4 — VM network adapter](mcs444-part_A/a-04-vm-network-adapter.png)

*Screenshot file: `mcs444-part_A/a-04-vm-network-adapter.png`*

---

## A4. Install Windows Server — Evidence 5 and 6

**Do:**

1. Select the VM → **Start**.
2. Choose language, time/currency format and keyboard → **Next → Install now**.
3. Choose the edition **Windows Server 2022 Standard (Evaluation)** **without** "Desktop Experience". That is Server Core. (The ISO used for these screenshots was the 2025 evaluation; pick the matching edition for your ISO.)
4. Accept the licence terms → **Custom: Install Microsoft Server Operating System (advanced)**.
5. Select the unallocated virtual disk → **Next**. Wait for the copy, install and restarts. Do not interrupt.

For the difference between the two install options, see [Server Core vs Desktop Experience](https://learn.microsoft.com/en-us/windows-server/get-started/install-options-server-core-desktop-experience).

**Expected outcome — edition and target disk (no product key visible):**

![Evidence 5 — Edition and disk selection](mcs444-part_A/a-05-edition-and-disk.png)

*Screenshot file: `mcs444-part_A/a-05-edition-and-disk.png`*

![Evidence 5 (extra) — Disk selection screen](mcs444-part_A/a-05-disk-selection.png)

*Screenshot file: `mcs444-part_A/a-05-disk-selection.png`* (extra capture)

**Expected outcome — installation progress or first boot:**

![Evidence 6 — Installation progress or first boot](mcs444-part_A/a-06-install-progress.png)

*Screenshot file: `mcs444-part_A/a-06-install-progress.png`*

---

## A5. Set the Administrator password and sign in — Evidence 7

**Do:**

1. On first boot, set a strong password for the built-in `Administrator` account and store it securely (never in screenshots, the report or this repo).
2. Sign in. Use VirtualBox **Input → Keyboard → Insert Ctrl-Alt-Del** if you need to send that key combination.
3. Server Core opens a command prompt. Start PowerShell by typing:

```cmd
powershell
```

**What it does:** Server Core has no Server Manager desktop; the console is the management interface.

**Expected outcome — signed-in Server Core console (credentials hidden):**

![Evidence 7 — Server Core console after sign-in](mcs444-part_A/a-07-server-core-signed-in.png)

*Screenshot file: `mcs444-part_A/a-07-server-core-signed-in.png`*

![Evidence 7 (extra) — Login screen](mcs444-part_A/a-07-login-screen.png)

*Screenshot file: `mcs444-part_A/a-07-login-screen.png`* (extra capture)

---

## A6. Configure the static IPv4 address — Evidence 8

> [!NOTE]
> Server Core has no IPv4 Properties window, so Evidence 8 is the PowerShell equivalent showing the same values.

### Step 1 — Find the active adapter

```powershell
Get-NetAdapter | Format-Table Name,InterfaceIndex,Status,LinkSpeed,MacAddress
```

Note the `InterfaceIndex` of the adapter whose `Status` is `Up`, then store it in a variable (replace `12` with your number):

```powershell
$idx = 12
Get-NetAdapter -InterfaceIndex $idx | Format-List Name,InterfaceDescription,Status,MacAddress,LinkSpeed
```

### Step 2 — Apply the static configuration

```powershell
# 1. Stop the adapter getting its IPv4 settings from DHCP
Set-NetIPInterface -InterfaceIndex $idx -AddressFamily IPv4 -Dhcp Disabled

# 2. Remove any existing IPv4 address and default route to avoid conflicts
Get-NetIPAddress -InterfaceIndex $idx -AddressFamily IPv4 -ErrorAction SilentlyContinue |
    Remove-NetIPAddress -Confirm:$false -ErrorAction SilentlyContinue
Get-NetRoute -InterfaceIndex $idx -DestinationPrefix "0.0.0.0/0" -ErrorAction SilentlyContinue |
    Remove-NetRoute -Confirm:$false -ErrorAction SilentlyContinue

# 3. Apply the required static address, mask (/24) and default gateway
New-NetIPAddress -InterfaceIndex $idx `
    -IPAddress 192.168.10.254 `
    -PrefixLength 24 `
    -DefaultGateway 192.168.10.1

# 4. No DNS server was supplied for Part A, so leave DNS unset
Set-DnsClientServerAddress -InterfaceIndex $idx -ResetServerAddresses
```

### What the commands do

| Command | What it does | Docs |
|---|---|---|
| `Get-NetAdapter` | Lists network adapters with their index, status, speed and MAC address | [link](https://learn.microsoft.com/en-us/powershell/module/netadapter/get-netadapter) |
| `Set-NetIPInterface ... -Dhcp Disabled` | Turns DHCP off for the adapter's IPv4 settings | [link](https://learn.microsoft.com/en-us/powershell/module/nettcpip/set-netipinterface) |
| `Get-NetIPAddress` / `Remove-NetIPAddress` | Finds and removes existing IP addresses on the adapter | [Get](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress) · [Remove](https://learn.microsoft.com/en-us/powershell/module/nettcpip/remove-netipaddress) |
| `Get-NetRoute` / `Remove-NetRoute` | Finds and removes the existing default route (`0.0.0.0/0`) | [Get](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netroute) · [Remove](https://learn.microsoft.com/en-us/powershell/module/nettcpip/remove-netroute) |
| `New-NetIPAddress` | Assigns the static IP, prefix length and default gateway. `-PrefixLength 24` equals mask `255.255.255.0` | [link](https://learn.microsoft.com/en-us/powershell/module/nettcpip/new-netipaddress) |
| `Set-DnsClientServerAddress -ResetServerAddresses` | Clears manually set DNS servers (no DNS was supplied for Part A) | [link](https://learn.microsoft.com/en-us/powershell/module/dnsclient/set-dnsclientserveraddress) |

> [!NOTE]
> The gateway is **not** automatically a DNS server. If the lab later supplies DNS addresses, use `Set-DnsClientServerAddress -InterfaceIndex $idx -ServerAddresses @("DNS1","DNS2")`.

### Expected outcome and proof — Evidence 8

```powershell
Clear-Host
Get-NetIPAddress -InterfaceIndex $idx -AddressFamily IPv4 |
    Format-Table IPAddress,PrefixLength,PrefixOrigin,SuffixOrigin -AutoSize
Get-NetIPConfiguration -InterfaceIndex $idx | Format-List
Get-NetRoute -InterfaceIndex $idx -DestinationPrefix "0.0.0.0/0" |
    Format-Table DestinationPrefix,NextHop,InterfaceIndex
```

You should see address `192.168.10.254`, prefix length `24`, `PrefixOrigin` `Manual`, and default route next hop `192.168.10.1`. ([Get-NetIPConfiguration docs](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipconfiguration))

![Evidence 8 — Static IPv4 properties (PowerShell equivalent)](mcs444-part_A/a-08-static-ipv4-1.png)

*Screenshot file: `mcs444-part_A/a-08-static-ipv4-1.png`*

![Evidence 8 (extra) — Static IPv4 alternate view](mcs444-part_A/a-08-static-ipv4-2.png)

*Screenshot file: `mcs444-part_A/a-08-static-ipv4-2.png`* (extra capture)

*Caption: Evidence 8 — Static IPv4 properties. Server Core has no IPv4 Properties GUI; this PowerShell output shows the applied static IPv4 address, /24 subnet, and default gateway.*

---

## A7. Verify the configuration — Evidence 9 and 10

### Evidence 9 — `ipconfig /all`

```powershell
ipconfig /all
```

**What it does:** prints the full network configuration of every adapter ([ipconfig docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)).

**Expected outcome:** the active adapter shows IPv4 Address `192.168.10.254`, Subnet Mask `255.255.255.0`, Default Gateway `192.168.10.1`.

![Evidence 9 — ipconfig /all](mcs444-part_A/a-09-ipconfig-all.png)

*Screenshot file: `mcs444-part_A/a-09-ipconfig-all.png`*

*Caption: Evidence 9 — `ipconfig /all` output showing active adapter with 192.168.10.254 / 255.255.255.0 and gateway 192.168.10.1.*

### Evidence 10 — Gateway connectivity test

```powershell
ping 192.168.10.1
```

**What it does:** sends ICMP echo requests to the gateway to test basic reachability ([ping docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping)).

**Expected outcome:** replies from `192.168.10.1`. If it fails, **leave the failure visible in the screenshot** and explain what you investigated. A failed ping does not by itself mean Windows was installed incorrectly: it can mean a gateway mismatch, ICMP filtering or a VirtualBox NAT Network issue. See [Troubleshooting](#gateway-does-not-respond-to-ping).

![Evidence 10 — Gateway connectivity test](mcs444-part_A/a-10-ping-gateway.png)

*Screenshot file: `mcs444-part_A/a-10-ping-gateway.png`*

*Caption: Evidence 10 — Gateway connectivity test using `ping 192.168.10.1`; result shown as observed.*

---

## A8. Rename the server — Evidence 11

```powershell
Rename-Computer -NewName "MCSWS2022" -Restart
```

**What it does:** changes the computer name and restarts so the change takes effect ([Rename-Computer docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/rename-computer)).

After the restart, sign in, run `powershell`, then **prove it**:

```powershell
hostname
Get-ComputerInfo -Property CsName
```

[`hostname`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/hostname) prints the current computer name; [`Get-ComputerInfo`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-computerinfo) returns system properties, here `CsName`.

![Evidence 11 — Computer name after rename](mcs444-part_A/a-11-computer-name.png)

*Screenshot file: `mcs444-part_A/a-11-computer-name.png`*

*Caption: Evidence 11 — Computer name after rename, verified with `hostname` / `Get-ComputerInfo`.*

---

## A9. Shut down normally — Evidence 12

```powershell
Stop-Computer
```

**What it does:** shuts the server down cleanly so the virtual disk is not corrupted ([Stop-Computer docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/stop-computer)). Do not just close the VM window.

**Expected outcome:** wait until VirtualBox shows the VM as **Powered Off**, then screenshot the VM list. Do not expose passwords or private host information.

![Evidence 12 — VM powered off](mcs444-part_A/a-12-vm-powered-off.png)

*Screenshot file: `mcs444-part_A/a-12-vm-powered-off.png`*

*Caption: Evidence 12 — Final installed VM in VirtualBox, shown powered off after a normal shutdown.*

### Part A report note

> This installation is Windows Server 2022 Standard Server Core, so Server Manager, Control Panel and the IPv4 Properties GUI are unavailable. The required static IPv4 configuration was applied and verified using PowerShell. Evidence 8 is therefore a PowerShell-equivalent screenshot showing the same values: 192.168.10.254, /24 (255.255.255.0) and default gateway 192.168.10.1. No DNS server was supplied by the lab, so DNS was left unset pending instructor/Part B direction. The `.vdi`/`.vhd` disk and VM exports were not uploaded.

---

# Part B — AD DS and DNS

**Scope:** AD DS and DNS only (DHCP is excluded).

## B0. Prerequisites

- The Part A server VM, attached to `MCS Nat`, with NAT Network DHCP disabled.
- One **Windows 10/11 Pro or Enterprise** client VM on the same `MCS Nat` network. Home edition cannot join a traditional AD domain.
- **Take a VM snapshot** of the server before configuring AD DS.
- Confirm `192.168.10.254` is not used by another device.

---

## B1. Server name, static IP and DNS — Screenshot 1

**Configure:**

```powershell
Rename-Computer -NewName "MCSLAB-DC01" -Restart
```

After the restart, sign in. Find your adapter's `InterfaceIndex`:

```powershell
Get-NetAdapter
```

Apply the settings (replace `<IfIndex>` with your number, e.g. `12`):

```powershell
New-NetIPAddress -InterfaceIndex <IfIndex> -IPAddress 192.168.10.254 -PrefixLength 24 -DefaultGateway 192.168.10.1
Set-DnsClientServerAddress -InterfaceIndex <IfIndex> -ServerAddresses 192.168.10.254
```

> [!NOTE]
> If you already applied the address in Part A, `New-NetIPAddress` may report that the address already exists. That means the Part A address is still in place; the command that adds the new setting is `Set-DnsClientServerAddress`.

**What the commands do:** `Rename-Computer` sets the hostname required by the lab. `New-NetIPAddress` sets the static address and gateway. `Set-DnsClientServerAddress` points the server's DNS client at `192.168.10.254`, because AD DS relies on DNS and this server will host it ([docs](https://learn.microsoft.com/en-us/powershell/module/dnsclient/set-dnsclientserveraddress)).

**Prove it works:**

```powershell
ipconfig /all
```

You should see hostname `MCSLAB-DC01`, IPv4 `192.168.10.254`, gateway `192.168.10.1` and DNS server `192.168.10.254`.

![Screenshot 1 — hostname, static IP and DNS pointing to itself](mcs444-part_B/b-01-hostname-ip-dns.png)

*Screenshot file: `mcs444-part_B/b-01-hostname-ip-dns.png`*

---

## B2. Install the AD DS role — Screenshot 2

**Configure:**

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

**What it does:** installs the Active Directory Domain Services role and its management tools (including the Active Directory PowerShell module) ([Install-WindowsFeature docs](https://learn.microsoft.com/en-us/powershell/module/servermanager/install-windowsfeature) · [AD DS installation overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)).

**Expected outcome / proof:** the command's own output ends with a success message (`Success` = `True`, `Exit Code` = `Success`).

![Screenshot 2 — AD DS role installed](mcs444-part_B/b-02-adds-installed.png)

*Screenshot file: `mcs444-part_B/b-02-adds-installed.png`*

![Screenshot 2 (extra) — AD DS installation](mcs444-part_B/b-02-ad-install.png)

*Screenshot file: `mcs444-part_B/b-02-ad-install.png`* (extra capture)

![Screenshot 2 (extra) — AD DS installation warning](mcs444-part_B/b-02-ad-install-warning.png)

*Screenshot file: `mcs444-part_B/b-02-ad-install-warning.png`* (extra capture)

---

## B3. Promote the server to a Domain Controller — Screenshot 3

**Configure:** this creates a **new forest** with `mcslab.uog.ac.pg` as the root domain. Replace `YourStrongDSRMPassword` with a strong password and **do not include it in your report, screenshots or repository**:

```powershell
$DSRMPassword = ConvertTo-SecureString "YourStrongDSRMPassword" -AsPlainText -Force
Install-ADDSForest -DomainName "mcslab.uog.ac.pg" -DomainNetbiosName "MCSLAB" -InstallDns -SafeModeAdministratorPassword $DSRMPassword -Force
```

The server restarts automatically. After the reboot, sign in using `MCSLAB\Administrator`.

**What it does:**

| Part | Meaning |
|---|---|
| `ConvertTo-SecureString` | Converts the typed password into a `SecureString` that the promotion command accepts ([docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/convertto-securestring)) |
| `Install-ADDSForest` | Creates a new AD forest and promotes this server to its first domain controller ([docs](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/install-addsforest)) |
| `-DomainName` / `-DomainNetbiosName` | The DNS name and the short (NetBIOS) name of the domain |
| `-InstallDns` | Installs and configures the DNS Server role automatically |
| `-SafeModeAdministratorPassword` | Sets the Directory Services Restore Mode (DSRM) password used for recovery |
| `-Force` | Suppresses confirmation prompts |

> [!NOTE]
> You may see a warning that a DNS delegation cannot be created. That is expected in an isolated lab with no parent DNS zone.

> [!TIP]
> A safer way to enter the password (so it never appears in a script) is in [Suggestions](#suggestions-and-optional-improvements), S1. It does not change the result or your screenshots.

**Prove it works** (after logging in):

```powershell
Get-ADDomain
```

[`Get-ADDomain`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addomain) returns the domain's properties. Expect `DNSRoot` `mcslab.uog.ac.pg`, `NetBIOSName` `MCSLAB`, and `PDCEmulator`/`InfrastructureMaster` `MCSLAB-DC01.mcslab.uog.ac.pg`.

![Screenshot 3 — Get-ADDomain output](mcs444-part_B/b-03-get-addomain.png)

*Screenshot file: `mcs444-part_B/b-03-get-addomain.png`*

---

## B4. Configure and verify DNS — Screenshot 4

Most DNS records (the host A record and the SRV records) are created automatically during promotion. You only need to add the **reverse lookup zone** and a **PTR record**.

### Configure

```powershell
# 1. Reverse lookup zone for 192.168.10.0/24, stored in AD, secure dynamic updates
Add-DnsServerPrimaryZone -NetworkId "192.168.10.0/24" -ReplicationScope "Forest" -DynamicUpdate "Secure"

# 2. PTR record: 192.168.10.254 -> MCSLAB-DC01.mcslab.uog.ac.pg
Add-DnsServerResourceRecordPtr -ZoneName "10.168.192.in-addr.arpa" -Name "254" -PtrDomainName "MCSLAB-DC01.mcslab.uog.ac.pg"
```

| Command | What it does | Docs |
|---|---|---|
| `Add-DnsServerPrimaryZone` | Creates a primary DNS zone. With `-NetworkId` it creates the matching reverse (`in-addr.arpa`) zone. `-ReplicationScope "Forest"` stores it in AD; `-DynamicUpdate "Secure"` allows only authenticated updates | [link](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverprimaryzone) |
| `Add-DnsServerResourceRecordPtr` | Adds a PTR record so the IP address `.254` resolves back to the server's name | [link](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecordptr) |

See also the [DNS Server quickstart](https://learn.microsoft.com/en-us/windows-server/networking/dns/quickstart-install-configure-dns-server).

### Prove it works

```powershell
nslookup MCSLAB-DC01.mcslab.uog.ac.pg
nslookup 192.168.10.254
nslookup -type=SRV _ldap._tcp.dc._msdcs.mcslab.uog.ac.pg
```

[`nslookup`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup) queries DNS. The first command should return `192.168.10.254`; the second should return the name `MCSLAB-DC01.mcslab.uog.ac.pg`.

**If the third (SRV) command fails with `*** Unspecified error`**, PowerShell is interfering with the command. Use one of these methods instead (details in [Troubleshooting](#nslookup-srv-query-returns-unspecified-error)):

```powershell
# Method 1 — interactive mode (most reliable)
nslookup
```
```text
> server 192.168.10.254
> set type=SRV
> _ldap._tcp.dc._msdcs.mcslab.uog.ac.pg
> exit
```

```powershell
# Method 2 — run it through cmd
cmd /c nslookup -type=SRV _ldap._tcp.dc._msdcs.mcslab.uog.ac.pg 192.168.10.254

# Method 3 — quote the name
nslookup -type=SRV "_ldap._tcp.dc._msdcs.mcslab.uog.ac.pg" 192.168.10.254
```

**Expected outcome:**

```text
Server:  MCSLAB-DC01.mcslab.uog.ac.pg
Address: 192.168.10.254

_ldap._tcp.dc._msdcs.mcslab.uog.ac.pg  SRV service location:
          priority       = 0
          weight         = 100
          port           = 389
          svr hostname   = mcslab-dc01.mcslab.uog.ac.pg
mcslab-dc01.mcslab.uog.ac.pg  internet address = 192.168.10.254
```

`port = 389` (LDAP) and the server hostname resolving to `MCSLAB-DC01` show the AD service records are working.

![Screenshot 4 — reverse zone creation and nslookup results](mcs444-part_B/b-04-dns-zone-and-nslookup.png)

*Screenshot file: `mcs444-part_B/b-04-dns-zone-and-nslookup.png`*

---

## B5. Create OUs, users and a security group — Screenshot 5

### Configure

```powershell
# 1. Organizational Units
$OUs = @("MCSLAB-Student", "MCSLAB-Lecturers", "MCSLAB-IT", "MCSLAB-Computer")
foreach ($OU in $OUs) {
    New-ADOrganizationalUnit -Name $OU -Path "DC=mcslab,DC=uog,DC=ac,DC=pg"
}

# 2. Users with a temporary password that must be changed at first logon
$Password = ConvertTo-SecureString "TempPassword123!" -AsPlainText -Force

New-ADUser -Name "student01" -Path "OU=MCSLAB-Student,DC=mcslab,DC=uog,DC=ac,DC=pg" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true
New-ADUser -Name "lecturer01" -Path "OU=MCSLAB-Lecturers,DC=mcslab,DC=uog,DC=ac,DC=pg" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true

# 3. Global Security group, then add student01 to it
New-ADGroup -Name "MCS444LAB-Students" -GroupScope Global -GroupCategory Security -Path "OU=MCSLAB-Student,DC=mcslab,DC=uog,DC=ac,DC=pg"
Add-ADGroupMember -Identity "MCS444LAB-Students" -Members "student01"
```

`TempPassword123!` is a lab placeholder; do not reuse it anywhere real. Do **not** add anyone to *Domain Admins*.

| Command | What it does | Docs |
|---|---|---|
| `New-ADOrganizationalUnit` | Creates an OU, a container used to organise and delegate AD objects | [link](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adorganizationalunit) |
| `New-ADUser` | Creates a user account. `-ChangePasswordAtLogon` forces a new password at first sign-in | [link](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser) |
| `New-ADGroup` | Creates a group; *Global* scope + *Security* category can be used to assign permissions | [link](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adgroup) |
| `Add-ADGroupMember` | Adds users to a group | [link](https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember) |

### Prove it works

```powershell
Get-ADOrganizationalUnit -Filter *
Get-ADGroupMember -Identity "MCS444LAB-Students"
```

Expected: the four `MCSLAB-*` OUs are listed (plus the built-in *Domain Controllers* OU), and the group's members include `student01`. Docs: [Get-ADOrganizationalUnit](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adorganizationalunit) · [Get-ADGroupMember](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adgroupmember).

![Screenshot 5 — OU structure and group membership](mcs444-part_B/b-05-ous-and-group-1.png)

*Screenshot file: `mcs444-part_B/b-05-ous-and-group-1.png`*

![Screenshot 5 (extra) — OU/group alternate view](mcs444-part_B/b-05-ous-and-group-2.png)

*Screenshot file: `mcs444-part_B/b-05-ous-and-group-2.png`* (extra capture)

---

## B6. Join a Windows client to the domain — Screenshot 6

Perform these steps on the **Windows 10/11 Pro** client VM (same `MCS Nat` network).

### Configure

1. Configure the client network (replace `<ClientIfIndex>` with the client adapter's `InterfaceIndex`; find it with `Get-NetAdapter`):

```powershell
New-NetIPAddress -InterfaceIndex <ClientIfIndex> -IPAddress 192.168.10.10 -PrefixLength 24 -DefaultGateway 192.168.10.1
Set-DnsClientServerAddress -InterfaceIndex <ClientIfIndex> -ServerAddresses 192.168.10.254
```

2. Join the domain (enter the `MCSLAB\Administrator` credentials when prompted):

```powershell
Add-Computer -DomainName "mcslab.uog.ac.pg" -Credential (Get-Credential) -Restart
```

3. After the restart, sign in as `MCSLAB\student01`. Because `-ChangePasswordAtLogon` was set, Windows asks you to set a new password the first time.

**What it does:** the first two commands give the client a static address and make the **domain controller its DNS server**, which is how it finds the domain. [`Add-Computer`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer) joins the machine to the domain and creates its computer account, and [`Get-Credential`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-credential) prompts securely for the account that authorises the join.

### Prove it works

On the client, in **Command Prompt**:

```cmd
whoami
echo %USERDNSDOMAIN%
```

([`whoami` docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami).) In PowerShell the equivalent of the second command is `$env:USERDNSDOMAIN`.

Expected: `mcslab\student01` and `MCSLAB.UOG.AC.PG`.

![Screenshot 6 — whoami and USERDNSDOMAIN on the client](mcs444-part_B/b-06-client-whoami.png)

*Screenshot file: `mcs444-part_B/b-06-client-whoami.png`*

---

## B7. Final verification — Screenshot 7

Run on the **domain controller**:

```powershell
Get-ADDomain
dcdiag /test:dns
Resolve-DnsName -Name "MCSLAB-DC01.mcslab.uog.ac.pg"
```

| Command | What it demonstrates | Docs |
|---|---|---|
| `Get-ADDomain` | The AD domain exists and is running, with the expected DNS root, NetBIOS name and role holders | [link](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addomain) |
| `dcdiag /test:dns` | Runs the domain controller diagnostic tool's DNS tests; expect "passed" results for the DNS sub-tests | [link](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dcdiag) |
| `Resolve-DnsName` | PowerShell-native DNS lookup; should return `192.168.10.254` | [link](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname) |

For the report, explain in one sentence each what the outputs prove: IP/DNS settings are correct, names and SRV records resolve, the domain is healthy, and the client authenticated against the domain.

![Screenshot 7 — Get-ADDomain and dcdiag /test:dns](mcs444-part_B/b-07-final-verification-1.png)

*Screenshot file: `mcs444-part_B/b-07-final-verification-1.png`*

![Screenshot 7 (extra) — Final verification alternate view](mcs444-part_B/b-07-final-verification-2.png)

*Screenshot file: `mcs444-part_B/b-07-final-verification-2.png`* (extra capture)

---

# Troubleshooting

Issues covered by the lab sheets and the guidance used to build this walkthrough.

## Part A

### 64-bit Windows option is missing in VirtualBox
Confirm hardware virtualization (Intel VT-x / AMD-V) is enabled in the computer's firmware (BIOS/UEFI), and that the host supports the VirtualBox release you installed.

### VM cannot boot from the ISO
Check **Settings → Storage** and the VM's optical drive, and attach the correct Windows Server ISO.

### VM is very slow
Close unnecessary host applications, check the RAM/CPU you allocated, and check free host disk space. Don't allocate so much memory that the host becomes unstable.

### No Server Manager, Control Panel or IPv4 Properties window
Expected on Server Core. Use PowerShell (this guide) or [`sconfig`](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig). Use the PowerShell output as the equivalent evidence and say so in your report. Don't install the GUI. If your instructor requires the GUI window, ask for an exception or clarification.

### IP address conflict
Make sure `192.168.10.254` isn't assigned to another device (including a DHCP lease on the NAT Network). Ask the instructor before changing the required address.

### Gateway does not respond to ping
Run these and check the output:

```powershell
Get-NetIPConfiguration -InterfaceIndex $idx
Get-NetRoute -InterfaceIndex $idx -DestinationPrefix "0.0.0.0/0"
```

Then:

- Check that `MCS Nat` really uses `192.168.10.0/24` and note the gateway VirtualBox actually uses. If it conflicts with the supplied gateway `192.168.10.1`, document it and ask the instructor. Don't silently substitute another address.
- Remember ICMP can be blocked even when other connectivity works. Document the result either way.
- If the **client** can't ping the **server**, Windows Firewall may be blocking inbound ICMP. Enable only the echo rule (don't turn the firewall off):
  ```powershell
  Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
  ```
  ([docs](https://learn.microsoft.com/en-us/powershell/module/netsecurity/enable-netfirewallrule))

### Windows reports limited connectivity
Continue with the verification steps and investigate the NAT Network gateway configuration (as above).

### No DNS resolution (Part A)
Verify a valid DNS server is configured and reachable. The gateway and DNS server are different roles unless explicitly configured to be the same. In Part A no DNS was supplied, so unset DNS is expected.

### Forgot the Administrator password
Use approved recovery procedures for the lab VM. Don't share credentials or use another student's account.

## Part B

### New-NetIPAddress says the address already exists
You already set the address in Part A. Carry on with `Set-DnsClientServerAddress`, which is the change Part B needs.

### nslookup SRV query returns Unspecified error
The error was reported when running the SRV query directly in PowerShell; the three fixes below all avoid PowerShell's handling of the command line. The records themselves are normally fine.

1. **Interactive mode (recommended):** run `nslookup`, then at the `>` prompt type `server 192.168.10.254`, `set type=SRV`, then `_ldap._tcp.dc._msdcs.mcslab.uog.ac.pg`. Type `exit` to quit.
2. **Through cmd:** `cmd /c nslookup -type=SRV _ldap._tcp.dc._msdcs.mcslab.uog.ac.pg 192.168.10.254`
3. **Quote the name:** `nslookup -type=SRV "_ldap._tcp.dc._msdcs.mcslab.uog.ac.pg" 192.168.10.254`

If it still fails with all three, test without `nslookup`:

```powershell
Resolve-DnsName -Name "_ldap._tcp.dc._msdcs.mcslab.uog.ac.pg" -Type SRV -Server 192.168.10.254
dcdiag /test:dns
```

### Domain join fails
Work through these **in order** (the lab sheet's order):

1. **Client DNS first:** it must be `192.168.10.254`. `nslookup mcslab.uog.ac.pg` must return domain information.
2. **Network reachability:** the client must be able to reach `192.168.10.254` (`ping 192.168.10.254` or `Test-Connection 192.168.10.254`).
3. **Time synchronisation:** the client and DC clocks must be close together (Kerberos is time-sensitive).
4. **Credentials:** use `MCSLAB\Administrator` (or another authorised domain account).
5. **Firewall settings:** check what is blocking, and fix the specific rule. Never disable security controls permanently just to make a test pass.

### Client is Windows Home
Windows Home can't join a traditional AD domain. Use Windows 10/11 **Pro** or **Enterprise**.

### The DHCP service hands out addresses on the NAT Network
Disable DHCP on `MCS Nat` and use static addresses only. This lab excludes DHCP.

---

# Suggestions and optional improvements

> [!NOTE]
> Nothing in this section is required, and **none of it changes the steps used to produce the screenshots above**. These are alternatives and extras you can adopt, ideally after you have captured your evidence.

### S1. Enter passwords without typing them into a script
Typing a password inside a command leaves it in your console history and screen. Prompt for it instead:

```powershell
# DSRM password for Install-ADDSForest (replaces the ConvertTo-SecureString line in B3)
$DSRMPassword = Read-Host -Prompt "Enter DSRM password" -AsSecureString

# Temporary password for lab users (replaces the ConvertTo-SecureString line in B5)
$Password = Read-Host -Prompt "Temporary password for lab users" -AsSecureString
```

[`Read-Host -AsSecureString` docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/read-host). The rest of each command stays the same.

### S2. Set the sign-in name explicitly when creating users
`New-ADUser` normally derives the sign-in name (`SamAccountName`) from `-Name`. Being explicit avoids surprises:

```powershell
New-ADUser -Name "student01" -SamAccountName "student01" -Path "OU=MCSLAB-Student,DC=mcslab,DC=uog,DC=ac,DC=pg" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true
```

### S3. Client machine: disable DHCP and use the lab name
The lab design table names the client `MCSLAB-C01`. Before B6:

```powershell
Set-NetIPInterface -InterfaceIndex <ClientIfIndex> -AddressFamily IPv4 -Dhcp Disabled
Rename-Computer -NewName "MCSLAB-C01" -Restart
```

### S4. Extra proof commands
These give additional evidence and are safe, read-only checks:

| After step | Command | What it shows |
|---|---|---|
| B2 | `Get-WindowsFeature AD-Domain-Services` | The role shows `[X]` (installed) |
| B4 | `Get-DnsServerZone` | Forward and reverse zones exist, with `DynamicUpdate` settings |
| B4 | `Get-DnsServerResourceRecord -ZoneName "10.168.192.in-addr.arpa"` | The `254` PTR record |
| B5 | `Get-ADUser -Filter * -SearchBase "OU=MCSLAB-Student,DC=mcslab,DC=uog,DC=ac,DC=pg"` | `student01` exists in the Students OU |
| B6 (client) | `Test-Connection 192.168.10.254` and `nslookup mcslab.uog.ac.pg` | The client reaches the DC and resolves the domain *before* joining |
| B6 (server) | `Get-ADComputer -Filter * \| Format-Table Name,DistinguishedName` | The client's computer account appears in the *Computers* container |

To move the client into the lab OU afterwards (the lab sheet says this is optional):

```powershell
Get-ADComputer -Identity "MCSLAB-C01" | Move-ADObject -TargetPath "OU=MCSLAB-Computer,DC=mcslab,DC=uog,DC=ac,DC=pg"
```

### S5. Dry-run the promotion first
Before `Install-ADDSForest`, test the prerequisites without changing anything ([docs](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/test-addsforestinstallation)):

```powershell
Test-ADDSForestInstallation -DomainName "mcslab.uog.ac.pg" -DomainNetbiosName "MCSLAB" -InstallDns -SafeModeAdministratorPassword $DSRMPassword
```

### S6. Command-line alternatives for the VirtualBox steps
`VBoxManage.exe` is in the VirtualBox install folder (for example `C:\Program Files\Oracle\VirtualBox`) and is usually not on your PATH. See the [VirtualBox User Manual](https://www.virtualbox.org/manual/).

```powershell
# A1 — create the NAT Network (DHCP off)
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" natnetwork add --netname "MCS Nat" --network "192.168.10.0/24" --enable --dhcp off

# A3 — attach Adapter 1 of the VM to it
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifyvm "MCS444-WindowsServer202x" --nic1 natnetwork --nat-network1 "MCS Nat"

# Check the result
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list natnets
```

### S7. `sconfig` for basic Server Core settings
[`sconfig`](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig) is a built-in text menu that can set the computer name, network settings and updates as an alternative to the PowerShell commands.

---

# Real-world deployment notes

This is a **lab** design: one server, one forest, an isolated virtual network and example names. Before reusing any of it for real, review the points below. For attack-resistance controls, see [Part C — Security hardening](#part-c--security-hardening). The Microsoft guide [Best Practices for Securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory) is the main reference.

| Area | In this lab | For a live environment |
|---|---|---|
| **Domain name** | `mcslab.uog.ac.pg` is an example namespace (not the university's real domain) | Choose the namespace deliberately, ideally a subdomain of a DNS name your organisation owns. Don't use someone else's domain or an unregistered one. See [Selecting the forest root domain](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/selecting-the-forest-root-domain) |
| **Passwords** | Placeholders typed in commands | Never store plaintext passwords in scripts or repos. Use [S1](#s1-enter-passwords-without-typing-them-into-a-script), unique random initial passwords per user, and a secrets vault for the DSRM password |
| **Number of DCs** | One | At least **two** domain controllers, so one failure doesn't stop logins and DNS. With two or more DCs, DC DNS settings are usually pointed at a partner DC first and itself second, rather than only at itself |
| **Network** | VirtualBox NAT Network, gateway `192.168.10.1` | Real subnets/VLANs and a real router or firewall. Reserve DC addresses outside any DHCP scope. Plan IP addressing and AD sites first |
| **Internet name resolution** | No DNS forwarders (isolated) | Configure DNS forwarders (or root hints) so clients can resolve external names, e.g. [`Add-DnsServerForwarder`](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverforwarder) |
| **Promotion** | `Install-ADDSForest ... -Force` | Run [S5](#s5-dry-run-the-promotion-first) first, review the prerequisites report, and set forest/domain functional levels deliberately instead of relying on defaults |
| **Administrator account** | Built-in `Administrator` used for everything | Use it only for emergencies. Give admins separate least-privilege accounts and never use everyday accounts on DCs |
| **OU and group design** | Flat OUs, group stored inside the Students OU | Design OUs around delegation and Group Policy, with a naming convention. Use a delegated service account (not a Domain Admin) to join computers, ideally with `Add-Computer -OUPath` so machines land in the right OU |
| **Time** | Defaults | Make sure the domain has a reliable time source (the PDC emulator should sync from a trusted source). See [`w32tm`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/w32tm) |
| **Firewall** | Default Windows Firewall; ICMP echo enabled for testing | Keep the firewall on and open only the required AD/DNS ports. See [service overview and network port requirements](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements) |
| **Backups and snapshots** | VM snapshot before AD DS (fine for a throwaway lab) | Don't use VM snapshot rollback as a DC backup: reverting a DC can cause replication problems unless the hypervisor supports VM-GenerationID safeguards. Take regular system-state backups and test restores. See [AD DS virtualization](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/introduction-to-active-directory-domain-services-ad-ds-virtualization-level-100) |
| **Licensing and updates** | Evaluation ISO | Use properly licensed media, keep servers patched, and plan monitoring and auditing |
| **Publishing** | Screenshots in a public repo | Remove real hostnames, IPs, usernames, licence data and anything that reveals a real network |

> [!WARNING]
> Don't point production machines at a lab DC, and don't reuse lab passwords. Treat the Domain Controller as the most sensitive server in the organisation.

---

# Part C — Security hardening

This section lists controls that make the build harder to attack. It is **separate from Parts A and B**: nothing here was used to produce your screenshots.

> [!IMPORTANT]
> **No single setting stops "all attacks".** Real protection is layered: patching, least privilege, secure protocols, monitoring and recovery. The tables below group controls by the common attack paths against an Active Directory environment, using [MITRE ATT&CK](https://attack.mitre.org/) technique IDs so you can research each one. This is defensive guidance for systems you own or are authorised to administer.

> [!WARNING]
> **Apply hardening only after all your evidence is captured**, and take a VM snapshot first (lab only; see the snapshot warning in the real-world notes). Some controls change behaviour (for example ICMP, NTLM, signing) and can break your lab steps or make verification commands fail.

### Lab suitability key

| Rating | Meaning |
|---|---|
| ✅ **Lab-friendly** | Works in this single-DC, isolated VirtualBox lab and is safe to practise |
| ⚠️ **Lab with caution** | Works, but can break lab behaviour, needs extra VMs/resources, or is hard to undo. Read the note first |
| 🏢 **Live only** | Needs infrastructure the lab doesn't have (second DC, SIEM, separate admin hosts, real network), so you can read about it but not meaningfully test it here |

---

## C1. Foundation: keep the DC small, patched and protected

| Control | Defends against | How | Rating | Note |
|---|---|---|---|---|
| **Minimal DC role (Server Core)** | Smaller attack surface; fewer exploitable components | Already done: Server Core, no browser, no email, no extra roles or software on the DC | ✅ | Keep the DC dedicated to AD DS/DNS. [Securing domain controllers against attack](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/securing-domain-controllers-against-attack) |
| **Install security updates** | Exploitation of known vulnerabilities (many AD attacks abuse unpatched flaws) | `sconfig` → download and install updates, or Windows Update | ⚠️ | Works if the NAT Network has internet access, but updates take time, disk space and restarts |
| **Defender Antivirus on and current** | Commodity malware, ransomware | `Get-MpComputerStatus \| Select AMServiceEnabled,RealTimeProtectionEnabled,AntivirusSignatureLastUpdated` ([docs](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus)) | ✅ | Signature updates need internet |
| **Windows Firewall stays ON for all profiles** | Network-based attacks and lateral movement | `Get-NetFirewallProfile \| Select Name,Enabled`; fix with `Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True` ([docs](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile)) | ✅ | Never disable it to "make something work"; add the specific rule |
| **Disable the Print Spooler on the DC** | Print-spooler abuse and forced-authentication tricks against DCs (T1187, T1068) | `Stop-Service Spooler; Set-Service Spooler -StartupType Disabled` | ✅ | A DC doesn't need to print |
| **Disable SMBv1** | Legacy-protocol exploits | `Get-SmbServerConfiguration \| Select EnableSMB1Protocol`; if `True`: `Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force` ([docs](https://learn.microsoft.com/en-us/powershell/module/smbshare/set-smbserverconfiguration)) | ✅ | Usually already off on a fresh Server 2022 install; verify |
| **Security baseline** | Insecure default settings | Apply the [Microsoft Security Compliance Toolkit](https://www.microsoft.com/en-us/download/details.aspx?id=55319) baselines or a [CIS Benchmark](https://www.cisecurity.org/cis-benchmarks) | ⚠️ | Baselines are strict and can break lab behaviour. Test on a snapshot copy, import settings one at a time |
| **Protect the VM disk and host** | Theft or copying of `.vdi` files, which contain the whole AD database | Keep VM files in a restricted folder, encrypt the host drive, never upload `.vdi`/`.vhd` | ✅ | In production the equivalent is hypervisor hardening, restricted console access and encrypted storage |

---

## C2. Accounts and privileges (credential theft, privilege escalation)

| Control | Defends against | How | Rating | Note |
|---|---|---|---|---|
| **Don't use Domain Admin for daily work; keep privileged groups tiny** | Abuse of valid accounts and privilege escalation (T1078) | Review: `Get-ADGroupMember "Domain Admins"` and `Get-ADGroupMember "Enterprise Admins"` | ✅ | Use a separate admin account for admin tasks. [Least-privilege administrative models](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/implementing-least-privilege-administrative-models) |
| **Mark admin accounts "sensitive and cannot be delegated"** | Delegation abuse | `Set-ADUser -Identity <adminaccount> -AccountNotDelegated $true` | ✅ | Apply to admin accounts, not `student01` |
| **Strong password and lockout policy** | Brute force and password spraying (T1110) | `Set-ADDefaultDomainPasswordPolicy -Identity mcslab.uog.ac.pg -MinPasswordLength 14 -ComplexityEnabled $true -LockoutThreshold 5 -LockoutDuration 00:30:00 -LockoutObservationWindow 00:30:00` ([docs](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-addefaultdomainpasswordpolicy)) | ✅ | Long passphrases beat complexity rules; see [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html). Lockout can lock *you* out of lab accounts if you mistype |
| **Stricter policy for admins** | Same, for high-value accounts | Fine-grained password policy: [`New-ADFineGrainedPasswordPolicy`](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adfinegrainedpasswordpolicy) | ✅ | Optional extra practice |
| **Protected Users group for admin accounts** | Credential theft and pass-the-hash (T1550.002) | `Add-ADGroupMember -Identity "Protected Users" -Members <adminaccount>` ([docs](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group)) | ⚠️ | Members can't use NTLM and have no cached sign-in, so they must reach a DC. **Don't add `student01`, `lecturer01` or the account you rely on for lab sign-in** |
| **Windows LAPS (unique local admin password per computer)** | Lateral movement using a shared local Administrator password (T1550.002, T1078.003) | Update the schema with `Update-LapsADSchema`, grant computers permission with `Set-LapsADComputerSelfPermission`, then configure policy. See [Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) and [LAPS with Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-scenarios-windows-server-active-directory) | ⚠️ | Needs a current-patched Win 10/11 client or Server 2022 (April 2023 update or later). **The schema extension can't be undone**, so snapshot first. Windows LAPS can also manage the DC's DSRM password |
| **Group Managed Service Accounts (gMSA) for services** | Kerberoasting of service-account passwords (T1558.003) | Create a KDS root key then a gMSA ([overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview)) | ⚠️ | gMSAs need a KDS root key. In a **single-DC lab only**, `Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))` skips the normal ~10 hour wait; never do that in production |
| **Limit who can create computer accounts** | Rogue machine accounts used in privilege-escalation chains | `Set-ADDomain -Identity mcslab.uog.ac.pg -Replace @{"ms-DS-MachineAccountQuota"="0"}` ([docs](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-addomain)) | ✅ | By default any authenticated user can join several computers. Do this **after B6**; afterwards only delegated admins can join machines |
| **Audit delegation settings** | Delegation abuse | `Get-ADComputer -Filter {TrustedForDelegation -eq $true} -Properties TrustedForDelegation` | ✅ | Domain controllers legitimately appear in the list; anything else deserves investigation |
| **Restrict replication rights** | DCSync-style credential dumping (T1003.006) | Review who holds "Replicating Directory Changes (All)" on the domain object; only DCs and a few admins should | ⚠️ | Easy to review in the lab; the point is visible only with auditing (see C5) |
| **Rotate the `krbtgt` password (twice, with replication in between)** | Forged Kerberos tickets, "Golden Ticket" (T1558.001) | Microsoft-recommended procedure; use a tested script | 🏢 | Meaningful where multiple DCs replicate. You can read about it in the lab but there's nothing to wait for |
| **Tiered administration and Privileged Access Workstations** | Credential exposure on everyday machines | Separate admin tiers and dedicated admin hosts | 🏢 | Needs separate machines and an admin model; not practical on one DC and one client |

---

## C3. Authentication protocols and name resolution (relay, poisoning, downgrade)

| Control | Defends against | How | Rating | Note |
|---|---|---|---|---|
| **Disable LLMNR** | Name-resolution poisoning and credential capture (T1557.001) | Group Policy *Turn off multicast name resolution*. On Server Core with the GroupPolicy module: `Install-WindowsFeature GPMC`, `New-GPO -Name "Hardening-Disable-LLMNR" \| New-GPLink -Target "DC=mcslab,DC=uog,DC=ac,DC=pg"`, then `Set-GPRegistryValue -Name "Hardening-Disable-LLMNR" -Key "HKLM\Software\Policies\Microsoft\Windows NT\DNSClient" -ValueName "EnableMulticast" -Type DWord -Value 0` ([New-GPO docs](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/new-gpo)) | ✅ | Run `gpupdate /force` on the client to see it apply |
| **Disable NetBIOS over TCP/IP** | NBT-NS poisoning (T1557.001) | Turn it off per adapter or via DHCP options | ⚠️ | With static addressing you set it per adapter; test name resolution afterwards |
| **Require SMB signing** | SMB relay and tampering (T1557) | `Get-SmbServerConfiguration \| Select RequireSecuritySignature`; enforce with `Set-SmbServerConfiguration -RequireSecuritySignature $true -Force` | ✅ | Domain controllers normally already require signing via the default Domain Controllers policy; verify |
| **Require LDAP signing and channel binding** | LDAP relay and man-in-the-middle | Group Policy *Domain controller: LDAP server signing requirements* = Require signing, plus channel binding. See [enable LDAP signing](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/enable-ldap-signing-in-windows-server) | ⚠️ | Can break older tools or non-Windows LDAP clients. In a real network, audit first (event 2889 lists clients that don't sign) |
| **Reduce and restrict NTLM** | NTLM relay and pass-the-hash | Start with *audit* mode: *Network security: Restrict NTLM: Audit NTLM authentication in this domain* ([docs](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/network-security-restrict-ntlm-incoming-ntlm-traffic)) | ⚠️ | **Audit only in the lab.** Blocking NTLM can stop the domain join or sign-in. Enforce only after you know what depends on it |
| **Prefer Kerberos AES, avoid RC4/DES** | Offline cracking of Kerberos tickets (T1558.003) | Group Policy *Network security: Configure encryption types allowed for Kerberos* | ⚠️ | Safe with modern Windows; older systems may fail |
| **Never store passwords in scripts, Group Policy Preferences or SYSVOL** | Credential harvesting from shared folders | Use LAPS/gMSA and secure prompts ([S1](#s1-enter-passwords-without-typing-them-into-a-script)) | ✅ | A habit, easy to practise |

---

## C4. Network, DNS and remote access

| Control | Defends against | How | Rating | Note |
|---|---|---|---|---|
| **Restrict DNS zone transfers** | Reconnaissance: a zone transfer reveals your hosts (T1590, T1018) | `Set-DnsServerPrimaryZone -Name "mcslab.uog.ac.pg" -SecureSecondaries NoTransfer` and the same for `10.168.192.in-addr.arpa` ([docs](https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone)) | ✅ | A second DNS server would need to be allowed explicitly |
| **Secure dynamic updates only** | Spoofed or unauthorised DNS record changes | Already set on the reverse zone in B4; check with `Get-DnsServerZone \| Select ZoneName,DynamicUpdate` | ✅ | Should read `Secure` for the AD-integrated zones |
| **Limit remote management** | Brute force and exploitation of RDP/WinRM | Manage Server Core via PowerShell remoting from an admin host; use firewall rules limited to admin IPs; never expose management ports to the internet | ⚠️ | In the lab you use the VirtualBox console, so there's little to restrict |
| **Segment the network and block internet access from DCs** | Command-and-control, lateral movement, data exfiltration | Separate VLANs/firewalls for DCs, servers and clients; DCs reach only what they need | 🏢 | The lab's single NAT Network has no segments to separate (and the DC may need internet for updates) |
| **Don't open ICMP/other ports "just in case"** | Reconnaissance | Keep only the rules you need; the ICMP echo rule in Troubleshooting is for testing | ⚠️ | If you *disable* ICMP again, `ping` evidence will fail. Do it after screenshots |
| **Reliable time source** | Kerberos failures; time-based attacks and log confusion | PDC emulator syncs with a trusted source; check `w32tm /query /status` | ⚠️ | Lab VMs often sync from the host; behaviour varies |

---

## C5. Monitoring and detection

| Control | Defends against | How | Rating | Note |
|---|---|---|---|---|
| **Advanced audit policy** | Attacks going unnoticed | Enable key subcategories, for example: `auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable /failure:enable`, and likewise *Kerberos Service Ticket Operations*, *User Account Management*, *Security Group Management*, *Directory Service Changes*, *Logon* and *Account Lockout*. Check with `auditpol /get /category:*` ([auditpol](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) · [advanced auditing](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-auditing)) | ✅ | Increases log volume on a small VM disk |
| **Watch the important events** | Detection of brute force, Kerberoasting, DCSync, privilege changes | See the list below and [Events to monitor](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor) | ✅ | You can view them with `Get-WinEvent` in the lab |
| **Forward logs to a SIEM** | Attackers deleting local logs; correlation across hosts | Send Security logs to a central collector (for example Wazuh or another SIEM) | 🏢 | Needs another VM and resources. Worth building as a separate project |
| **Alert on log clearing** | Covering tracks (T1070.001) | Event ID 1102 (Security log cleared) | ✅ | Easy to test safely in the lab |

**Events worth knowing:** 4624 (successful logon), 4625 (failed logon), 4740 (account locked out), 4720 (user created), 4728/4732/4756 (member added to a group), 4768/4769 (Kerberos ticket requests; many service-ticket requests or RC4 tickets can indicate Kerberoasting), 4662 (directory object accessed, used to spot DCSync), 1102 (audit log cleared).

---

## C6. Resilience (ransomware and destructive attacks)

| Control | Defends against | How | Rating | Note |
|---|---|---|---|---|
| **AD Recycle Bin** | Accidental or malicious object deletion | `Enable-ADOptionalFeature -Identity 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target 'mcslab.uog.ac.pg'` ([docs](https://learn.microsoft.com/en-us/powershell/module/activedirectory/enable-adoptionalfeature)) | ✅ | **Irreversible** once enabled; fine for a lab you can rebuild |
| **OUs protected from accidental deletion** | Mass deletion mistakes | `Get-ADOrganizationalUnit -Filter * -Properties ProtectedFromAccidentalDeletion \| Format-Table Name,ProtectedFromAccidentalDeletion` | ✅ | OUs created with `New-ADOrganizationalUnit` are normally protected by default; verify |
| **Regular system-state backups** | Ransomware, corruption, failed changes | `Install-WindowsFeature Windows-Server-Backup`, then `wbadmin start systemstatebackup -backuptarget:<drive>:` ([docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin-start-systemstatebackup)) | ⚠️ | Needs a separate virtual disk as the backup target. In production, also keep offline or immutable copies and **test restores** |
| **A second domain controller** | Single point of failure, easier recovery | Add another DC to the domain | 🏢 | Possible in a lab but needs another VM; not required here |
| **Protect and record the DSRM password** | Locked-out recovery; abuse of DSRM | Store it in a vault, or let Windows LAPS manage it on 2019+ DCs | ✅ | Never write it in the report or repo |
| **Documented recovery plan** | Slow, panicked recovery | Written runbook: who, what, in which order, tested | 🏢 | Real organisations only, but a good report section |

---

## C7. Additional real-world controls (hybrid identity, Zero Trust, endpoints)

| Control | Defends against | How | Rating | Note |
|---|---|---|---|---|
| **MFA for all admin and remote access** | Credential theft and phishing (T1078, T1556) | Require MFA on VPN, RDP gateways and cloud admin portals; use phishing-resistant methods (FIDO2/Windows Hello) | 🏢 | Needs an identity provider (Entra ID/Azure AD or similar). Not testable in an isolated lab DC |
| **Conditional Access / Zero Trust** | Untrusted devices and locations accessing resources | Policies that require compliant/managed devices, trusted locations and MFA | 🏢 | Requires cloud identity and device management (Intune/MDM) |
| **Privileged Access Management (PAM)** | Standing admin rights | Just-in-time elevation, approval workflows, session recording | 🏢 | Needs a PAM solution; overkill for a lab but important in production |
| **EDR/XDR on endpoints** | Malware, ransomware, living-off-the-land | Deploy EDR with tamper protection; integrate with SIEM | 🏢 | Needs licensing and a management console |
| **Application control (WDAC/AppLocker)** | Untrusted code execution (T1204, T1059) | Enforce allowed-application policies on clients and servers | ⚠️ | Can be tested in the lab but may block lab tools; start in audit mode |
| **Device encryption (BitLocker)** | Data theft from lost/stolen machines | Encrypt OS and data volumes; store recovery keys in AD/Entra | ⚠️ | Works on VMs with a virtual TPM; adds setup complexity |
| **Secure DNS (DoH/DoT, DNSSEC where applicable)** | DNS hijacking and poisoning | Use trusted resolvers; enable DNSSEC validation for public zones | ⚠️ | Internal AD DNS doesn't use DoH; focus on protecting client queries to the internet |
| **Email and phishing defences** | Initial access via phishing (T1566) | Anti-phishing, safe links/attachments, user training, reporting button | 🏢 | Outside the scope of a DC build but part of "all attacks" |
| **Network segmentation and micro-segmentation** | Lateral movement (T1021, T1570) | Separate DCs, servers, clients, and management into VLANs/zones with firewall rules | 🏢 | The lab has a single NAT Network; nothing to segment |
| **Vulnerability management and patching cadence** | Exploitation of known flaws | Regular scanning, prioritised patching, change windows | 🏢 | Process rather than a single setting; lab can practise with `sconfig` |

## C8. Lab vs live note for the above

Controls rated **🏢 Live only** cannot be meaningfully tested in this single-DC VirtualBox lab because they need cloud identity, extra VMs, licensing or a real network. They are listed so you know what a real deployment still needs beyond this build. Controls rated **⚠️ Lab with caution** can be tried on a snapshot but may break lab steps. Controls rated **✅ Lab-friendly** are safe to practise here.

---

## C9. Summary: what to try in the lab and what to leave alone

**Good to practise in this lab (after evidence is captured, on a snapshot):**
- Verify Defender and the firewall; disable the Print Spooler; confirm SMBv1 is off and SMB signing is required.
- Password and lockout policy; `MachineAccountQuota` = 0 (after B6).
- Restrict DNS zone transfers; check secure dynamic updates.
- Advanced audit policy and reading the key events with `Get-WinEvent`.
- Disable LLMNR with a GPO and watch it apply on the client.
- Enable the AD Recycle Bin; confirm OUs are protected.

**Works but handle with care (could break lab steps or is hard to undo):**
- Protected Users (only a dedicated test admin account, never the accounts you sign in with).
- Windows LAPS (permanent schema change), gMSA (needs the KDS root key shortcut, lab only).
- LDAP signing/channel binding, NTLM restrictions (audit first), security baselines.
- Disabling ICMP or tightening firewall rules (breaks `ping` evidence).
- System-state backup (needs a second virtual disk).

**Live environments only (not meaningful in a single-DC lab):**
- Second DC, `krbtgt` rotation procedure, tiered administration and PAWs.
- Network segmentation and internet blocking for DCs, SIEM log forwarding.
- Offline/immutable backups, tested recovery plan, hypervisor and physical hardening.

---

# Screenshot checklist

Screenshots are stored in the `mcs444-part_A/` and `mcs444-part_B/` subfolders with the names below; the images above reference those paths.

| # | File | Shows |
|---|---|---|
| A-1 | `mcs444-part_A/a-01-virtualbox-and-iso.png` | VirtualBox installed and ISO available |
| A-2 | `mcs444-part_A/a-02-mca-nat-network.png` | `MCS Nat` network configuration |
| A-3 | `mcs444-part_A/a-03-vm-configuration.png` | VM name, RAM, CPU, disk |
| A-4 | `mcs444-part_A/a-04-vm-network-adapter.png` | Adapter 1 on NAT Network `MCS Nat` |
| A-5 | `mcs444-part_A/a-05-edition-and-disk.png` | Edition and disk selection |
| A-6 | `mcs444-part_A/a-06-install-progress.png` | Installation progress / first boot |
| A-7 | `mcs444-part_A/a-07-server-core-signed-in.png` | Signed-in Server Core console |
| A-8 | `mcs444-part_A/a-08-static-ipv4-1.png` | Static IPv4 (PowerShell equivalent) |
| A-9 | `mcs444-part_A/a-09-ipconfig-all.png` | `ipconfig /all` |
| A-10 | `mcs444-part_A/a-10-ping-gateway.png` | `ping 192.168.10.1` |
| A-11 | `mcs444-part_A/a-11-computer-name.png` | Computer name after rename |
| A-12 | `mcs444-part_A/a-12-vm-powered-off.png` | VM powered off in VirtualBox |
| B-1 | `mcs444-part_B/b-01-hostname-ip-dns.png` | Hostname, IP, DNS to itself |
| B-2 | `mcs444-part_B/b-02-adds-installed.png` | AD DS role installed |
| B-3 | `mcs444-part_B/b-03-get-addomain.png` | `Get-ADDomain` |
| B-4 | `mcs444-part_B/b-04-dns-zone-and-nslookup.png` | Reverse zone + `nslookup` results |
| B-5 | `mcs444-part_B/b-05-ous-and-group-1.png` | OUs and group membership |
| B-6 | `mcs444-part_B/b-06-client-whoami.png` | Client `whoami` output (`mcslab\student01`) |
| B-7 | `mcs444-part_B/b-07-final-verification-1.png` | `Get-ADDomain` + `dcdiag /test:dns` |

**Before you publish, check that no screenshot shows:** passwords, product keys, personal data, or private host information. Hide unrelated files.

---

# References

- Oracle. [VirtualBox User Manual](https://www.virtualbox.org/manual/)
- Microsoft. [Windows Server documentation](https://learn.microsoft.com/en-us/windows-server/)
- Microsoft. [Windows Server evaluation downloads](https://www.microsoft.com/evalcenter/)
- Microsoft Learn. [Install Active Directory Domain Services (Level 100)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- Microsoft Learn. [DNS Server quickstart](https://learn.microsoft.com/en-us/windows-server/networking/dns/quickstart-install-configure-dns-server)
- Microsoft Learn. [Best Practices for Securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory)
- Microsoft Learn. [Protected Users security group](https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group) · [Windows LAPS overview](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)
- MITRE. [ATT&CK knowledge base](https://attack.mitre.org/)
- Instructor video tutorial (Part A): <https://youtu.be/idPJ_hOFgWY>
- Reference tutorial (Part B): <https://youtu.be/joIubWzQ6P8>

---

*MCS 444 · Department of Mathematics & Computer Science · University of Goroka*
