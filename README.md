# Active Directory & Group Policy (GPO) Home Lab

A hands-on Windows Server 2022 and Windows 10 Enterprise/Pro lab built in **VMware Workstation** to practice Active Directory administration, PowerShell automation, network troubleshooting, and Group Policy deployment.

---

## Lab Architecture & Network Topology
* **Hypervisor:** VMware Workstation (Isolated LAN Segment: `Lab`)
* **Domain Controller:** Windows Server 2022 (`corp.local` | Static IP: `10.0.0.1/24`)
* **Client Workstation:** Windows 10 Pro (`Static IP: 10.0.0.2/24` | `DNS: 10.0.0.1`)

---

## Step-by-Step Implementation Log

### 1. Virtualization & Driver Configuration
* Provisioned Windows Server 2022 and Windows 10 VMs in VMware Workstation.
* Installed **VMware Tools** (`D:\setup64.exe`) on both guest machines to enable virtual network adapter drivers.

### 2. Edition Upgrade via PowerShell (Home → Pro)
* Identified that Windows 10 Home lacks native Active Directory and domain GPO support.
* Converted the client edition to **Windows 10 Pro** via PowerShell:
  ```powershell
  changepk.exe /ProductKey VK7JG-NPHTM-C97JM-9MPGT-3V66T
  ```

### 3. Isolated Virtual Networking & Troubleshooting
* **Issue Encountered:** Host VMware NAT/DHCP services caused intermittent virtual media disconnects (`Error 651` / `media disconnected`).
* **Resolution:** Migrated both VMs onto an isolated **VMware LAN Segment** (`Lab`) and configured static IPv4 addressing and DNS via PowerShell (`New-NetIPAddress` & `Set-DnsClientServerAddress`).
* Verified Layer 3 connectivity with 0% packet loss (`ping 10.0.0.1`).
  ![Windows 10 Static IP Configuration](Screenshot%202026-12-02%20035711.png)

### 4. Active Directory Domain Join
* Verified domain health on Windows Server 2022 (`Get-ADDomain` → `corp.local`).
* Automated the client domain join from PowerShell using `Add-Computer -DomainName "corp.local" -Restart`.

  ![Active Directory Domain Health](02-server-domain.png)

![Joined Domain Computers](02b-server-computers.png)

### 5. Group Policy Management via PowerShell
* Created, linked, and configured registry-based GPOs using `New-GPO`, `New-GPLink`, and `Set-GPRegistryValue`.
* Forced policy propagation and verified client application using `gpupdate /force` and `gpresult /r`.

![Group Policy Management Console Settings](03-server-gpmc.png)
