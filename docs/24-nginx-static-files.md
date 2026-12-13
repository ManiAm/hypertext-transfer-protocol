# Nginx Static Files and Caching Headers

Nginx is designed to serve static files (HTML, CSS, JavaScript, images, fonts) directly from disk with minimal overhead. This chapter demonstrates how to serve static content and control browser caching using HTTP headers.

For the theory behind caching headers like `Cache-Control`, `ETag`, and `Expires`, see [HTTP Caching](10-http-caching.md).

## Project Setup

Create a working directory:

```bash
mkdir nginx-static
cd nginx-static
```

Inside this directory, create the following structure:

```text
nginx-static/
├── default.conf
└── content/
    ├── index.html
    └── style.css
```

Create the content directory and files:

```bash
mkdir content
```

```html
<!-- content/index.html -->

<!DOCTYPE html>
<html>
<head>
  <title>Static Files Demo</title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <h1>Static Files Demo</h1>
  <p>This page and its stylesheet are served directly by Nginx from disk.</p>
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

## Nginx Configuration

```nginx
# default.conf

server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;
}
```

This is the simplest configuration — Nginx serves files from the `root` directory. No application server, no proxy, just files from disk.

## Running the Container

```bash
docker run -d --name nginx-static -p 8087:80 \
    -v "$(pwd)/content:/usr/share/nginx/html:ro" \
    -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
    nginx:1.30.8
```

Verify the server is running:

```bash
curl http://localhost:8087/
```

You should see the HTML content of `index.html`.

## Default Caching Headers

Request the stylesheet and inspect the response headers:

```bash
curl -I http://localhost:8087/style.css
```

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: text/css
Content-Length: 88
Last-Modified: ...
Connection: keep-alive
ETag: "..."
Accept-Ranges: bytes
```

Even without any caching configuration, Nginx automatically includes:

- **`Last-Modified`** — when the file was last changed on disk. Browsers use this for conditional requests (`If-Modified-Since`).
- **`ETag`** — a unique identifier for this version of the file. Browsers use this for conditional requests (`If-None-Match`).
- **`Content-Length`** — the file size in bytes.

These headers allow browsers to **revalidate** cached files, but the browser will check with the server on every request since there is no `Cache-Control` or `Expires` header telling it how long to cache.

## Adding Cache-Control Headers

Update the configuration to tell browsers how long to cache static files:

```nginx
# default.conf

server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    # Cache CSS, JS, and images for 30 days
    location ~* \.(css|js|png|jpg|jpeg|gif|svg|ico|woff2?)$ {
        expires 30d;
        add_header Cache-Control "public";
    }
}
```

The `expires 30d` directive tells Nginx to add both `Cache-Control: max-age=2592000` and an `Expires` header to the response. The `location` block uses a regex to match common static file extensions.

Reload the configuration:

```bash
docker exec nginx-static nginx -s reload
```

Now request the stylesheet again:

```bash
curl -I http://localhost:8087/style.css
```

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: text/css
Content-Length: 88
Last-Modified: ...
Connection: keep-alive
ETag: "..."
Expires: ...
Cache-Control: max-age=2592000
Cache-Control: public
Accept-Ranges: bytes
```

Two new headers appeared:

- **`Cache-Control: max-age=2592000`** — the browser can reuse this file for 30 days (2,592,000 seconds) without contacting the server at all.
- **`Expires`** — the same information as an absolute date (for older HTTP/1.0 clients).

During those 30 days, the browser serves the file from its local cache — **zero network requests**. After 30 days, the browser revalidates using `If-Modified-Since` or `If-None-Match`, and the server responds with `304 Not Modified` if the file hasn't changed.

For more details on freshness, staleness, and revalidation, see [HTTP Caching](10-http-caching.md).

## Cleanup

```bash
docker rm -f nginx-static
```

---

[← Previous: Nginx Response Compression](23-nginx-response-compression.md) | [Next: Nginx Domain Name Routing →](25-nginx-domain-name-routing.md)
