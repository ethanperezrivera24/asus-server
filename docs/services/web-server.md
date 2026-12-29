[← Back to overview](../../README.md)

# Running a private web server

I installed nginx and put up a simple page. I left port 80 closed in ufw on purpose:

- From my Tailscale devices, the page loads.
- From the local Wi-Fi address, it doesn't.

Tailscale adds its own firewall rule that accepts traffic from my devices before ufw's rules run. That keeps the site private to me, but it also means ufw isn't filtering my Tailscale traffic.

## Reading an attack in the logs

I requested a few paths that bots commonly try, then looked at the access log:

```
100.x.x.x - - [28/Dec/2026:21:47:53 -0500] "GET /admin HTTP/1.1" 404 146 "-" "curl/8.23.0"
100.x.x.x - - [28/Dec/2026:21:47:53 -0500] "GET /.env HTTP/1.1" 404 146 "-" "curl/8.23.0"
100.x.x.x - - [28/Dec/2026:21:48:05 -0500] "GET /wp-login.php HTTP/1.1" 404 146 "-" "curl/8.23.0"
```

The paths were the biggest clue. The tool name, the speed, and several 404s in a row with no visit to the home page also pointed to a scan.

## Leaking a secret, then blocking it

I put a fake password in a file called `.env` in the web folder and requested it from my laptop. nginx handed it over with a `200`.

I then added this rule to the site config, so any path starting with a dot looks like it doesn't exist:

```nginx
location ~ /\. {
    return 404;
}
```

I used 404 instead of 403 because a 403 tells an attacker that something is being blocked. The rule is only a backup. The real fix is to keep secrets out of the web folder.

## Giving the site its own folder

I later moved the site to `/var/www/asus-server`, after finding that nginx was [sharing files that belonged to Pi-hole](../investigations/exposed-admin-folder.md).
