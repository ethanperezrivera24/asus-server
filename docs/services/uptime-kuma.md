[← Back to overview](../../README.md)

# Monitoring with Uptime Kuma

Uptime Kuma checks my services every minute and messages me on Discord when one goes down or comes back.

## Setup

It runs in a Docker container:

```bash
sudo apt install -y docker.io
sudo docker run -d --restart=always --network host \
  -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2
```

- `--network host` keeps it behind ufw. The usual `-p 3001:3001` would have [gone around the firewall](../security/ssh-and-firewall.md#two-ways-around-ufw).
- `-v uptime-kuma:/app/data` keeps my settings when I replace the container to update it.
- I chose SQLite over MariaDB because I only have four monitors, and it doesn't need a separate database server.

I checked that the dashboard loads over Tailscale and times out from the local Wi-Fi address.

## What it watches

| Monitor | Type | Target |
|---|---|---|
| Website | HTTP | `http://localhost` |
| Pi-hole dashboard | HTTP | `http://localhost:8080/admin` |
| Pi-hole DNS | DNS | `example.com` through `127.0.0.1` |
| SSH | TCP | `localhost:22` |

Pi-hole gets two monitors because the dashboard and DNS can fail separately, and DNS is the one that takes my internet down.

## Testing it

I stopped nginx on purpose. Discord got an alert, and then a second message once I started it again.

![Two Discord alerts: the website went down, then came back up](../../images/discord-alerts.png)

Each monitor retries twice before it alerts. That makes alerts a little slower but avoids false alarms from a single failed check.

## Limits

It runs on the same server it watches. If the whole laptop loses power, I won't get an alert. Monitoring it from a second machine would fix that.
