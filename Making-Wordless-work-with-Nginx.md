When using Nginx as web server for serving the WordPress installation with Wordless you have to make sure that css and js requests are correctly redirected to the Wordless plugin.

As **[@emzo](https://github.com/emzo)** has found out, in the [example given on the WordPress Codex](http://codex.wordpress.org/Nginx#General_WordPress_rules) for and Nginx configuration there is an  offending part:

```
# Directives to send expires headers and turn off 404 error logging.
location ~* \.(js|css|png|jpg|jpeg|gif|ico)$ {
    expires 24h;
    log_not_found off;
}
```

To make Wordless work you need to edit this part, and make it look like this ( thanks  **[@emzo](https://github.com/emzo)** for the solution ):

```
# Send js and css requests to Wordless
location ~* \.(js|css)$ {
    try_files $uri /index.php?$args;
}

# Directives to send expires headers and turn off 404 error logging.
location ~* \.(png|jpg|jpeg|gif|ico)$ {
    expires 24h;
    log_not_found off;
}
```

This will correctly redirect all css/js requests to Wordless while leaving untouched other requests.