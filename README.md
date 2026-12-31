# asus-server

I was given a 2014 Asus laptop that died the second it was unplugged. I found the fault, wiped Windows, and turned it into a headless Debian server that I can reach from anywhere. It cost $0.

It now hosts a private website, blocks ads on my laptop and phone, shares files between my devices, bans scanners, and messages me on Discord when something breaks.

![Inside of the Asus laptop with the keyboard removed](images/inside.jpg)

## Explore the project

Each link opens a page with the details.

<pre>
<b>asus-server/</b>
├── <a href="docs/build">build/</a>                          Getting it running
│   ├── <a href="docs/build/debian-install.md">debian-install</a>              verified download, headless install
│   └── <a href="docs/build/server-setup.md">server-setup</a>                lid, Wi-Fi, Tailscale, automatic updates
│
├── <a href="docs/security">security/</a>                       Locking it down
│   ├── <a href="docs/security/ssh-and-firewall.md">ssh-and-firewall</a>            key-only logins, ufw, and what goes around it
│   └── <a href="docs/security/fail2ban.md">fail2ban</a>                    banning IPs that scan the website
│
├── <a href="docs/services">services/</a>                       What it runs
│   ├── <a href="docs/services/web-server.md">web-server</a>                  nginx, reading an attack in the logs
│   ├── <a href="docs/services/pihole.md">pihole</a>                      ad blocking for my laptop and phone
│   ├── <a href="docs/services/samba.md">samba</a>                       one private folder on all my devices
│   └── <a href="docs/services/uptime-kuma.md">uptime-kuma</a>                 monitoring with Discord alerts
│
└── <a href="docs/investigations">investigations/</a>                 Problems I tracked down
    ├── <a href="docs/investigations/battery-fault.md">battery-fault</a>               a dead battery that broke the keyboard
    ├── <a href="docs/investigations/missing-usb-drive.md">missing-usb-drive</a>           finding a lost drive through the registry
    ├── <a href="docs/investigations/iphone-ignoring-pihole.md">iphone-ignoring-pihole</a>      blocked in the log, still loading on the phone
    └── <a href="docs/investigations/exposed-admin-folder.md">exposed-admin-folder</a>        one program sharing another's files
</pre>

**Short on time?** Start with [the iPhone that ignored Pi-hole](docs/investigations/iphone-ignoring-pihole.md) or [the laptop that dropped keystrokes](docs/investigations/battery-fault.md).

## How it fits together

```mermaid
flowchart LR
    devices["My laptops and phone"] -->|Tailscale| server
    wifi["Local Wi-Fi"] --x|"ufw: no open ports"| server
    subgraph server["asus-server"]
        ssh["SSH, keys only"]
        nginx["nginx website"]
        pihole["Pi-hole DNS"]
        samba["Samba file share"]
        kuma["Uptime Kuma"]
        f2b["fail2ban"]
    end
    f2b -.->|reads logs| nginx
    kuma -->|alerts| discord["Discord"]
    pihole -->|allowed lookups| dns["Public DNS"]
```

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
| Security | ufw, fail2ban |
| Services | nginx, Pi-hole, Samba, Uptime Kuma (Docker) |

Under Windows, the CPU and disk sat above 90% with almost nothing open. On Debian, before I added Docker and Uptime Kuma, the server used about 220 MB of RAM and 2-5% of the CPU.

## What I learned

- **Test one theory at a time.** My first ideas about [the keyboard](docs/investigations/battery-fault.md) and [the iPhone](docs/investigations/iphone-ignoring-pihole.md) sounded reasonable and were wrong.
- **"Blocked" in a log isn't proof.** I have to check from the device's side too.
- **A 200 can be worse than a 404.** A pile of 404s is someone guessing. A 200 on a private file [means they got it](docs/services/web-server.md).
- **A firewall's own status can mislead you.** Tailscale and Docker can both [go around ufw](docs/security/ssh-and-firewall.md#two-ways-around-ufw).
- **Installing one thing can expose another.** Pi-hole's files [ended up on my website](docs/investigations/exposed-admin-folder.md) without any warning.
- **A valid config can still do the wrong thing.** Samba passed its own check but [wasn't listening where I told it to](docs/services/samba.md#samba-ignored-tailscale).
- **Unimportant servers still need securing.** Someone who breaks in could use it to reach my other devices.

## Known limits

- With no battery, losing power shuts it off instantly, and it can't alert me when that happens.
- My devices depend on it for DNS while Tailscale is on.
- The hard drive is from 2014, so nothing important is stored only here.

## Next steps

- [ ] Review SSH login logs
- [ ] Turn a second old laptop into a virtual machine host
- [ ] Have the two machines monitor each other

---

I used Claude as a guide for troubleshooting, commands, and drafting this write-up. I did the hardware work, setup, and testing myself.
