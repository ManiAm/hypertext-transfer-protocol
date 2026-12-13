# Nginx Response Compression

[HTTP Entities](07-http-entities.md) explained how content encoding compresses the response body end-to-end between server and client. The [previous chapter](22-nginx-content-negotiation.md) introduced the `Accept-Encoding` header as one of the negotiation dimensions. This chapter puts compression into practice using Nginx.

By default, Nginx serves responses **uncompressed**. When compression is enabled, Nginx checks the client's `Accept-Encoding` header, compresses the response body, and adds a `Content-Encoding` header to tell the client which algorithm was used.

Compression works best on **text-based content** — HTML, CSS, JavaScript, JSON, XML. Binary formats like images and videos are already compressed and see little benefit.

## Project Setup

Create a working directory:

```bash
mkdir nginx-compression
cd nginx-compression
```

Inside this directory, create the following structure:

```text
nginx-compression/
└── default.conf
```

### Nginx Configuration

The configuration enables gzip compression and lists the MIME types to compress:

```nginx
# default.conf

gzip on;                     # Enable gzip
gzip_comp_level 5;           # Compression level (1 = fastest, 9 = best ratio)
gzip_min_length 100;         # Only compress responses larger than 100 bytes
gzip_proxied any;            # Compress responses even when the request came through a proxy
gzip_vary on;                # Add 'Vary: Accept-Encoding' so caches store both versions

# MIME types to compress
gzip_types
    text/plain
    text/css
    text/javascript
    application/javascript
    application/json
    application/xml
    application/rss+xml
    application/atom+xml
    image/svg+xml;

server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;
}
```

### Running the Container

```bash
docker run -d --name nginx-compression -p 8090:80 \
    -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
    nginx:1.30.8
```

Verify the server is running by requesting the default page:

```bash
curl http://localhost:8090/
```

You should see the default Nginx welcome page HTML.

## Without Compression

Send a HEAD request (`-I`) without an `Accept-Encoding` header:

```bash
curl -I http://localhost:8090/
```

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: text/html
Content-Length: 896
Connection: keep-alive
Vary: Accept-Encoding
```

The client did not tell the server it supports compression, so Nginx returns the response **uncompressed**. The full 896 bytes are sent as-is.

> `Vary: Accept-Encoding` tells caches that the response may differ depending on the client's `Accept-Encoding` header (see [HTTP Caching](10-http-caching.md)).

### Packet-Level View

Capture the uncompressed traffic in a separate terminal:

```bash
sudo tcpdump -i lo -nn -q port 8090 -w compression-off.pcap
```

Then in another terminal:

```bash
curl -s http://localhost:8090/ -o /dev/null
```

Stop `tcpdump` (Ctrl+C). Open the `.pcap` in Wireshark — the response body is plain HTML text, readable in the packet data.

<img src="../pics/compression-off.png" alt="segment" width="900">

## With Compression

Now send the same request, but tell the server the client supports gzip:

```bash
curl -I -H "Accept-Encoding: gzip" http://localhost:8090/
```

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: text/html
Connection: keep-alive
Vary: Accept-Encoding
Content-Encoding: gzip
```

Two things changed:

1. **`Content-Encoding: gzip`** — Nginx compressed the response body with gzip before sending it.

2. **No `Content-Length`** — When Nginx compresses dynamically, it streams the response using chunked transfer encoding, so the final size is not known in advance (see [HTTP Entities](07-http-entities.md#transfer-encoding-hop-by-hop) for details on chunked encoding).

> **Note:** `Content-Type` is still `text/html` — it describes **what** the content is. `Content-Encoding` describes **how** the body is encoded. The client decompresses first (based on `Content-Encoding`), then interprets the result as HTML (based on `Content-Type`).

### Packet-Level View

Capture the compressed traffic in a separate terminal:

```bash
sudo tcpdump -i lo -nn -q port 8090 -w compression-on.pcap
```

Then in another terminal:

```bash
curl -s -H "Accept-Encoding: gzip" http://localhost:8090/ -o /dev/null
```

Stop `tcpdump` (Ctrl+C). Open the `.pcap` in Wireshark — the response body is gzip-compressed binary data, smaller in size. You will also see `Transfer-Encoding: chunked` instead of `Content-Length`, since Nginx streams the compressed output.

<img src="../pics/compression-on.png" alt="segment" width="950">

## Compression Algorithms

Nginx supports gzip out of the box. For better compression ratios, Brotli (`br`) is available through the `ngx_brotli` module. For a detailed comparison of all algorithms (gzip, deflate, Brotli, Zstandard), see [HTTP Entities — Content Encoding](07-http-entities.md#content-encoding-end-to-end).

| Algorithm   | Nginx support                | Typical use |
| ----------- | ---------------------------- | --- |
| gzip        | Built-in (`gzip on`)         | Most widely supported, works everywhere |
| Brotli (br) | Requires `ngx_brotli` module | Better compression than gzip, supported by all modern browsers |

## Cleanup

```bash
docker rm -f nginx-compression
```

---

[← Previous: Nginx Content Negotiation](22-nginx-content-negotiation.md) | [Next: Nginx Static Files →](24-nginx-static-files.md)
