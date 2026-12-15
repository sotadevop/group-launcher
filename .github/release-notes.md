First release.

**Download `GroupLauncher.exe`** below and run it. It installs itself per user (no admin rights needed) and opens the manager. See the [README](https://github.com/sotadevop/group-launcher#readme) for usage.

- macOS-style group popups above the taskbar, no background process
- Manager window: create, rename, delete groups; add apps from a searchable list of all installed apps
- Group icons: app-icon grid, searchable Windows icons with 10 tile colors, or any .ico/.dll/.exe icon
- Pinning via Windows' own confirmation where available, drag fallback otherwise
- Dark mode, per-monitor DPI aware

**Note:** the exe is not code-signed, so Windows SmartScreen may warn on first start (More info > Run anyway). Verify the download with `SHA256SUMS.txt`:
`Get-FileHash .\GroupLauncher.exe -Algorithm SHA256`

**Known limitation:** don't click "Pin to taskbar" for a group that is already pinned (the pinned icon turns blank). Unpin, change the icon, pin again.

