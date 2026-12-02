# Nginx WebSocket proxy headers

**Type:** Code snippet

Place the map in the Nginx `http` context and the location in the site’s `server` block. Adjust the route and upstream to your application.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

location /ws/ {
    proxy_pass http://127.0.0.1:8001;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_read_timeout 75s;
}
```

Run `sudo nginx -t` before reload. Verify a `101 Switching Protocols` response and align the read timeout with the heartbeat interval.
