[← Back to overview](../../README.md)

# Sharing files with Samba

Samba lets a Linux server share a folder using SMB, the same system Windows uses. I set up one private folder that opens on my Windows laptop, my Ubuntu laptop, and my iPhone.

## Checking the drive first

The drive is from 2014, so I checked its health before storing anything on it:

```bash
sudo smartctl -a /dev/sda
sudo smartctl -t long /dev/sda
```

The counters for replaced, pending, and unreadable sectors were all 0 after about 8,760 hours of use. The long test, which reads the whole drive, finished without an error.

## Setup

My folder belongs to me, and no other regular account can open it:

```bash
sudo mkdir -p /srv/nas/pooski
sudo chown pooski:pooski /srv/nas/pooski
sudo chmod 700 /srv/nas/pooski
```

I replaced the default `/etc/samba/smb.conf` with a short one:

```ini
[global]
    vfs objects = streams_xattr
    server role = standalone server
    interfaces = lo
    bind interfaces only = yes
    smb ports = 445
    disable netbios = yes
    server min protocol = SMB3
    map to guest = never
    load printers = no
    disable spoolss = yes

[nas]
    path = /srv/nas/pooski
    valid users = pooski
    read only = no
    create mask = 0600
    directory mask = 0700
```

Samba only listens on the server itself (`lo`), and Tailscale passes connections to it:

```bash
sudo smbpasswd -a pooski
sudo systemctl disable --now nmbd
sudo systemctl restart smbd
sudo tailscale serve --bg --tcp=445 tcp://127.0.0.1:445
```

- Samba keeps its own password list, so this password is separate from my Linux one.
- `nmbd` handles an older way of finding computers by name. Tailscale already does that for me.
- Every device logs in as the same user. The folder permissions control which account gets in, and Tailscale controls which devices can connect.

## Two problems along the way

### Samba ignored Tailscale

I first set `interfaces = lo tailscale0`. The config check passed and Samba started, but it was only listening on the server itself:

```
sudo ss -tlnp | grep smbd
127.0.0.1:445
[::1]:445
```

With `bind interfaces only` on, Samba skips point-to-point connections like Tailscale's without a warning. Forwarding the port with Tailscale Serve fixed it. It also means Samba doesn't have to wait for Tailscale when the server starts.

### The iPhone could only read

Windows could save files, but the iPhone showed the same folder as read-only. Both used the same login, so the permissions weren't the problem.

The iPhone seems to expect support for extra data attached to files, called streams. Adding `vfs objects = streams_xattr` and reconnecting the phone fixed it.

## Testing it

I tested from my laptop using the server's Wi-Fi address:

| Port | Result | What it shows |
|---|---|---|
| 22 (SSH) | Connected | The address was right and the server was reachable |
| 445 (Samba) | Failed | Samba isn't available on the local network |

Without the first test, a failed connection could have just meant I had the wrong address. I [closed port 22](../security/ssh-and-firewall.md#firewall) afterward.

I also rebooted the server and confirmed that the share came back on its own.

## Limits

- **It isn't a backup.** Everything is on one old drive, so anything important needs another copy somewhere else.
- **It shares a partition with the system.** There's no size limit, so I have to watch the free space.
- **The logs don't show which device connected.** Tailscale passes the traffic along, so Samba sees every connection as coming from `127.0.0.1`.
