# Web Server Configuration

The web root should be the **`public/` folder**. Everything else – `config/`, `storage/`, `src/`, `templates/`, `addons/`, `bin/`, `database/` – must not be reachable from the web.

`public/index.php` is the single front controller. All requests that aren't real files are routed through it.

## Apache

`public/.htaccess` is included. Enable `mod_rewrite` and allow overrides for the `public/` directory:

```apache
<VirtualHost *:443>
    ServerName help.example.com
    DocumentRoot /var/www/BAKKBONE-Help-Centre/public
    <Directory /var/www/BAKKBONE-Help-Centre/public>
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

### Shared hosting where you can't change the document root

Upload the folder's *contents* into the web root (for example `public_html`). The root `.htaccess` rewrites requests into `public/`, and each private folder carries its own `.htaccess` that denies access. If rewriting isn't available at all, the root `index.php` acts as a fallback entry point.

The installer checks that private folders are blocked and warns you if they aren't.

## nginx

```nginx
server {
    listen 443 ssl http2;
    server_name help.example.com;
    root /var/www/BAKKBONE-Help-Centre/public;
    index index.php;
    client_max_body_size 25m;

    location / { try_files $uri $uri/ /index.php?$query_string; }
    location ~ \.php(/|$) {
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        fastcgi_param HTTP_AUTHORIZATION $http_authorization;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }
    location ~ /\. { deny all; }
}
```

- `HTTP_AUTHORIZATION` must be passed through so `Authorization: Bearer …` API keys work.
- nginx ignores `.htaccess`. **The root must be `public/`**, or private folders will be exposed.
- Set `client_max_body_size` at least as large as your maximum attachment size.

## IIS

Point the site's physical path at `public/` and add a URL Rewrite rule that sends requests for non-existent files and folders to `index.php`. As with nginx, the private folders are only protected if the site root is `public/`.

## Pretty URLs

With rewriting, URLs look like `/panel/tickets/12`. Without it, they look like `/index.php/panel/tickets/12`.

The installer detects which works and sets `'pretty_urls'` in `config/config.php`. If links break after moving servers, set it to `false`:

```php
'pretty_urls' => false,
```

## Behind a proxy, load balancer or Cloudflare

Add the proxy IP addresses so client IPs and HTTPS are detected correctly:

```php
'trusted_proxies' => ['10.0.0.5', '10.0.0.6'],
```

`['*']` trusts every proxy. Use it behind Cloudflare **only** if the origin server can't be reached directly – otherwise anyone can forge their IP address, which weakens login throttling and API key IP restrictions.

## Upload size

Attachment uploads are limited by both the help desk setting (**Admin → Settings → Attachments → Maximum file size**) and PHP's `upload_max_filesize` and `post_max_size`. Raise all three together, plus `client_max_body_size` on nginx.

## Security headers

The application sends its own Content-Security-Policy, HSTS (over HTTPS), `X-Frame-Options` and `X-Content-Type-Options` headers. You don't need to add them in the server config; if you do, make sure they don't conflict. See [[Security]].
