[← Back to overview](../../README.md)

# Setting it up as a server

## Keep running with the lid closed

In `/etc/systemd/logind.conf.d/lid.conf`:

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
```

## Remember more than one Wi-Fi network

The installer only saves one, so I moved the settings into `/etc/wpa_supplicant/wpa_supplicant.conf`:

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

## Reach it from anywhere

Tailscale gives the server an address that stays the same on any network, so I don't have to open any ports on a router.

## Install updates automatically

`unattended-upgrades` installs Debian's updates on its own:

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
sudo unattended-upgrade --dry-run --debug
```

It doesn't cover everything, so I still have to update Tailscale with `apt upgrade`, Pi-hole with `pihole -up`, and Uptime Kuma by replacing its container.

If an update needs a reboot, the server restarts itself at 4 AM.

## Survive a reboot

I rebooted the server and checked that nginx, Pi-hole, fail2ban, Tailscale, SSH, and Samba all came back without help:

```bash
systemctl is-active nginx pihole-FTL fail2ban tailscaled ssh smbd
```
