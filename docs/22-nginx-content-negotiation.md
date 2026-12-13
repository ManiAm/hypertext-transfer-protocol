# Nginx Content Negotiation

[HTTP Content Negotiation](08-http-content-negotiation.md) explained how clients and servers agree on the best representation of a resource. This hands-on chapter puts that into practice using Nginx.

In server-driven negotiation, the client sends `Accept-*` headers to express its preferences, and the server picks the best match. The following headers each negotiate a different aspect of the response:

| Header            | Negotiates                             | Server indicates choice in |
| ----------------- | -------------------------------------- | -------------------------- |
| `Accept`          | Media type (HTML, JSON, XML, etc.)     | `Content-Type` |
| `Accept-Encoding` | Compression algorithm (gzip, br, etc.) | `Content-Encoding` |
| `Accept-Language` | Human language (en, fr, etc.)          | `Content-Language` |
| `Accept-Charset`  | Character encoding (deprecated)        | `Content-Type` charset parameter |

The `Vary` response header records which request headers influenced the server's choice, so caches can store separate entries for different client preferences.

The [next chapter](23-nginx-response-compression.md) covers `Accept-Encoding` in practice. This chapter focuses on the `Accept` header — selecting between different representations of the same resource.


## Project Setup

Create a working directory:

```bash
cd ~
mkdir conneg-lab
cd conneg-lab/
```

Inside this directory, create the following structure:

```text
conneg-lab/
├── default.conf          # Nginx configuration (private)
└── content/              # Public document root
    ├── article.html      # HTML representation
    ├── article.json      # JSON representation
    └── article.xml       # XML representation
```

Create the content directory:

```bash
mkdir content
```

A single URI (`/article`) will return HTML, JSON, or XML depending on the `Accept` header the client sends.


## Content Files

Three representations of the same resource:

```html
<!-- content/article.html -->

<html>
<body>
  <h1>The Article</h1>
  <p>This is the HTML representation of the article.</p>
</body>
</html>
```

```json
// content/article.json

{
  "title": "The Article",
  "body": "This is the JSON representation of the article."
}
```

```xml
<!-- content/article.xml -->

<?xml version="1.0" encoding="UTF-8"?>
<article>
  <title>The Article</title>
  <body>This is the XML representation of the article.</body>
</article>
```

## Nginx Configuration

```nginx
# default.conf

map $http_accept $article_suffix {
    default            "html";
    ~application/json  "json";
    ~application/xml   "xml";
}

server {
    listen 80;
    root /usr/share/nginx/html;

    # One URI — three representations.
    # The map above picks the file suffix based on the Accept header.

    location = /article {
        add_header Vary "Accept" always;
        try_files /article.$article_suffix =406;
    }
}
```

How it works:

- The `map` directive reads the incoming `Accept` header and sets a variable (`$article_suffix`) to `html`, `json`, or `xml`.
- `try_files` uses that variable to serve the matching file.
- `Vary: Accept` tells caches that the response depends on the `Accept` header.

## Running the Container

Start the Nginx container, mounting the content directory and configuration as read-only bind mounts:

```bash
docker run -d --name conneg-lab -p 8888:80 \
    -v "$(pwd)/content:/usr/share/nginx/html:ro" \
    -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
    nginx:alpine
```

- `-v .../content:/usr/share/nginx/html:ro` mounts the content files as the document root.
- `-v .../default.conf:/etc/nginx/conf.d/default.conf:ro` replaces the default Nginx server block with our configuration.

## Testing Content Negotiation

Send requests to the **same URI** with different `Accept` headers:

**Request HTML:**

```bash
curl -s -i http://localhost:8888/article -H "Accept: text/html"
```

Expected response — `Content-Type: text/html`, HTML body:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Vary: Accept

<html>
<body>
  <h1>The Article</h1>
  <p>This is the HTML representation of the article.</p>
</body>
</html>
```

**Request JSON:**

```bash
curl -s -i http://localhost:8888/article -H "Accept: application/json"
```

Expected response — `Content-Type: application/json`, JSON body:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Vary: Accept

{
  "title": "The Article",
  "body": "This is the JSON representation of the article."
}
```

**Request XML:**

```bash
curl -s -i http://localhost:8888/article -H "Accept: application/xml"
```

Expected response — `Content-Type: text/xml`, XML body:

```http
HTTP/1.1 200 OK
Content-Type: text/xml
Vary: Accept

<?xml version="1.0" encoding="UTF-8"?>
<article>
  <title>The Article</title>
  <body>This is the XML representation of the article.</body>
</article>
```

**Omit the `Accept` header (fallback):**

```bash
curl -s -i http://localhost:8888/article
```

The server falls back to HTML because the `map` default is `"html"`.

## Cleanup

```bash
docker rm -f conneg-lab
```

---

[← Previous: Nginx HTTP/1.1 Connections](21-nginx-http1-connections.md) | [Next: Nginx Response Compression →](23-nginx-response-compression.md)

