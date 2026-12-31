[← Back to overview](../../README.md)

# Locking down SSH and the firewall

## SSH keys only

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

## Firewall

The firewall blocks incoming connections from the local network. I allowed SSH before turning it on so I wouldn't lock myself out:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

Later I realized I didn't need that rule. I always connect through Tailscale, which [goes around ufw](#two-ways-around-ufw), so port 22 was only open to other people on the same Wi-Fi. I removed it:

```bash
sudo ufw delete allow 22/tcp
```

I kept one session open and tested from a second window. SSH still worked over Tailscale, and port 22 failed on the Wi-Fi address.

This means I depend on Tailscale to get in, so I turned off key expiry for the server. Otherwise it could drop off my network until I logged in again. If Tailscale ever breaks, I can still use the laptop's own keyboard.

## Two ways around ufw

`ufw status` doesn't show the whole picture:

- **Tailscale** adds its own rule that accepts traffic from my devices before ufw's rules run. That's how I reach services on ports ufw blocks.
- **Docker** sends traffic for published ports around ufw, so `docker run -p` can open a port to the local network without any warning. I ran [Uptime Kuma](../services/uptime-kuma.md) on the host network instead, which keeps it behind ufw.

After adding a service, I test it from another device using both the Tailscale address and the local one.
