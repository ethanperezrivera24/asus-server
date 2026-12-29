[← Back to overview](../../README.md)

# Tracing a missing USB drive

Before wiping the laptop, I needed to find some old files. The shortcuts in Windows pointed to an `E:` drive that wasn't there, and nobody remembered using one.

Windows keeps a record of USB storage devices in the registry, so I checked it:

```powershell
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Enum\USBSTOR\*\* | Select-Object FriendlyName
```

It returned one device, a Seagate FreeAgent Go. That told us exactly what to look for, and we found a matching drive in the house.
