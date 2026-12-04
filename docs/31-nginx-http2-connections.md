# Nginx HTTP/2 Connections

The [previous chapter](21-nginx-http1-connections.md) demonstrated HTTP/1.1 connections — non-persistent, persistent (sequential), and pipelining. Non-persistent connections open a new TCP connection for every resource. Persistent connections reuse a single connection, but requests are still processed **one at a time** (or in strict order with pipelining). HTTP/2 solves this with **multiplexing**: multiple requests and responses flow over a single connection **simultaneously**, without waiting for each other.

This chapter puts HTTP/2 into practice using Nginx. We configure HTTPS (required for HTTP/2 in browsers), verify the protocol is active, and observe multiplexing in action.


## Why HTTPS Is Required

Browsers only support HTTP/2 over TLS (HTTPS). While the HTTP/2 specification allows unencrypted connections (`h2c`), no major browser implements this. This chapter uses a self-signed certificate for local testing.

You *can* enable `http2 on` in Nginx without TLS and use curl's `--http2-prior-knowledge` flag to speak HTTP/2 directly over plain HTTP. "Prior knowledge" means the client assumes the server supports HTTP/2 and starts speaking it immediately, skipping any negotiation. This works because curl and the server agree upfront. However, browsers never do this — they rely on the TLS handshake (specifically ALPN) to discover HTTP/2 support. Since no browser supports `h2c`, it has no practical use for serving web pages.


## Project Setup

Create a working directory:

    mkdir nginx-http2
    cd nginx-http2

Inside this directory, create the following structure:

    nginx-http2/
    ├── default.conf
    ├── certs/
    └── content/
        ├── index.html
        ├── style.css
        └── app.js

Create the directories:

    mkdir content certs

### Content Files

Reuse the same files from the [HTTP/1.1 chapter](21-nginx-http1-connections.md#project-setup), or create them:

```html
<!-- content/index.html -->

<!DOCTYPE html>
<html>
<head>
  <title>HTTP/2 Demo</title>
  <link rel="stylesheet" href="/style.css">
  <script src="/app.js"></script>
</head>
<body>
  <h1>HTTP/2 Connections Demo</h1>
  <p>This page references two additional resources: a stylesheet and a script.</p>
</body>
</html>
```

```css
/* content/style.css */

body {
  font-family: system-ui, sans-serif;
  margin: 2rem auto;
  max-width: 720px;
}
```

```javascript
// content/app.js

console.log("app.js loaded");
```

### Self-Signed Certificate

Generate a self-signed certificate for local testing:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/server.key -out certs/server.crt \
  -subj "/CN=localhost"
```

This creates `server.key` (private key) and `server.crt` (certificate) in the `certs/` directory.

### Nginx Configuration

```nginx
# default.conf

server {
    listen 443 ssl;
    http2 on;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    root /usr/share/nginx/html;
    index index.html;
}
```

Key directives:

| Directive | Purpose |
| --- | --- |
| `listen 443 ssl` | Listens on port 443 with TLS enabled |
| `http2 on` | Enables HTTP/2 for this server block |
| `ssl_certificate` | Path to the TLS certificate |
| `ssl_certificate_key` | Path to the TLS private key |

> **Note:** In older versions of Nginx (before 1.25.1), HTTP/2 was enabled with `listen 443 ssl http2` instead of the separate `http2 on` directive. The separate directive is the current recommended approach.

### Running the Container

```bash
docker run -d --name nginx-h2 -p 8443:443 \
  -v "$(pwd)/content:/usr/share/nginx/html:ro" \
  -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
  -v "$(pwd)/certs:/etc/nginx/certs:ro" \
  nginx:1.30.8
```

Verify the server is running by requesting the page:

```bash
curl -k https://localhost:8443/
```

You should see the HTML content of `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Connection Demo</title>
  <link rel="stylesheet" href="/style.css">
  <script src="/app.js"></script>
</head>
<body>
  <h1>HTTP Connections Demo</h1>
  <p>This page references two additional resources: a stylesheet and a script.</p>
</body>
</html>
```

The `-k` flag tells curl to accept the self-signed certificate.

## Verifying HTTP/2

### With curl

```bash
curl -sk -I --http2 https://localhost:8443/index.html
```

Look for the protocol in the response:

```
HTTP/2 200
server: nginx/1.30.8
content-type: text/html
content-length: 294
```

The `HTTP/2` status line confirms the server is using HTTP/2. Compare this with HTTP/1.1, where the status line would show `HTTP/1.1 200 OK`.

### With verbose output

```bash
curl -vsk --http2 https://localhost:8443/index.html 2>&1 | grep -E "ALPN|HTTP/2|< "
```

Key lines to look for:

```
* ALPN: offers h2,http/1.1
* ALPN: server accepted h2
* using HTTP/2
< HTTP/2 200
```

**ALPN** (Application-Layer Protocol Negotiation) is a TLS extension that lets the client and server agree on the application protocol during the TLS handshake. The client offers `h2` (HTTP/2) and `http/1.1`; the server picks `h2`.

## Multiplexing in Action

In HTTP/1.1, the client either opens multiple connections or sends requests one at a time. HTTP/2 **multiplexes** multiple requests over a single connection — they are sent and received concurrently as independent **streams**.

### Sequential Requests over HTTP/2

```bash
curl -vsk --http2 https://localhost:8443/index.html https://localhost:8443/style.css https://localhost:8443/app.js 2>&1
```

Look for:

```
* Connection #0 to host localhost left intact
* Re-using existing connection with host localhost
* [HTTP/2] [1] OPENED stream for https://localhost:8443/style.css
* Re-using existing connection with host localhost
* [HTTP/2] [3] OPENED stream for https://localhost:8443/app.js
```

All three requests use **one connection**, and each gets its own **stream ID**. Unlike HTTP/1.1 pipelining, these streams are independent — a slow response on one stream does not block the others.

### Comparison with HTTP/1.1

| | HTTP/1.1 non-persistent | HTTP/1.1 persistent | HTTP/1.1 pipelining | HTTP/2 |
| --- | --- | --- | --- | --- |
| TCP connections for 3 resources | 3 | 1 | 1 | 1 |
| Requests per connection | 1 | 3 (sequential) | 3 (back-to-back) | 3 (concurrent) |
| Waits between requests | N/A | Yes | No | No |
| Head-of-line blocking (HTTP layer) | No | No | Yes | No |
| Head-of-line blocking (TCP layer) | No | No | Yes | Yes |
| Supported by browsers | Yes | Yes | No (effectively abandoned) | Yes |

> **Note:** HTTP/2 eliminates head-of-line blocking at the HTTP layer by using independent streams. However, because HTTP/2 runs over a single TCP connection, a lost TCP packet still blocks all streams until it is retransmitted — this is TCP-level head-of-line blocking. HTTP/3 (which uses QUIC over UDP) eliminates this as well.

### Observing with Chrome DevTools

To see HTTP/2 in action in a browser:

1. Open Chrome and navigate to `https://localhost:8443/` (accept the self-signed certificate warning).
2. Open DevTools (**F12**) → **Network** tab.
3. Right-click any column header and enable **Protocol**.
4. Refresh the page.

You should see `h2` in the Protocol column for all three resources (`index.html`, `style.css`, `app.js`). In the **Connection ID** column (also available via right-click), all requests share the same connection.

### Packet-Level View

Since HTTP/2 runs over TLS, a normal packet capture only shows encrypted TLS records. The technique for capturing and decrypting TLS traffic in Wireshark is covered in [Nginx HTTPS — Packet-Level View](29-nginx-https.md#packet-level-view). The same approach applies here — capture with `tcpdump`, export session keys with `SSLKEYLOGFILE`, and load them in Wireshark.

**Step 1:** Start a packet capture in a separate terminal:

```bash
sudo tcpdump -i lo -nn -q port 8443 -w http2-multiplexing.pcap
```

**Step 2:** In another terminal, fetch all three resources while exporting the TLS keys:

```bash
SSLKEYLOGFILE=http2-keys.log curl -sk --http2 https://localhost:8443/index.html https://localhost:8443/style.css https://localhost:8443/app.js -o /dev/null -o /dev/null -o /dev/null
```

**Step 3:** Stop `tcpdump` (Ctrl+C), then open the `.pcap` file in Wireshark and load `http2-keys.log` as the TLS key log (see [decryption steps](29-nginx-https.md#with-decryption)).

With decryption enabled, you should see:

- **HEADERS** frames for each request (`GET /index.html`, `GET /style.css`, `GET /app.js`)
- **DATA** frames carrying the response bodies
- **Stream IDs** (1, 3, 5) showing each request is an independent stream on the same connection

Compare this with the HTTP/1.1 captures from the [previous chapter](21-nginx-http1-connections.md) — there you saw separate TCP connections or sequential requests. Here, everything flows through **one connection** with multiplexed streams.

## Cleanup

```bash
docker rm -f nginx-h2
```

---

[← Previous: Squid Forward Proxy](30-squid-forward-proxy.md)
