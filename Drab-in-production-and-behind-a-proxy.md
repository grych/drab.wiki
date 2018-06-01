When using in production, an app is often behind an apache/nginx server for domain virtualization or balancing, so the external port (80) is different from the actual app port (i.e. 4000). The necessary mapping between the two ports is usually done by configuring a proxy.

Here there are some configuration examples for nginx and apache:

**NGINX**

```
location /drab {`
    `include proxy.conf;`
    `proxy_http_version 1.1;`
    `proxy_redirect off;`
    `proxy_pass http://drab;`
    `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`
    `proxy_set_header Host $http_host;`
    `proxy_set_header X-Cluster-Client-Ip $remote_addr;`

    `proxy_set_header Upgrade $http_upgrade;`
    `proxy_set_header Connection "upgrade";`
`}
```
