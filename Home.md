# Powershell Profile

The profile helps using the PowerShell terminal.

```PowerShell
set-location C:\Users\<user-name>\projects

$Shell = $Host.UI.RawUI

$size = $Shell.WindowSize
$size.width=120
$size.height=50
$Shell.WindowSize = $size

$size = $Shell.BufferSize
$size.width=120
$size.height=8000
$Shell.BufferSize = $size

$shell.BackgroundColor = "Black"
$shell.ForegroundColor = "Green"

new-item alias:ll -value ls

Import-Module posh-git
$GitPromptSettings.DefaultPromptAbbreviateHomeDirectory = $true

Clear-Host
```