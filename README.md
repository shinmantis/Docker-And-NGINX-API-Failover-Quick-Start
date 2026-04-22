# Docker + NGINX API Failover Quick Start

This guide documents a generic Docker Compose and NGINX failover setup for routing API traffic through a stable internal hostname.

The examples use generic names so they can be shared publicly without exposing product-specific details.

---

# Goal

Create a stable internal API endpoint such as:

```text
https://MyApiSANName:5055
```

that always points to an NGINX proxy host, while NGINX decides whether to forward traffic to:

- a preferred local/dev API instance
- or a backup remote API instance

This removes the need to keep changing Docker `extra_hosts` entries between different backend API machines.

---

# Architecture Overview

```text
Client / Container
    ↓
MyApiSANName:5055
    ↓
NGINX proxy host
    ↓
Primary API: 10.0.0.155:5055
Backup API:  10.0.0.252:5055
```

The hostname stays stable.

Only NGINX decides which backend receives traffic.

---

# Why This Helps

Without a proxy, Docker Compose might need to switch between values like:

```yaml
extra_hosts:
  - "MyApiSANName:10.0.0.155"
```

and later:

```yaml
extra_hosts:
  - "MyApiSANName:10.0.0.252"
```

With the proxy pattern, Docker always points to the NGINX host:

```yaml
extra_hosts:
  - "MyApiSANName:10.0.0.83"
```

and NGINX handles local/remote failover internally.

---

# 1. Update Docker Compose Ports for the NGINX Proxy

In the `btcpay-proxy` (or equivalent NGINX service), expose the API proxy port.

Example:

```yaml
services:
  btcpay-proxy:
    image: nginx:alpine
    ports:
      - "443:443"
      - "5055:5055"
```

This keeps standard HTTPS on `443` and exposes the API proxy listener on `5055`.

---

# 2. Mount the NGINX Config Directory Cleanly

Instead of mounting a single config file, mount the whole config directory so multiple `.conf` files can be used.

Recommended:

```yaml
services:
  btcpay-proxy:
    volumes:
      - /home/youruser/docker/nginx:/etc/nginx/conf.d:ro
      - /home/youruser/docker/certificates/btcpayserver.crt:/etc/nginx/certs/btcpayserver.crt:ro
      - /home/youruser/docker/certificates/btcpayserver.key:/etc/nginx/certs/btcpayserver.key:ro
      - /home/youruser/docker/certificates/api.crt:/etc/nginx/certs/api.crt:ro
      - /home/youruser/docker/certificates/api.key:/etc/nginx/certs/api.key:ro
```

This allows you to keep files separate, for example:

```text
/home/youruser/docker/nginx/
  btcpay.conf
  api-failover.conf
```

---

# 3. Update Docker Compose extra_hosts

Any container that needs to call the API through the stable hostname should point to the NGINX host, not directly to the API host.

Example:

```yaml
extra_hosts:
  - "MyApiSANName:10.0.0.83"
```

Where:

- `MyApiSANName` = stable internal hostname
- `10.0.0.83` = NGINX proxy host IP

Do NOT point this directly to the API backend anymore.

---

# 4. Add extra_hosts to Other Services That Need the Hostname

If other services also need to resolve `MyApiSANName`, add the same mapping to their Compose section as well.

For example:

```yaml
services:
  btcpayserver:
    extra_hosts:
      - "MyApiSANName:10.0.0.83"
```

Important:

- `extra_hosts` is per service
- adding it to one service does not automatically apply it to all containers

---

# 5. Create the API Failover NGINX Config

Create a second config file such as:

```text
/home/youruser/docker/nginx/api-failover.conf
```

Example content:

```nginx
upstream api_backend {
    server 10.0.0.155:5055 max_fails=2 fail_timeout=10s;
    server 10.0.0.252:5055 backup;
}

server {
    listen 5055 ssl;
    server_name MyApiSANName;

    add_header X-Proxy-Route api-failover always;

    ssl_certificate      /etc/nginx/certs/api.crt;
    ssl_certificate_key  /etc/nginx/certs/api.key;

    location / {
        proxy_pass https://api_backend;

        proxy_ssl_server_name on;
        proxy_ssl_name MyApiSANName;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_next_upstream error timeout http_502 http_503 http_504;
    }
}
```

---

# 6. Keep BTCPay and API Certificates Separate

Use different certificates for different hostnames when needed.

Example:

- `btcpay.conf` uses the BTCPay certificate
- `api-failover.conf` uses the API certificate

Example in `api-failover.conf`:

```nginx
ssl_certificate      /etc/nginx/certs/api.crt;
ssl_certificate_key  /etc/nginx/certs/api.key;
```

This is important when the API hostname is different from the BTCPay hostname.

---

# 7. Recreate the NGINX Proxy Container

After changing mounted files or ports, recreate the proxy container:

```bash
docker compose up -d --force-recreate btcpay-proxy
```

If only config changed and the container already sees the file, a reload may be enough:

```bash
docker exec -it btcpay-proxy nginx -t
docker exec -it btcpay-proxy nginx -s reload
```

---

# 8. Verify NGINX Loaded the New Config

Check that the API failover listener is present:

```bash
docker exec -it btcpay-proxy sh -c 'nginx -T | grep -n "listen 5055\|server_name MyApiSANName"'
```

You should see something like:

```text
listen 5055 ssl;
server_name MyApiSANName;
```

---

# 9. Test the API Proxy Path

Example curl test:

```bash
curl -vk --resolve MyApiSANName:5055:10.0.0.83 https://MyApiSANName:5055/swagger
```

Expected success indicators may include:

- HTTP `301` or `200`
- a Swagger redirect
- the custom header:

```text
X-Proxy-Route: api-failover
```

That header proves traffic is going through the intended NGINX failover block.

---

# 10. Test Failover Behavior

To verify backup routing:

1. Confirm traffic works while the primary API is online
2. Stop the primary API
3. Repeat the same request
4. Confirm the backup API responds

Example primary/backup config:

```nginx
upstream api_backend {
    server 10.0.0.155:5055 max_fails=2 fail_timeout=10s;
    server 10.0.0.252:5055 backup;
}
```

Behavior:

- NGINX prefers `10.0.0.155`
- if it fails enough times, NGINX temporarily marks it down
- requests are sent to `10.0.0.252`

---

# 11. Understanding max_fails and fail_timeout

Example:

```nginx
server 10.0.0.155:5055 max_fails=2 fail_timeout=10s;
```

Meaning:

- if the primary backend fails 2 times within 10 seconds
- NGINX marks it unavailable temporarily
- requests are routed to the backup server

This does not permanently disable the primary server. It will be retried again later.

---

# 12. Notes on Docker Testing

## Temporary curl containers do NOT inherit Compose extra_hosts automatically

If you test with a temporary container, you must manually include the hostname mapping:

```bash
docker run --rm -it \
  --network docker_btcpaynet \
  --add-host MyApiSANName:10.0.0.83 \
  curlimages/curl sh
```

Then test from inside:

```bash
curl -vk https://MyApiSANName:5055/swagger
```

---

# 13. Common Pitfalls

## Editing config inside the container

Do not rely on editing `/etc/nginx/conf.d/...` directly inside the running container.

Those changes are lost when the container is recreated.

Always edit the host-mounted config files instead.

## Mounting only one config file

If you mount only one file such as:

```yaml
- /home/youruser/docker/nginx/btcpay.conf:/etc/nginx/conf.d/default.conf:ro
```

then additional files in the host folder will not appear inside the container.

Mount the whole directory when you want multiple `.conf` files.

## Using the wrong certificate

If the API hostname is `MyApiSANName`, the NGINX API block must present a certificate valid for `MyApiSANName`.

Do not accidentally reuse the BTCPay certificate for the API block if the hostname differs.

---

# 14. Final Result

After the changes:

- Docker containers use one stable hostname
- NGINX handles local/remote failover
- BTCPay can call the API through the stable hostname
- app settings no longer need constant IP flipping

---

# Summary

This pattern gives you:

- stable internal hostname routing
- cleaner Docker Compose config
- API failover through NGINX
- separate NGINX configs for separate services
- simpler testing and deployment
- reduced environment churn

It is a practical approach for small distributed systems where multiple API instances may exist, but clients should only target a single stable internal hostname.
