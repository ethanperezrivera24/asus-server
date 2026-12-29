[← Back to overview](../../README.md)

# Banning scanners with fail2ban

fail2ban reads the nginx log and bans an IP that causes five 404s within 60 seconds. I kept the ban at two minutes for testing.

## Setup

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

## Testing it

I tested the filter against my real log with `fail2ban-regex`, then ran a small scan from my laptop. fail2ban banned my laptop and the page stopped loading, but I could still use SSH because the jail only covers the web ports.

![fail2ban status showing 6 failed requests and 1 banned IP](../../images/fail2ban-ban.png)

## Limits

- **It reacts late.** All six of my requests got an answer even though the limit is five, because fail2ban acts after requests are logged.
- **It can punish normal visitors.** Browsers ask for `/favicon.ico` on their own, and I don't have one, so the filter ignores that file.
- **It misses successful attacks.** The two requests that stole my fake password returned `200`, so the filter skipped them. I'd have to look for those separately:

```bash
sudo grep -E '"GET /\.[^"]*" 200' /var/log/nginx/access.log
```
