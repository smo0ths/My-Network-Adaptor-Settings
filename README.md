# My-Network-Adaptor-Settings

##### run in PowerShell

##### what it does:
##### *choose a DNS provider
##### *purges all other DNS and DoH servers
##### *enforces IPv4 + IPv6 bindings only
##### *sets strict DoH encryption
##### *disables NetBIOS
##### *restarts active adapters
##### *and flushes DNS cache

```powershell
# Auto-elevate
if (-not ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Start-Process powershell.exe -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs
    exit
}

Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing

$DnsProviders = [ordered]@{
    "1" = @{
        Name     = "1. Cloudflare (Standard - Fastest)"
        Servers  = @("1.1.1.1", "1.0.0.1", "2606:4700:4700::1111", "2606:4700:4700::1001")
        Template = "https://cloudflare-dns.com"
    }
    "2" = @{
        Name     = "2. Cloudflare Malware Blocking"
        Servers  = @("1.1.1.2", "1.0.0.2", "2606:4700:4700::1112", "2606:4700:4700::1002")
        Template = "https://cloudflare-dns.com"
    }
    "3" = @{
        Name     = "3. Quad9 (Security & Malware Blocking)"
        Servers  = @("9.9.9.9", "149.112.112.112", "2620:fe::fe", "2620:fe::9")
        Template = "https://quad9.net"
    }
    "4" = @{
        Name     = "4. Google Public DNS"
        Servers  = @("8.8.8.8", "8.8.4.4", "2001:4860:4860::8888", "2001:4860:4860::8844")
        Template = "https://dns.google"
    }
    "5" = @{
        Name     = "5. AdGuard DNS (Blocks Ads & Trackers)"
        Servers  = @("94.140.14.14", "94.140.15.15", "2a10:50c0::ad1:ff", "2a10:50c0::ad2:ff")
        Template = "https://adguard-dns.com"
    }
    "6" = @{
        Name     = "6. Control D (Unfiltered / Fast)"
        Servers  = @("76.76.2.0", "76.76.10.0", "2606:1a40::", "2606:1a40:1::")
        Template = "https://controld.com"
    }
}

# Build a native Windows GUI Pop-Up Window
$form = New-Object System.Windows.Forms.Form
$form.Text = "Select DNS Provider"
$form.Size = New-Object System.Drawing.Size(380, 290)
$form.StartPosition = "CenterScreen"
$form.TopMost = $true
$form.FormBorderStyle = "FixedDialog"
$form.MaximizeBox = $false

$label = New-Object System.Windows.Forms.Label
$label.Text = "Choose a DNS provider to enforce (purges all others):"
$label.Location = New-Object System.Drawing.Point(15, 15)
$label.Size = New-Object System.Drawing.Size(340, 20)
$form.Controls.Add($label)

$listBox = New-Object System.Windows.Forms.ListBox
$listBox.Location = New-Object System.Drawing.Point(15, 42)
$listBox.Size = New-Object System.Drawing.Size(335, 145)
$listBox.Font = New-Object System.Drawing.Font("Segoe UI", 10)

foreach ($key in $DnsProviders.Keys) {
    [void]$listBox.Items.Add($DnsProviders[$key].Name)
}
$listBox.SelectedIndex = 0
$form.Controls.Add($listBox)

$okButton = New-Object System.Windows.Forms.Button
$okButton.Text = "Apply DNS"
$okButton.Location = New-Object System.Drawing.Point(185, 200)
$okButton.Size = New-Object System.Drawing.Size(80, 30)
$okButton.DialogResult = [System.Windows.Forms.DialogResult]::OK
$form.AcceptButton = $okButton
$form.Controls.Add($okButton)

$cancelButton = New-Object System.Windows.Forms.Button
$cancelButton.Text = "Cancel"
$cancelButton.Location = New-Object System.Drawing.Point(270, 200)
$cancelButton.Size = New-Object System.Drawing.Size(80, 30)
$cancelButton.DialogResult = [System.Windows.Forms.DialogResult]::Cancel
$form.CancelButton = $cancelButton
$form.Controls.Add($cancelButton)

$result = $form.ShowDialog()

if ($result -ne [System.Windows.Forms.DialogResult]::OK) {
    Write-Host "Cancelled by user." -ForegroundColor Yellow
    Read-Host "Press Enter to exit"
    exit
}

$SelectedKey = ($listBox.SelectedIndex + 1).ToString()
$Selected    = $DnsProviders[$SelectedKey]
$AllowedDns  = $Selected.Servers
$DohTemplate = $Selected.Template

Write-Host "`nEnforcing: $($Selected.Name)..." -ForegroundColor Green

# 1. Purge ALL DoH servers not in your chosen list
Get-DnsClientDohServerAddress | Where-Object { $_.ServerAddress -notin $AllowedDns } | ForEach-Object {
    Remove-DnsClientDohServerAddress -ServerAddress $_.ServerAddress -ErrorAction SilentlyContinue
}

# 2. Register/Update DoH servers for your chosen provider
foreach ($dns in $AllowedDns) {
    if (-not (Get-DnsClientDohServerAddress -ServerAddress $dns -ErrorAction SilentlyContinue)) {
        Add-DnsClientDohServerAddress -ServerAddress $dns -DohTemplate $DohTemplate -AllowFallbackToUdp $false -AutoUpgrade $true
    }
}

# 3. Reset DNS across ALL adapters so inactive/virtual adapters don't leak old DNS
Get-NetAdapter | ForEach-Object {
    Set-DnsClientServerAddress -InterfaceIndex $_.ifIndex -ResetServerAddresses -ErrorAction SilentlyContinue
}

# 4. Target active physical Wi-Fi and Ethernet adapters
$adapters = Get-NetAdapter |
    Where-Object { $_.Status -eq "Up" -and $_.HardwareInterface -eq $true } |
    Where-Object { $_.InterfaceDescription -match "Wi-Fi|Ethernet" }

foreach ($adapter in $adapters) {
    Write-Host "Configuring adapter:" $adapter.Name -ForegroundColor Cyan

    # Leave ONLY TCP/IPv4 and TCP/IPv6 checked
    Get-NetAdapterBinding -Name $adapter.Name | ForEach-Object {
        $ShouldEnable = $_.ComponentID -in @("ms_tcpip", "ms_tcpip6")
        Set-NetAdapterBinding -Name $adapter.Name -ComponentID $_.ComponentID -Enabled $ShouldEnable -ErrorAction SilentlyContinue
    }

    # Apply ONLY chosen IPv4 and IPv6 DNS servers
    Set-DnsClientServerAddress -InterfaceAlias $adapter.Name -ServerAddresses $AllowedDns

    # Disable NetBIOS over TCP/IP (2 = Disable)
    $nicConfig = Get-CimInstance -ClassName Win32_NetworkAdapterConfiguration -Filter "InterfaceIndex=$($adapter.ifIndex)"
    if ($nicConfig) {
        Invoke-CimMethod -InputObject $nicConfig -MethodName SetTcpipNetbios -Arguments @{ TcpipNetbiosOptions = [uint32]2 } | Out-Null
    }

    # Restart adapter cleanly
    Restart-NetAdapter -Name $adapter.Name -Confirm:$false
}

# 5. Flush DNS cache and wait briefly for adapters to reconnect
Clear-DnsClientCache
Write-Host "`nWaiting 3 seconds for network adapters to finish reconnecting..." -ForegroundColor Yellow
Start-Sleep -Seconds 3

# 6. Full DNS Verification & ipconfig /all Report
Write-Host "`n==========================================" -ForegroundColor Magenta
Write-Host "   ACTIVE DNS & DoH VERIFICATION REPORT   " -ForegroundColor Magenta
Write-Host "==========================================" -ForegroundColor Magenta

Write-Host "`n[1] Registered DoH Servers in Windows:" -ForegroundColor Cyan
Get-DnsClientDohServerAddress | Format-Table ServerAddress, DohTemplate, AutoUpgrade, AllowFallbackToUdp -AutoSize

Write-Host "[2] Assigned Adapter DNS Addresses:" -ForegroundColor Cyan
Get-DnsClientServerAddress | Where-Object { $_.ServerAddresses.Count -gt 0 } | Format-Table InterfaceAlias, AddressFamily, ServerAddresses -AutoSize

Write-Host "[3] Full ipconfig /all Output:" -ForegroundColor Cyan
ipconfig /all

Read-Host "`nHave a good day"
```
