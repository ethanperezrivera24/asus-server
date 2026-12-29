[← Back to overview](../../README.md)

# Installing Debian

I picked Debian because it uses the same `apt` tools I knew from Ubuntu and runs well without a desktop on 4 GB of RAM.

I checked the download against Debian's published hash before using it:

```powershell
$h = (Get-FileHash .\debian-13.8.0-amd64-netinst.iso -Algorithm SHA512).Hash
curl.exe -sL https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/SHA512SUMS | Select-String $h
```

This shows the file wasn't corrupted. It doesn't fully prove who published it, because the hash came from the same site. Checking the GPG signature would cover that.

I wrote the image to a USB stick with Rufus and installed only the SSH server and standard utilities. I left the root password blank, which disables root login and gives my own account `sudo`.
