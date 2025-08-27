> [!IMPORTANT] 
> 
> This page has been moved. Please update your bookmarks.
>
> Click [here](https://docs.overleaf.com/on-premises/configuration/overleaf-toolkit/tls-proxy) to be redirected to our new on-premises documentation.

---
<details closed>
<summary>View outdated content </summary>

----

To run a Overleaf Docker image on HTTPS a reverse proxy will need to be added in front. We Recommend [Nginx](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/). [HAproxy](http://www.haproxy.org/) 1.5+ would also work. Apache seems to struggle with websockets so we don't recommend it.

## TLS Proxy for Overleaf Toolkit environment

For [Overleaf Toolkit](https://github.com/overleaf/toolkit) users, instructions to configure a TLS proxy based on NGINX can be found in the [Toolkit Documentation](https://github.com/overleaf/toolkit/blob/master/doc/tls-proxy.md).

## Example Nginx SSL config

This Nginx config is a good foundation for setting up Overleaf with HTTPS. It will deal with websockets correctly and has some sane defaults. 

It assumes Nginx is running on the same host as the docker container. If this is not the case change the value of `proxy_pass` accordingly.

```
server {
    listen 443 ssl;
    server_name    _; # Catch all, see http://nginx.org/en/docs/http/server_names.html

    server_name overleaftest.com;
    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;

    ssl_protocols               TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers   on;

    # used cloudflares ciphers https://github.com/cloudflare/sslconfig/blob/master/conf
    ssl_ciphers                 EECDH+CHACHA20:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;

    # config to enable HSTS(HTTP Strict Transport Security) https://developer.mozilla.org/en-US/docs/Security/HTTP_Strict_Transport_Security
    # to avoid ssl stripping https://en.wikipedia.org/wiki/SSL_stripping#SSL_stripping	
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains;";

    server_tokens off;

    add_header X-Frame-Options SAMEORIGIN;

    add_header X-Content-Type-Options nosniff;

    client_max_body_size 50M;

    location / {
        proxy_pass http://localhost:5000; # change to whatever host/port the docker container is listening on.
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 3m;
        proxy_send_timeout 3m;
    }
}
```

## Configuration for Overleaf to Run with SSL

You should also set the following environment variables if you are running Overleaf behind a proxy with SSL:
```
OVERLEAF_SECURE_COOKIE=true
OVERLEAF_BEHIND_PROXY=true
``` 

**Note**: starting with Overleaf CE/Server Pro `5.0.1` environment variables have been rebranded from `SHARELATEX_*` to `OVERLEAF_*`. If you're using a `4.x` version (or earlier) please use `SHARELATEX_SECURE_COOKIE` and `SHARELATEX_SECURE_COOKIE`.

</details>