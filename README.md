# asus-server

I was given a 2014 Asus laptop that died the second it was unplugged. I found the fault, wiped Windows, and turned it into a headless Debian server that I can reach from anywhere. It cost $0.

**Status:** running a private web server, with SSH locked down, fail2ban watching the web logs, and Pi-hole blocking ads on my laptop and phone.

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
| Web server | nginx |
| Automatic banning | fail2ban |
| DNS and ad blocking | Pi-hole |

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

The firewall blocks incoming connections from the local network except SSH. I added the SSH rule before turning it on:

```bash
sudo ufw allow 22/tcp
sudo ufw enable
```

## 6. Running a private web server

I installed nginx and put up a simple page. I left port 80 closed in ufw on purpose:

- From my Tailscale devices, the page loads.
- From the local Wi-Fi address, it doesn't.

Tailscale adds its own firewall rule that accepts traffic from my devices before ufw's rules run. That keeps the site private to me, but it also means ufw isn't filtering my Tailscale traffic.

### Reading an attack in the logs

I requested a few paths that bots commonly try, then looked at the access log:

```
100.x.x.x - - [28/Dec/2026:21:47:53 -0500] "GET /admin HTTP/1.1" 404 146 "-" "curl/8.23.0"
100.x.x.x - - [28/Dec/2026:21:47:53 -0500] "GET /.env HTTP/1.1" 404 146 "-" "curl/8.23.0"
100.x.x.x - - [28/Dec/2026:21:48:05 -0500] "GET /wp-login.php HTTP/1.1" 404 146 "-" "curl/8.23.0"
```

The paths were the biggest clue. The tool name, the speed, and several 404s in a row with no visit to the home page also pointed to a scan.

### Leaking a secret, then blocking it

I put a fake password in `/var/www/html/.env` and requested it from my laptop. nginx handed it over with a `200`.

I then added this rule to the site config, so any path starting with a dot looks like it doesn't exist:

```nginx
location ~ /\. {
    return 404;
}
```

I used 404 instead of 403 because a 403 tells an attacker that something is being blocked. The rule is only a backup. The real fix is to keep secrets out of the web folder.

## 7. Banning scanners with fail2ban

fail2ban reads the nginx log and bans an IP that causes five 404s within 60 seconds. I kept the ban at two minutes for testing.

`/etc/fail2ban/filter.d/nginx-404.conf`:

```ini
[Definition]
failregex = ^<HOST> - \S+ \[[^\]]*\] "(GET|POST|HEAD) [^"]*" 404\b
ignoreregex = "GET /favicon\.ico\b
```

`/etc/fail2ban/jail.local`:

```ini
[nginx-404]
enabled = true
port = http,https
filter = nginx-404
logpath = /var/log/nginx/access.log
backend = auto
maxretry = 5
findtime = 60
bantime = 120
```

I tested the filter against my real log with `fail2ban-regex`, then ran a small scan from my laptop. fail2ban listed my laptop as banned, and I could still use SSH because the jail only covers the web ports.

- **It reacts late.** All six of my requests got an answer even though the limit is five, because fail2ban acts after requests are logged.
- **It can punish normal visitors.** Browsers ask for `/favicon.ico` on their own, and I don't have one, so the filter ignores that file.
- **It misses successful attacks.** The two requests that stole my fake password returned `200`, so the filter skipped them. I'd have to look for those separately:

```bash
sudo grep -E '"GET /\.[^"]*" 200' /var/log/nginx/access.log
```

## 8. Blocking ads with Pi-hole

Pi-hole is a DNS server that refuses to look up ad and tracker domains. When a device asks for a blocked name, it gets `0.0.0.0` back, so the ad never downloads. It covers whole devices, including apps where a browser ad blocker can't help.

### Setup

nginx already had port 80, so I moved the Pi-hole dashboard to 8080. I also set Pi-hole to answer only on the Tailscale interface:

```bash
sudo tailscale set --accept-dns=false
sudo pihole-FTL --config webserver.port '8080o,8443os'
sudo pihole-FTL --config dns.interface tailscale0
sudo pihole-FTL --config dns.listeningMode SINGLE
```

- `--accept-dns=false` stops the server from using itself for DNS once Tailscale sends every lookup to Pi-hole.
- `SINGLE` means Pi-hole ignores the local Wi-Fi. ufw blocks it there too, so one mistake doesn't expose it.

In the Tailscale admin page, I added the server as the only global nameserver and turned on the DNS override. A second nameserver could have let ads through.

I started with the default list of about 85,000 domains and added larger ones, which brought it to 646,073 unique domains. The lists had 920,021 entries in total, so about 274,000 were duplicates.

### The phone that ignored the block

My laptop worked right away. My iPhone scored 5% on an ad-blocking test, even though Pi-hole's log showed its requests being blocked.

| Theory | Test | Result |
|---|---|---|
| The phone wasn't using Pi-hole | Checked the query log | It was, and the requests were marked as blocked |
| Safari was showing a saved copy | Blocked a site the phone had never opened | It still loaded |
| iCloud Private Relay was going around it | Compared the phone's public IP with my laptop's | They matched, so probably not |
| The phone was switching to cellular | Turned cellular data off and tried again | The site finally failed to load |

The cause was **Connectivity Assist**, an iOS 27 feature that uses cellular data when something won't load over Wi-Fi. When Pi-hole said no, the phone got the answer another way. After I turned it off in the Wi-Fi settings, the score went from 5% to 96%.

## What I learned

- **Test one theory at a time.** My first two explanations for the input freezes sounded reasonable and were wrong. Installing a different OS ruled out Windows, and a simple typing test showed how bad the problem really was.
- **What a key pair does.** The server stores my public key, and my laptop proves it has the matching private key without ever sending it. Anyone listed in `authorized_keys` can get in, so that file is worth checking on any server I defend.
- **Why an unimportant server still needs securing.** Someone who breaks in could use it to reach the other devices on my network.
- **Linux networking without a desktop.** I found the server on my network by its MAC address and set up Wi-Fi through config files.
- **A failed connection tells you something.** An instant failure usually means nothing is listening on that port. A timeout usually means something is dropping the traffic.
- **A 200 can be worse than a 404.** A pile of 404s is someone guessing. A 200 on a private file means they got it.
- **"Blocked" in a log isn't proof.** Pi-hole's log was right that it had refused the request, but the page still loaded on my phone. I have to check from the device's side too.
- **DNS is a control point.** Whoever answers the lookups can block things for a whole device. It's also a single point of failure.
- **Windows remembers USB drives.** The registry can show which storage devices were plugged in long after they're gone.

## Known limits

- My devices depend on this server for DNS while Tailscale is on. If it goes offline, websites stop loading until I turn off the DNS override.
- Pi-hole only sees domain names, so it can't block ads that come from the same domain as the content, like most YouTube ads.
- With no battery, losing power shuts it off instantly.
- The hard drive is from 2014, so nothing important is stored only on this server.
- The CPU and 4 GB of RAM are enough for small services, not several virtual machines.

## Next steps

- [x] Host a page with nginx
- [x] Set up fail2ban for web scans
- [ ] Review SSH login logs
- [x] Run Pi-hole for my own devices over Tailscale
- [ ] Turn a second old laptop into a virtual machine host

---

I used Claude as a guide for troubleshooting, commands, and drafting this write-up. I did the hardware work, setup, and testing myself.
