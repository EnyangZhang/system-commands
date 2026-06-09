# system-commands
Records of system commands.

## Windows

### Analyze Windows component store

```powershell
dism /Online /Cleanup-Image /AnalyzeComponentStore
```

Checks WinSxS/component store usage and whether Windows recommends cleanup.

### Clean up Windows component store

```powershell
DISM /Online /Cleanup-Image /StartComponentCleanup
```

Removes reclaimable superseded Windows update components while keeping normal system servicing support.

### Start Codex automatically on Windows login

```powershell
$startup = [Environment]::GetFolderPath('Startup')
$shortcutPath = Join-Path $startup 'Codex.lnk'
$ws = New-Object -ComObject WScript.Shell
$shortcut = $ws.CreateShortcut($shortcutPath)
$shortcut.TargetPath = 'explorer.exe'
$shortcut.Arguments = 'shell:AppsFolder\OpenAI.Codex_2p2nqsd0c76g0!App'
$shortcut.WorkingDirectory = $env:USERPROFILE
$shortcut.Description = 'Launch Codex at Windows startup'
$shortcut.Save()
```

Creates a Startup folder shortcut so Codex launches automatically after signing in to Windows.

### Cleanly uninstall Windows apps or games

```powershell
Get-Service | Where-Object { $_.Name -match "APP_KEYWORD|VENDOR_KEYWORD|anticheat" -or $_.DisplayName -match "APP_KEYWORD|VENDOR_KEYWORD|anticheat" }
Get-ChildItem -Path "C:\Program Files", "C:\Program Files (x86)", "C:\ProgramData", "$env:LOCALAPPDATA", "$env:APPDATA", "$env:USERPROFILE\AppData\LocalLow" -Directory -ErrorAction SilentlyContinue | Where-Object { $_.Name -match "APP_KEYWORD|VENDOR_KEYWORD" }
```

Use the official uninstaller first, reboot, then check related services and common leftover folders before removing app-specific remnants.
