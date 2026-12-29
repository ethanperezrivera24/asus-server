[← Back to overview](../../README.md)

# Blocking ads with Pi-hole

Pi-hole is a DNS server that refuses to look up ad and tracker domains. When a device asks for a blocked name, it gets `0.0.0.0` back, so the ad never downloads. It covers whole devices, including apps where a browser ad blocker can't help.

## Setup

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

## Results

My laptop worked right away. My iPhone didn't, and [finding out why](../investigations/iphone-ignoring-pihole.md) took some digging. Its score on an ad-blocking test went from 5% to 96%.

## Limits

- My devices depend on this server for DNS while Tailscale is on. If it goes offline, websites stop loading until I turn off the DNS override.
- Pi-hole only sees domain names, so it can't block ads that come from the same domain as the content, like most YouTube ads.
