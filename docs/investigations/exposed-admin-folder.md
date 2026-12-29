[← Back to overview](../../README.md)

# The folder I never meant to share

After a reboot, I was checking that my web server still worked and requested a few extra paths. `/admin` had been a 404 the night before. Now it was a 301 redirect:

```
curl http://<server>/admin
301 Moved Permanently
```

nginx sends that redirect when the path is a real folder, so something had created one.

## The cause

Pi-hole keeps its dashboard files in `/var/www/html/admin`. nginx was using `/var/www/html` as its web folder, so installing Pi-hole had put its files on my site.

The exposed files were Pi-hole's public code, and only my own devices could reach the site, so nothing secret got out. The same mistake with a different program could have been serious.

## The fix

I gave my site its own folder and pointed nginx at it:

```bash
sudo mkdir -p /var/www/asus-server
sudo mv /var/www/html/index.html /var/www/asus-server/
sudo sed -i 's|root /var/www/html;|root /var/www/asus-server;|' /etc/nginx/sites-available/default
sudo nginx -t && sudo systemctl reload nginx
```

`/admin` went back to a 404, and the Pi-hole dashboard still works on its own port.

## What I took from it

Installing one program can change what another one exposes. After adding a service, I now recheck the ones that were already there.
