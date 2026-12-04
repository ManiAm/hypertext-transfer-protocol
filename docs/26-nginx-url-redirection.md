# Nginx URL Redirection

[URL Redirection](12-http-redirection.md) explained how servers use `3xx` status codes to send clients to a different URL. This chapter puts that into practice using Nginx.

Common uses of redirection include:

- Moving pages to new URLs
- Forcing HTTP to HTTPS
- Adding or removing trailing slashes
- Sending users from old domains to new ones

## Project Setup

Create a working directory:

    mkdir nginx-redirect
    cd nginx-redirect

Inside this directory, create the following structure:

    nginx-redirect/
    ├── default.conf
    └── content/
        ├── index.html
        └── new-page.html

Create the content directory and files:

    mkdir content

```html
<!-- content/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Home Page</h1>
  <p>Welcome to the site.</p>
</body>
</html>
```

```html
<!-- content/new-page.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>New Page</h1>
  <p>This page moved here from /old-page.</p>
</body>
</html>
```

## Nginx Configuration

```nginx
# default.conf

server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    # Keep redirects as relative paths (default is absolute URLs)
    absolute_redirect off;

    # Permanent redirect (301) — the old URL has moved forever
    location = /old-page {
        return 301 /new-page.html;
    }

    # Temporary redirect (302) — the old URL is temporarily elsewhere
    location = /maintenance {
        return 302 /index.html;
    }

    # Redirect an entire path prefix
    location /blog/ {
        return 301 /index.html;
    }

    # Custom error page
    error_page 404 /404.html;
    location = /404.html {
        internal;
        return 404 "Page not found.\n";
    }
}
```

How it works:

- **`absolute_redirect off`** — By default, when Nginx sends a redirect, it builds a full URL like `http://localhost/new-page.html`. This can cause problems in our setup because the container listens on port 80 internally, but we access it on port 8089 from the outside. The full URL would point to port 80 and the redirect would fail. Setting this to `off` makes Nginx send just the path (`/new-page.html`), which always works regardless of ports.

- **`return 301 /new-page.html`** — Sends a **permanent redirect**. This tells the browser "this page has moved forever." The browser remembers this and goes straight to the new URL next time without asking the server again. Search engines also update their links.

- **`return 302 /index.html`** — Sends a **temporary redirect**. This tells the browser "this page is somewhere else right now, but check back later." The browser follows the redirect but does not remember it — it will ask the server again next time.

- **`location /blog/`** — Matches any URL that starts with `/blog/` (e.g., `/blog/my-post`). All of them get redirected to the home page.

- **`error_page 404`** — When a visitor requests a page that does not exist, Nginx returns our custom "Page not found." message instead of its default error page.

## Running the Container

    docker run -d --name nginx-redirect -p 8089:80 \
        -v "$(pwd)/content:/usr/share/nginx/html:ro" \
        -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
        nginx:1.30.8

Verify the server is running:

    curl http://localhost:8089/

## Testing

### Permanent Redirect (301)

```bash
curl -I http://localhost:8089/old-page
```

```
HTTP/1.1 301 Moved Permanently
Location: /new-page.html
```

The server responds with `301` and a `Location` header pointing to the new URL. The client should follow it:

```bash
curl -L http://localhost:8089/old-page
```

The `-L` flag tells curl to follow redirects. You should see the content of `new-page.html`.

### Temporary Redirect (302)

```bash
curl -I http://localhost:8089/maintenance
```

```
HTTP/1.1 302 Moved Temporarily
Location: /index.html
```

Same mechanism, but `302` tells the client the redirect is temporary — the original URL may work again in the future.

### Path Prefix Redirect

```bash
curl -I http://localhost:8089/blog/some-article
```

```
HTTP/1.1 301 Moved Permanently
Location: /index.html
```

Any URL under `/blog/` gets redirected to the home page.

### 404 Not Found

```bash
curl http://localhost:8089/does-not-exist
```

```
Page not found.
```

## Cleanup

```bash
docker rm -f nginx-redirect
```

---

[← Previous: Nginx Domain Name Routing](25-nginx-domain-name-routing.md) | [Next: Nginx HTTP Cookies →](27-nginx-http-cookies.md)
