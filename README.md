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
