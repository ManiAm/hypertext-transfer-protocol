# Squid Forward Proxy

[HTTP Intermediaries](09-http-intermediaries.md) introduced forward proxies — intermediaries that sit between the client and the Internet, forwarding requests on behalf of the client. This hands-on chapter puts that concept into practice using **Squid**, the most widely used open-source forward proxy.

> **Why Squid instead of Nginx?** Nginx is primarily a web server and reverse proxy. While it can be configured as a forward proxy with third-party modules, this is not its intended use case. Squid is purpose-built for forward proxying — it natively supports HTTP CONNECT tunneling, caching, access control lists, and client authentication.

## Project Setup

Create a working directory:

    mkdir squid-proxy
    cd squid-proxy

Inside this directory, create the Squid configuration file:

    squid-proxy/
    └── squid.conf

### Squid Configuration

```squid
# squid.conf

# Listen on port 3128 (the conventional Squid port)
http_port 3128

# Access control lists
acl localnet src 172.16.0.0/12    # Docker network range
acl localnet src 10.0.0.0/8       # Private network range
acl SSL_ports port 443
acl Safe_ports port 80             # HTTP
acl Safe_ports port 443            # HTTPS

# Security rules
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports

# Allow local network, deny everything else
http_access allow localnet
http_access deny all

# Caching (basic)
cache_mem 64 MB
maximum_object_size 50 MB

# Logging
access_log stdio:/var/log/squid/access.log squid
```

Key directives:

| Directive                | Purpose |
| ------------------------ | ------- |
| `http_port 3128`         | The port Squid listens on — 3128 is the conventional default |
| `acl`                    | Defines named access control lists (source IPs, ports, domains) |
| `http_access allow/deny` | Rules that permit or block requests based on ACLs — evaluated in order, first match wins |
| `cache_mem`              | Amount of memory dedicated to caching frequently accessed objects |
| `CONNECT`                | The HTTP method used for HTTPS tunneling — Squid supports this natively |

> **Note:** The `http_access` rules are evaluated **top to bottom**. The first matching rule wins. Always end with `http_access deny all` as a safety net.

### Running the Container

```bash
docker run -d --name squid-proxy -p 3128:3128 \
  -v "$(pwd)/squid.conf:/etc/squid/squid.conf:ro" \
  ubuntu/squid:latest
```

Verify Squid is running:

```bash
docker logs squid-proxy 2>&1 | tail -5
```

You should see a line like `Accepting HTTP Socket connections at local=[::]:3128`.

## Using the Forward Proxy

### Basic Request Through the Proxy

Tell curl to send the request through the proxy using the `-x` flag:

```bash
curl -v -x http://localhost:3128 http://example.com/
```

What to look for in the verbose output:

```
* Connected to localhost (127.0.0.1) port 3128
> GET http://example.com/ HTTP/1.1
> Host: example.com
> Proxy-Connection: Keep-Alive
```

Notice:
- Curl connects to **localhost:3128** (the proxy), not to example.com directly.
- The request line contains the **full URL** (`http://example.com/`), not just the path. This is how the proxy knows where to forward the request.

The response includes Squid-specific headers:

```
< X-Cache: MISS from squid-proxy
< Via: 1.1 squid-proxy (squid/6.10)
```

| Header          | Meaning |
| --------------- | ------- |
| `X-Cache: MISS` | The response was fetched from the origin server (not from cache) |
| `X-Cache: HIT`  | The response was served from Squid's cache |
| `Via`           | Identifies the proxy in the response chain — required by RFC 9110 for intermediaries |

### Observing Caching

Send the same request again:

```bash
curl -s -x http://localhost:3128 -o /dev/null -D - http://example.com/
```

Look for `X-Cache: HIT` — the second request is served from Squid's cache without contacting the origin server.

### HTTPS Through the Proxy (CONNECT Tunneling)

For HTTPS, the proxy cannot read the encrypted content. Instead, it uses the HTTP **CONNECT** method to establish a tunnel (see [HTTP Tunneling](11-http-tunneling.md)):

```bash
curl -v -x http://localhost:3128 https://example.com/
```

What to look for:

```
* CONNECT example.com:443 HTTP/1.1
< HTTP/1.1 200 Connection established
* SSL connection using TLSv1.3
```

The proxy receives `CONNECT example.com:443`, opens a TCP connection to `example.com:443`, and then blindly relays encrypted bytes in both directions. The proxy cannot cache or inspect HTTPS traffic — it only sees the destination hostname and port.

## Access Control

Squid's power comes from its ACL system. ACLs define **what to match**, and `http_access` rules define **what to do** when a match occurs.

### Blocking Specific Domains

Add these lines to `squid.conf` (before the `http_access allow localnet` line):

```squid
acl blocked_sites dstdomain .reddit.com .youtube.com
http_access deny blocked_sites
```

Reload Squid:

```bash
docker exec squid-proxy squid -k reconfigure
```

Test:

```bash
curl -x http://localhost:3128 http://reddit.com/
# Returns: 403 Forbidden (ERR_ACCESS_DENIED)

curl -x http://localhost:3128 http://example.com/
# Returns: 200 OK (still allowed)
```

### Restricting by Time

```squid
acl business_hours time MTWHF 09:00-17:00
acl social_media dstdomain .twitter.com .facebook.com
http_access deny social_media !business_hours
```

This blocks social media outside business hours.

### Common ACL Types

| ACL type    | Matches on          | Example |
| ----------- | ------------------- | ------- |
| `src`       | Client IP address   | `acl office src 192.168.1.0/24` |
| `dstdomain` | Destination domain  | `acl blocked dstdomain .example.com` |
| `port`      | Destination port    | `acl SSL_ports port 443` |
| `time`      | Day and time        | `acl workhours time MTWHF 09:00-17:00` |
| `url_regex` | URL pattern (regex) | `acl ads url_regex -i ads\|tracking` |
| `method`    | HTTP method         | `acl purge method PURGE` |

## Viewing Proxy Logs

Squid logs every request to its access log:

```bash
docker exec squid-proxy tail -5 /var/log/squid/access.log
```

Example output:

```
1733543210.123    150 172.17.0.1 TCP_MISS/200 1256 GET http://example.com/ - HIER_DIRECT/93.184.216.34 text/html
1733543215.456      1 172.17.0.1 TCP_HIT/200 1256 GET http://example.com/ - HIER_NONE/- text/html
```

| Field              | First request                    | Second request |
| ------------------ | -------------------------------- | --- |
| Response time (ms) | `150`                            | `1` |
| Cache result       | `TCP_MISS` (fetched from origin) | `TCP_HIT` (served from cache) |
| Status             | `200`                            | `200` |
| Hierarchy          | `HIER_DIRECT` (contacted origin) | `HIER_NONE` (no origin contact) |

The second request is dramatically faster because it was served entirely from cache.

## Cleanup

```bash
docker rm -f squid-proxy
```

---

[← Previous: Nginx HTTPS](29-nginx-https.md) | [Next: Nginx HTTP/2 Connections →](31-nginx-http2-connections.md)
