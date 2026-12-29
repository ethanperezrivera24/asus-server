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

The firewall blocks incoming connections from the local network except SSH. I added the SSH rule before turning it on:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

## Two ways around ufw

`ufw status` doesn't show the whole picture:

- **Tailscale** adds its own rule that accepts traffic from my devices before ufw's rules run. That's how I reach services on ports ufw blocks.
- **Docker** sends traffic for published ports around ufw, so `docker run -p` can open a port to the local network without any warning. I ran [Uptime Kuma](../services/uptime-kuma.md) on the host network instead, which keeps it behind ufw.

After adding a service, I test it from another device using both the Tailscale address and the local one.
