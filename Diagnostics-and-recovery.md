# Diagnostics and recovery

- **Game skipped (private)** means Steam marks that title private. Steam does not award trading cards while that setting is active.
- **HTTP 401 or privacy unavailable** means the application could not check the list. Reconnect if the saved session has expired. If Steam still refuses the check, **File → Continue without the privacy check** is an explicit choice for the current session only.
- **Failed badge read** means the previous count could not be confirmed. Inspect the game's Steam badge to compare.
- **Helper ready** confirms local Steam API initialization. A rotation describes the time the badge count stayed unchanged.

For terminal monitoring, capture stdout from `IdleMasterExtended.exe --diagnostics-console` using PowerShell:

```powershell
.\IdleMasterExtended.exe --diagnostics-console | ForEach-Object { $_ }
```

The diagnostic stream includes events and AppIDs. It stays in the terminal unless you redirect it to a file.
