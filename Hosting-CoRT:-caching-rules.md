## Intro

https://mascaldotfr.github.io/CoRT is slow, because the site resources are stored for only 10 minutes in your browser cache. See also [this page](https://github.com/orgs/community/discussions/11884) for filed complaints.

That leads to :rofl: stuff like issue [#20](https://github.com/mascaldotfr/CoRT/issues/20) where a player hasn't received a balance update, or if you're on Regnum's discord, [check this out](https://discord.com/channels/542061814704373782/542118747901788193/1415012659803324588) (*the javascript behind changed, but the accompanying CSS change hasn't*).

Because I need to store API files anyway, there is a _faster_ copy at https://hail.thebus.top/CoRT/. It's not faster actually, it _feels_ faster because it has sensible caching options, and you're more likely to get the freshest update.

## I tried things...

### We don't cache bust here

For starters on cache busting : https://www.keycdn.com/support/what-is-cache-busting

I'm in this situation because CoRT was meant to be only a single page thing, so back in the day I saw no point in using something like [Vite](https://vite.dev/) to fix the issue. Also it has two drawbacks: 

1. I lose the ability to modify CoRT from anywhere, requiring to have a full JS+npm stack installed, ports publicly opened (yeah, I sometimes use my own VPS to modify CoRT) etc. I don't want to lose that freedom.
2. The userbase is too small and the issue too rare to refactor everything from the ground up.

### It's done

On top of that, CoRT is considered feature complete as maintaining it (with the addition of discord bots and stuff) is already taking time. Changes will be minimal, as more [CLS](https://web.dev/articles/cls?hl=en) and JS performance issues have been fixed recently. Expect only bosses updates and balance changes from times to times.

Some `Cache-Control` magic should be good enough.

## Spill the beans!

### Caddy

```caddy
cort.thebus.top {                                                                                                                                                                                              
        root * /var/www/cort.thebus.top                                                                                                                                                                                                                                                                                                                                  
        file_server                                                                                                                                                                                            
        import gzip                                                                                                                                                                                            
                                                                                                                                                                                                               
        # Execute all PHP stuff in /api. CORS and caching is dealt with by PHP                                                                                                                                 
        # scripts themselves                                                                                                                                                                                   
        @phpFiles path_regexp phpfiles ^/api/.*\.php$                                                                                                                                                          
        handle @phpFiles {                                                                                                                                                                                     
                php_fastcgi unix//run/php/php-fpm.sock                                                                                                                                                         
        }                                                                                                                                                                                                      
                                                                                                                                                                                                               
        # API static stuff, including JSONs. Always revalidate but keep in                                                                                                                                     
        # cache if unchanged. Stops right here for all things in /api/                                                                                                                                         
        handle /api/var/* {                                                                                                                                                                                    
                header Cache-Control "no-cache, must-revalidate"                                                                                                                                               
                header Access-Control-Allow-Origin *                                                                                                                                                           
                file_server {                                                                                                                                                                                  
                        precompressed gzip                                                                                                                                                                     
                }                                                                                                                                                                                              
        }                                                                                                                                                                                                      
                                                                                                                                                                                                               
        # All the rest. Cache 60 mins fresh, then keep showing old version                                                                                                                                     
        # while quietly fetching updates for next visit.                                                                                                                                                       
        handle {                                                                                                                                                                                               
                header Cache-Control "public, max-age=3600, stale-while-revalidate=86400"                                                                                                                      
        }                                                                                                                                                                                                      
                                                                                                                                                                                                               
}
```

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
                        # Cache 1h fresh, then keep showing old version while quietly fetching
                        # updates for the next visit for the next 24 hours.
                        add_header Cache-Control "public, max-age=3600, stale-while-revalidate=86400";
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
    Header set Cache-Control "public, max-age=3600, stale-while-revalidate=86400"
</LocationMatch>

# Global: enable access log and on-the-fly compression for /CoRT/
CustomLog /var/log/apache2/cortdata.log combined
<IfModule mod_deflate.c>
    <Location "/CoRT/">
        AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json image/png image/jpeg
    </Location>
</IfModule>
```
