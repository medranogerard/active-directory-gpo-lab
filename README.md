# active-directory-gpo-lab
Windows Server 2022 &amp; Windows 10 Active Directory + GPO automation lab built in VMware Workstation.
# 1. Upgrade Windows 10 Home to Pro to enable Active Directory domain join
changepk.exe /ProductKey VK7JG-NPHTM-C97JM-9MPGT-3V66T

# 2. Configure Static IP & DNS pointing to the Domain Controller (10.0.0.1)
$idx = (Get-NetAdapter).InterfaceIndex
New-NetIPAddress -InterfaceIndex $idx -IPAddress 10.0.0.2 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceIndex $idx -ServerAddresses ("10.0.0.1")

# 3. Verify connectivity and join the corp.local domain
Test-Connection -ComputerName 10.0.0.1 -Count 4
Add-Computer -DomainName "corp.local" -Restart
