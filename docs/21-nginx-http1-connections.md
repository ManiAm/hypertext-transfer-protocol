# Nginx HTTP/1.1 Connections

[HTTP Connections](03-http-connections.md) explained how HTTP/1.1 reuses TCP connections to avoid the overhead of opening a new connection for every request. This hands-on chapter puts those concepts into practice using Nginx and common command-line tools.

We cover three scenarios:

1. **Non-persistent connection** — one request, one response, connection closed.
2. **Persistent connection (sequential)** — multiple requests sent one after another over a single connection.
3. **Persistent connection (pipelining)** — multiple requests sent back-to-back without waiting for responses.

## Project Setup

Create a working directory:

```bash
mkdir nginx-connections
cd nginx-connections
```

Inside this directory, create the following structure:

```text
nginx-connections/
├── default.conf
└── content/
    ├── index.html
    ├── style.css
    └── app.js
```

We need **three separate files** so that the browser (or curl) has multiple resources to fetch for a single page. This is what lets us observe the difference between opening a new connection for each file versus reusing the same connection for all three.

Create the content directory and files:

```bash
mkdir content
```

```html
<!-- content/index.html -->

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

### Nginx Configuration

```nginx
# default.conf

server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;
}
```

### Running the Container

```bash
docker run -d --name nginx-conn -p 8085:80 \
    -v "$(pwd)/content:/usr/share/nginx/html:ro" \
    -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
    nginx:1.30.8
```

Verify the server is running by requesting the page:

```bash
curl http://localhost:8085/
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



## Scenario 1: Non-Persistent Connection

In a non-persistent connection, the client tells the server to close the TCP connection after each response. We simulate this by sending the `Connection: close` header. Because the connection closes every time, fetching three resources requires **three separate TCP connections**.

### Request

Fetch all three resources, each with `Connection: close`:

```bash
curl -v -H "Connection: close" http://localhost:8085/index.html http://localhost:8085/style.css http://localhost:8085/app.js 2>&1
```

### What to Look For

The `-v` (verbose) flag shows the full HTTP exchange. The key thing to watch is the **connection number** that curl prints (e.g. `#0`, `#1`, `#2`). Each number is a new TCP connection.

For each of the three resources, you will see the same cycle:

**1. A new connection is opened** (notice the connection number increments each time):

```text
* Connected to localhost (127.0.0.1) port 8085 (#0)   ← index.html
...
* Connected to localhost (127.0.0.1) port 8085 (#1)   ← style.css
...
* Connected to localhost (127.0.0.1) port 8085 (#2)   ← app.js
```

**2. Both the request and response include `Connection: close`:**

```text
> Connection: close        ← client asks to close after this response
...
< Connection: close        ← server confirms it will close
```

**3. The connection is closed before the next resource:**

```text
* Closing connection 0
...
* Closing connection 1
...
* Closing connection 2
```

Three resources = **three separate TCP connections**, each with its own handshake and teardown. This is the main downside of non-persistent connections.

### Packet-Level View

To see the actual TCP packets, capture them to a `.pcap` file using `tcpdump` in a separate terminal:

```bash
sudo tcpdump -i lo -nn -q port 8085 -w non-persistent.pcap
```

The `-w` flag writes raw packets to a file instead of printing them. You can open this file later in [Wireshark](https://www.wireshark.org/) for detailed analysis.

Then in another terminal, fetch all three resources:

```bash
curl -s -H "Connection: close" http://localhost:8085/index.html http://localhost:8085/style.css http://localhost:8085/app.js -o /dev/null -o /dev/null -o /dev/null
```

You should see the handshake-transfer-teardown cycle repeat **three times**:

<img src="../pics/capture-1.png" alt="segment" width="1000">

Each resource requires its own full TCP lifecycle. This is the main downside of non-persistent connections — repeated overhead for every resource on the page.



## Scenario 2: Persistent Connection (Sequential Requests)

With a persistent connection (the HTTP/1.1 default), the TCP connection stays open and is reused for subsequent requests. In sequential mode, the client waits for each response before sending the next request.

### Request

```bash
curl -v http://localhost:8085/index.html http://localhost:8085/style.css http://localhost:8085/app.js 2>&1
```

When curl is given multiple URLs, it fetches them sequentially and **reuses the same connection** (HTTP/1.1 persistent connection).

### What to Look For

Compare this with Scenario 1 — the connection number stays `#0` for all three requests.

**1. The connection is opened once:**

```text
* Connected to localhost (127.0.0.1) port 8085 (#0)
```

**2. After each response, the connection stays open** (not closed):

```text
< Connection: keep-alive
...
* Connection #0 to host localhost left intact
```

**3. The second and third requests reuse the same connection:**

```text
* Re-using existing connection! (#0) with host localhost
* Connected to localhost (127.0.0.1) port 8085 (#0)
> GET /style.css HTTP/1.1
```

```text
* Re-using existing connection! (#0) with host localhost
* Connected to localhost (127.0.0.1) port 8085 (#0)
> GET /app.js HTTP/1.1
```

All three requests use connection `#0`. In Scenario 1, you saw `#0`, `#1`, `#2` — three separate connections. Here, one connection handles everything.

### Packet-Level View

Capture packets in a separate terminal:

```bash
sudo tcpdump -i lo -nn -q port 8085 -w persistent-sequential.pcap
```

Then in another terminal:

```bash
curl -s http://localhost:8085/index.html http://localhost:8085/style.css http://localhost:8085/app.js -o /dev/null -o /dev/null -o /dev/null
```

Open the `.pcap` in Wireshark and compare it with `non-persistent.pcap` — you will see only **one** TCP handshake (SYN → SYN-ACK → ACK) instead of three. All three HTTP request/response pairs flow over that single connection.

<img src="../pics/capture-2.png" alt="segment" width="800">



## Scenario 3: Persistent Connection (Pipelining)

Pipelining sends multiple requests **back-to-back** without waiting for each response. The server must reply in the **same order** the requests were received. This is a feature of HTTP/1.1, though most browsers never adopted it due to head-of-line blocking concerns (see [doc 03](03-http-connections.md#pipelining)).

Curl does not support pipelining, so we use **netcat** (`nc`) to craft raw HTTP requests.

### Request

```bash
{
  printf "GET /index.html HTTP/1.1\r\nHost: localhost\r\n\r\n"
  printf "GET /style.css HTTP/1.1\r\nHost: localhost\r\n\r\n"
  printf "GET /app.js HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n"
} | nc localhost 8085
```

This sends all three requests over a **single connection** in rapid succession, without waiting for any response.

Note that the **third request** includes `Connection: close` to signal the server to close the connection after the final response.

### What to Look For

The output contains **three complete HTTP responses**, one after another on the same connection:

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: text/html
Content-Length: 288
Connection: keep-alive

<!DOCTYPE html>
...

HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: text/css
Content-Length: 88
Connection: keep-alive

body {
...

HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: application/javascript
Content-Length: 30
Connection: close

console.log("app.js loaded");
```

Key observations:

- **All three responses arrive on one connection** — no TCP handshakes between them.
- **Responses are in request order** — `index.html`, then `style.css`, then `app.js`. The server must maintain this order even if later responses are ready first (head-of-line blocking).
- The first two responses have `Connection: keep-alive`; the last has `Connection: close` because we requested it.

### Packet-Level View

Capture packets in a separate terminal:

```bash
sudo tcpdump -i lo -nn -q port 8085 -w pipelining.pcap
```

Then in another terminal:

```bash
{
  printf "GET /index.html HTTP/1.1\r\nHost: localhost\r\n\r\n"
  printf "GET /style.css HTTP/1.1\r\nHost: localhost\r\n\r\n"
  printf "GET /app.js HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n"
} | nc localhost 8085 > /dev/null
```

Open the `.pcap` in Wireshark — like Scenario 2, there is only **one** TCP handshake. The difference is that all three GET requests are sent in a **single TCP segment** before any response arrives. The server then sends the three responses one after another.

<img src="../pics/capture-3.png" alt="segment" width="1000">



## Comparison

| | Non-persistent | Persistent (sequential) | Persistent (pipelining) |
|---|---|---|---|
| TCP handshakes for 3 resources | 3 | 1 | 1 |
| Requests per connection | 1 | 3 | 3 |
| Connection header | `Connection: close` | `Connection: keep-alive` | `Connection: keep-alive` |
| Client waits between requests | N/A (new connection each time) | Yes (waits for each response) | No (sends all at once) |
| Head-of-line blocking | No | No | Yes (slow response blocks later ones) |
| Practical use | HTTP/1.0 default | HTTP/1.1 default | Rarely used (browsers prefer HTTP/2) |



## Cleanup

```bash
docker rm -f nginx-conn
```

---

[← Previous: Nginx Getting Started](20-nginx-getting-started.md) | [Next: Nginx Content Negotiation →](22-nginx-content-negotiation.md)
