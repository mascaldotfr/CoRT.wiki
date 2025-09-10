## Intro

https://mascaldotfr.github.io/CoRT is slow, because the site resources are stored for only 10 minutes in your browser cache. See also [this page](https://github.com/orgs/community/discussions/11884).

Because I need to store API files anyway, there is a _faster_ copy at https://hail.thebus.top/CoRT/. It's not faster actually, it _feels_ faster because it has sensible caching options.

## I tried things...

### We don't cache bust here

For starters on cache busting : https://www.keycdn.com/support/what-is-cache-busting

CoRT is more complex than you think, with somewhat intricate stuff in places. It's easy to mess up manually versioned assets. 

Another option would be using something like [Vite](https://vite.dev/). But then I lose the ability to modify CoRT from anywhere, requiring to have a full JS+npm stack installed, ports publicly opened (yeah, I sometimes use my own VPS to modify CoRT) etc. I don't want to lose that freedom. Yet it is, IMHO, the right thing(tm) to do.

Making my own versioning tool was also another option. But nope. 

### It's done

On top of that, CoRT is considered feature complete as maintaining it (with the addition of discord bots and stuff) is already taking time. Changes will be minimal from now on, as [CLS](https://web.dev/articles/cls?hl=en) and JS performance issues have been fixed recently. Expect only bosses updates and balance changes from times to times.

Some `Cache-Control` magic should be good enough.

## Spill the beans!

### Nginx

I use the following location block for CoRT (included the API block on top of that). Most resources are strictly cached and checked daily for a new version. It's 1h for bosses respawns and trainer versions. API files are cached but systematically checked for new versions.

```nginx
location ^~ /CoRT/ {
                access_log /var/log/nginx/cortdata.log main;
                gzip on;
                add_header Cache-Control "public, max-age=84600, must-revalidate";
                location ~* \.(html|css|js|png|jpg)$ {
                        # Cache 10 mins fresh, then keep showing old version while quietly fetching updates for next visit.
                        add_header Cache-Control "public, max-age=600, stale-while-revalidate=3600";
                }
                location /CoRT/var {
                        # API stuff always revalidate
                        gzip_static on;
                        add_header Cache-Control "no-cache, must-revalidate";
                        add_header Access-Control-Allow-Origin *;
                }
                # more stuff, but not relevant, for php thingies.
}
```

### Apache

AI-generated, but makes sense:

```apache
# Enable logging for /CoRT/ (Apache doesn't support per-directory access_log like Nginx)
# You may need to use SetEnvIf + CustomLog to approximate this
SetEnvIf Request_URI "^/CoRT/" cort_access

# In your main server config or VirtualHost, define a custom log for CoRT:
# CustomLog /var/log/apache2/cortdata.log combined env=cort_access

# Enable gzip compression
<IfModule mod_deflate.c>
    <Location "/CoRT/">
        # Compress text, html, javascript, css, xml
        AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css application/javascript application/json
    </Location>
</IfModule>

# Default Cache-Control for /CoRT/ (unless overridden)
<Directory "/var/www/html/CoRT">
    # Assuming your DocumentRoot is /var/www/html
    Header set Cache-Control "public, max-age=84600, must-revalidate"
</Directory>

# Override Cache-Control for static assets: html, css, js, png, jpg
<FilesMatch "\.(html|css|js|png|jpg)$">
    <If "%{REQUEST_URI} =~ m#^/CoRT/#">
        # Cache 10 mins fresh, then keep showing old version while quietly fetching updates for next visit.
        Header set Cache-Control "public, max-age=600, stale-while-revalidate=3600"
    </If>
</FilesMatch>

# Special handling for /CoRT/var (API stuff)
<Location "/CoRT/var">
    # Enable serving pre-compressed .gz files if available
    # Apache doesn't have "gzip_static" — closest is mod_negotiation + MultiViews, or use mod_rewrite to serve .gz
    # Simple approach: if .gz exists and Accept-Encoding allows, serve it
    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteCond %{HTTP:Accept-Encoding} gzip
        RewriteCond %{REQUEST_FILENAME}.gz -f
        RewriteRule ^(.*)$ $1.gz [L]
        # Set correct content encoding
        <FilesMatch "\.gz$">
            Header set Content-Encoding gzip
            Header append Vary Accept-Encoding
        </FilesMatch>
    </IfModule>

    # API: no-cache, must-revalidate
    Header set Cache-Control "no-cache, must-revalidate"

    # Allow CORS
    Header set Access-Control-Allow-Origin "*"
</Location>
```
