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
                location ~ /CoRT/js/(trainertools/constants.js|bosses.js) {
                        # 1h cache for trainer versions and bosses respawns
                        add_header Cache-Control "public, max-age=3600, must-revalidate";
                }
                location /CoRT/var {
                        # API stuff always revalidate
                        gzip_static on;
                        add_header Cache-Control "no-cache, must-revalidate";
                        add_header Access-Control-Allow-Origin *;
                }
                # more stuff, but not relevant for php thingies.
}
```

### Apache

AI-generated, but makes sense:

```apache
# Main /CoRT/ location
<Location "/CoRT/">
    CustomLog /var/log/apache2/cortdata.log combined

    # Enable gzip compression (mod_deflate)
    SetOutputFilter DEFLATE

    # Default Cache-Control header
    Header set Cache-Control "public, max-age=84600, must-revalidate"
</Location>

# Specific JS files: trainertools/constants.js and bosses.js
<LocationMatch "^/CoRT/js/(trainertools/constants\.js|bosses\.js)$">
    # 1h cache for trainer versions and bosses respawns
    Header set Cache-Control "public, max-age=3600, must-revalidate"
</LocationMatch>

# /CoRT/var — API stuff
<Location "/CoRT/var">
    # Enable serving pre-compressed .gz files if available (mod_mime + mod_negotiation or mod_headers + mod_rewrite often used)
    # Apache doesn't have direct "gzip_static" — you may need mod_negotiation or handle via mod_rewrite
    # Simple approach: let mod_deflate compress on-the-fly (already enabled above), or serve .gz manually
    # Simpler approach: use nginx (-- mascal)

    # Force revalidation
    Header set Cache-Control "no-cache, must-revalidate"

    # Allow CORS
    Header set Access-Control-Allow-Origin "*"
</Location>
```
