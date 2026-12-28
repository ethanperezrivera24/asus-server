# asus-server

I was given a 2014 Asus laptop that died the second it was unplugged. I found the fault, wiped Windows, and turned it into a headless Debian server that I can reach from anywhere. It cost $0.

**Status:** running, with SSH locked down. nginx and Pi-hole are next.

## Hardware and software

| | |
|---|---|
| Laptop | Asus X551MAV (2014) |
| CPU | Intel Celeron N2830, 2 cores |
| RAM | 4 GB |
| Storage | 500 GB hard drive (original) |
| Power | Charger only, battery removed |
| OS | Debian 13, no desktop |
| Remote access | OpenSSH over Tailscale |
| Firewall | ufw |

## 1. Finding the hardware fault

**Symptoms**

- It shut off instantly when unplugged.
- Windows reported that no battery was detected.
- The keyboard and trackpad kept freezing for about a second at a time.

I opened it up and checked the battery and its connector. The pins were straight and clean, and reseating the battery changed nothing.

The input freezes took longer to figure out:

| Theory | Test | Result |
|---|---|---|
| Windows was overloaded (CPU and disk were above 90%) | Installed Debian with no desktop and tried again | Keys still dropped, so this wasn't the main cause |
| Loose keyboard ribbon cable | Typed the alphabet and all ten digits at the login prompt | 17 of 36 characters were missing, including letters that had worked earlier. The trackpad has its own cable and froze too, so one loose cable didn't fit |
| The dead battery was interfering with keyboard input | Removed the battery and tried again | Fixed |

My best explanation is that the chip that handles both the keyboard and the battery kept stalling while it tried to talk to a dead battery. I haven't proven that. I also had to reconnect the ribbon cables when I took the battery out, so I can't completely rule them out.

## 2. Tracing a missing USB drive

Before wiping the laptop, I needed to find some old files. The shortcuts in Windows pointed to an `E:` drive that wasn't there, and nobody remembered using one.

Windows keeps a record of USB storage devices in the registry, so I checked it:

```powershell
Get-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Enum\USBSTOR\*\* | Select-Object FriendlyName
```

It returned one device, a Seagate FreeAgent Go. That told us exactly what to look for, and we found a matching drive in the house.

## 3. Installing Debian

I picked Debian because it uses the same `apt` tools I knew from Ubuntu and runs well without a desktop on 4 GB of RAM.

I checked the download against Debian's published hash before using it:

```powershell
$h = (Get-FileHash .\debian-13.8.0-amd64-netinst.iso -Algorithm SHA512).Hash
curl.exe -sL https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/SHA512SUMS | Select-String $h
```

This shows the file wasn't corrupted. It doesn't fully prove who published it, because the hash came from the same site. Checking the GPG signature would cover that.

I wrote the image to a USB stick with Rufus and installed only the SSH server and standard utilities. I left the root password blank, which disables root login and gives my own account `sudo`.

## 4. Running it as a server

**Keep running with the lid closed.** In `/etc/systemd/logind.conf.d/lid.conf`:

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
```

**Remember more than one Wi-Fi network.** The installer only saves one, so I moved the settings into `/etc/wpa_supplicant/wpa_supplicant.conf`:

```
ctrl_interface=/run/wpa_supplicant
country=US

network={
    ssid="FIRST_NETWORK"
    psk="PASSWORD"
}

network={
    ssid="SECOND_NETWORK"
    psk="PASSWORD"
}
```

Then I pointed `/etc/network/interfaces` at that file:

```
allow-hotplug wlp2s0
iface wlp2s0 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

The file holds passwords in plain text, so only root can read it (`chmod 600`).

**Reach it from anywhere.** Tailscale gives the server an address that stays the same on any network, so I don't have to open any ports on a router.

## 5. Locking down SSH

I log in with an ed25519 key. Once I had confirmed the key worked, I turned off password logins in `/etc/ssh/sshd_config.d/00-hardening.conf`:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

I checked the config before reloading and kept a second session open in case I locked myself out:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

To test that passwords are refused, I connected without my key:

```bash
ssh -o PubkeyAuthentication=no asus-server
# Permission denied (publickey)
```

The firewall blocks all incoming connections except SSH. I added the SSH rule before turning it on:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

## What I learned

- **Test one theory at a time.** My first two explanations for the input freezes sounded reasonable and were wrong. Installing a different OS ruled out Windows, and a simple typing test showed how bad the problem really was.
- **What a key pair does.** The server stores my public key, and my laptop proves it has the matching private key without ever sending it. Anyone listed in `authorized_keys` can get in, so that file is worth checking on any server I defend.
- **Why an unimportant server still needs securing.** Someone who breaks in could use it to reach the other devices on my network.
- **Linux networking without a desktop.** I found the server on my network by its MAC address and set up Wi-Fi through config files.
- **Windows remembers USB drives.** The registry can show which storage devices were plugged in long after they're gone.

## Known limits

- With no battery, losing power shuts it off instantly.
- The hard drive is from 2014, so nothing important is stored only on this server.
- The CPU and 4 GB of RAM are enough for small services, not several virtual machines.

## Next steps

- [ ] Host a page with nginx
- [ ] Review login logs and set up fail2ban
- [ ] Run Pi-hole for my own devices over Tailscale

---

I used Claude as a guide for troubleshooting, commands, and drafting this write-up. I did the hardware work, setup, and testing myself.
