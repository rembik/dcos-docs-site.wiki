# Redirects

To create a new 301 redirect, add a line to `docker/nginx/redirects-301.map`

To create a new 307 redirect, add a line to `docker/nginx/redirects-307.map`

[Nginx map redirect format](http://nginx.org/en/docs/http/ngx_http_map_module.html)

# Legacy Enterprise Wordpress Assets Redirects

Redirects for the legacy wordpress site assets are created by running
`make build-redirects`.

The command runs a script which crawls the legacy site, collects image urls on
each page, and finds them inside of `./pages` folder inside of the new project.

If a file is matched, the url is outputted to `./crawler/redirects` and if
there is no match, the url is outputted to `./crawler/broken`.

Both files created by the crawler are to be manually evaulated. Urls outputted
to `./crawler/redirects` can then be put into effect in production by adding
inside of `./docker/nginx/redirects.map`.
