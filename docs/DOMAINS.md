# Serving incolo.si and incolosystems.com side by side

Both domains serve the same website directly, with no redirect from one to the other. `www.` still redirects to the same domain without `www.` (www.incolosystems.com → incolosystems.com), and `http://` still redirects to `https://` on the same domain.

## What's already in place

| Item | Status |
|---|---|
| DNS | `incolo.si`, `www.incolo.si`, `incolosystems.com` and `www.incolosystems.com` all point to the server (129.225.64.216). |
| TLS certificate | One Let's Encrypt certificate covers all four names (valid to 1 Mar 2027, auto-renewing). |
| Website code | Works on any domain: links are relative, the security policy is "same site only", and booking and `/admin` work on whichever domain you open. |

The only thing that sends incolosystems.com to incolo.si is the nginx config on the server, `/etc/nginx/conf.d/incolo.conf`. The steps below change it.

## Steps on the server

Run these as `opc` on the OCI server.

### 1. Back up the current nginx config

```bash
mkdir -p ~/backups && sudo cp /etc/nginx/conf.d/incolo.conf ~/backups/incolo.conf.$(date +%F-%H%M) && sudo cat /etc/nginx/conf.d/incolo.conf
```

Look at the printed file. If any `location / { … }` block has lines other than `proxy_pass` and `proxy_set_header` (for example `client_max_body_size` or `gzip`), note them and add them to the same place in step 3.

### 2. Save the certificate lines to a shared file

This copies the Certbot certificate lines exactly as they are today, so the new config doesn't have to guess their paths:

```bash
sudo grep -E '^\s*(ssl_certificate|ssl_certificate_key|ssl_dhparam|include /etc/letsencrypt/)' /etc/nginx/conf.d/incolo.conf | sed 's/#.*//; s/^[[:space:]]*//; s/[[:space:]]*$//' | sort -u | sudo tee /etc/nginx/incolo-ssl.inc
```

It should print two to four lines: one `ssl_certificate …`, one `ssl_certificate_key …`, and usually `include /etc/letsencrypt/options-ssl-nginx.conf;` and `ssl_dhparam …`. If it prints two `ssl_certificate` lines, stop and check which certificate is current before going on.

### 3. Replace the nginx config

```bash
sudo tee /etc/nginx/conf.d/incolo.conf > /dev/null <<'EOF'
# incolo.si and incolosystems.com both serve the site (no cross-domain redirect).
# http -> https and www -> apex stay on the same domain.

server {
    listen 80;  listen [::]:80;
    server_name incolo.si www.incolo.si;
    return 301 https://incolo.si$request_uri;
}
server {
    listen 80;  listen [::]:80;
    server_name incolosystems.com www.incolosystems.com;
    return 301 https://incolosystems.com$request_uri;
}

server {
    listen 443 ssl;  listen [::]:443 ssl;
    server_name www.incolo.si;
    include /etc/nginx/incolo-ssl.inc;
    return 301 https://incolo.si$request_uri;
}
server {
    listen 443 ssl;  listen [::]:443 ssl;
    server_name www.incolosystems.com;
    include /etc/nginx/incolo-ssl.inc;
    return 301 https://incolosystems.com$request_uri;
}

server {
    listen 443 ssl;  listen [::]:443 ssl;
    server_name incolo.si incolosystems.com;
    include /etc/nginx/incolo-ssl.inc;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF
```

### 4. Test, then reload

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Reload only runs if the test passes. If `nginx -t` reports an error, nothing changes on the live site. Fix the error, or put the backup back (see Rollback).

### 5. Check both domains

```bash
for u in https://incolo.si/ https://incolosystems.com/ https://incolosystems.com/privacy http://incolosystems.com/ https://www.incolosystems.com/ https://www.incolo.si/; do curl -s -o /dev/null -w "%{http_code} %{redirect_url}  ← $u\n" "$u"; done
```

Expected:

```
200   ← https://incolo.si/
200   ← https://incolosystems.com/
200   ← https://incolosystems.com/privacy
301 https://incolosystems.com/  ← http://incolosystems.com/
301 https://incolosystems.com/  ← https://www.incolosystems.com/
301 https://incolo.si/  ← https://www.incolo.si/
```

Then run the full check against the new domain:

```bash
bash /home/opc/incolo-site2/scripts/verify-prod.sh https://incolosystems.com
```

### 6. Confirm certificate renewal still works

```bash
sudo certbot renew --dry-run
```

It should end with "Congratulations, all simulated renewals succeeded".

## Rollback

```bash
sudo cp ~/backups/incolo.conf.<date-time> /etc/nginx/conf.d/incolo.conf && sudo nginx -t && sudo systemctl reload nginx
```

## Google and other approvals

- **Google sign-in app (OAuth consent screen → Branding):** under Authorized domains, add `incolosystems.com`. You can then use `https://incolosystems.com`, `https://incolosystems.com/privacy` and `https://incolosystems.com/terms` as the home page, privacy and terms links. Google needs the domain verified in Search Console under the same Google account. incolosystems.com already has a `google-site-verification` DNS record, so add it as a **Domain** property in Search Console and it should verify straight away.
- **Meta / Facebook Business:** add `incolosystems.com` under Brand safety → Domains and choose **DNS TXT record** verification. Add the record at GoDaddy. incolo.si stays verified as it is.
- **Other reviewers** (payment gateways, app stores, DUNS and so on) can now open `https://incolosystems.com` and see the full site, privacy policy and terms on the same domain as your `@incolosystems.com` email.

## Search engines (canonical domain)

Every page names `https://incolo.si` as its canonical address (`SITE_URL` in `.env`, default in `data/site.json`). Google therefore treats incolosystems.com as a copy of incolo.si: it doesn't penalise the duplicate, and it keeps ranking incolo.si as it does today. Reviewers and visitors on incolosystems.com don't see this.

To make incolosystems.com the main domain for Google instead, set `SITE_URL=https://incolosystems.com` in the server's `.env`, then run `npm run build` and `sudo systemctl restart incolo`. Then submit `https://incolosystems.com/sitemap.xml` in Search Console. Google moves its listings over a few weeks.
