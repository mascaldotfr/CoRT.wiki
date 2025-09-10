## Intro

https://mascaldotfr.github.io/CoRT is slow, because the site resources are stored for only 10 minutes in your browser cache. See also [this page](https://github.com/orgs/community/discussions/11884) for filed complaints.

That leads to :rofl: stuff like issue [#20](https://github.com/mascaldotfr/CoRT/issues/20) where a player hasn't received a balance update, or if you're on Regnum's discord, [check this out](https://discord.com/channels/542061814704373782/542118747901788193/1415012659803324588) (*the javascript behind changed, but not the css*).

Because I need to store API files anyway, there is a _faster_ copy at https://hail.thebus.top/CoRT/. It's not faster actually, it _feels_ faster because it has sensible caching options, and you're more likely to get the freshest update.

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
                location ^~ /CoRT/var {
                        # API stuff, including JSONs, always revalidate but
                        # keep in cache if unchanged.  Stops right here for all
                        # things in /CoRT/var
                        gzip_static on;
                        add_header Cache-Control "no-cache, must-revalidate";
                        add_header Access-Control-Allow-Origin *;
                }
                location ~* \.(html|css|js|png|jpg|json)$ {
                        # Trainer JSONs fall in this rule
                        # Cache 10 mins fresh, then keep showing old version
                        # while quietly fetching updates for next visit.
                        add_header Cache-Control "public, max-age=600, stale-while-revalidate=3600";
                }
}
```

### Apache

AI-generated, but makes sense:

```apache
# API stuff, including JSONs, always revalidate but
# keep in cache if unchanged.  Stops right here for all
# things in /CoRT/var
<Location "/CoRT/var">
    Header set Cache-Control "no-cache, must-revalidate"
    Header set Access-Control-Allow-Origin "*"

    # Imitate nginx 'gzip_static on' — serve pre-compressed .gz if exists
    <IfModule mod_rewrite.c>
        RewriteEngine On
        RewriteCond %{HTTP:Accept-Encoding} \bgzip\b
        RewriteCond %{REQUEST_FILENAME}.gz -f
        RewriteRule ^(.+)$ $1.gz [QSA,L]
        <FilesMatch "\.gz$">
            Header set Content-Encoding gzip
            # Minimal type handling — extend if more mime types needed
            ForceType application/javascript
            ForceType text/css
            ForceType application/json
            ForceType text/html
        </FilesMatch>
    </IfModule>
</Location>

# Trainer JSONs fall in this rule
# Cache 10 mins fresh, then keep showing old version
# while quietly fetching updates for next visit.
<LocationMatch "/CoRT/.*\.(html|css|js|png|jpg|json)$">
    Header set Cache-Control "public, max-age=600, stale-while-revalidate=3600"
</LocationMatch>

# Global: enable access log and on-the-fly compression for /CoRT/
CustomLog /var/log/apache2/cortdata.log combined
<IfModule mod_deflate.c>
    <Location "/CoRT/">
        AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json image/png image/jpeg
    </Location>
</IfModule>
```
