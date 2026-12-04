# Nginx HTTP Cookies

[HTTP Cookies](13-http-cookies.md) explained how servers use the `Set-Cookie` header to store small pieces of data in the browser, and how the browser sends them back with every subsequent request via the `Cookie` header. This chapter demonstrates cookies in practice using Nginx.

## Project Setup

Create a working directory:

    mkdir nginx-cookies
    cd nginx-cookies

Inside this directory, create the following structure:

    nginx-cookies/
    ├── default.conf
    └── content/
        └── index.html

Create the content directory and file:

    mkdir content

```html
<!-- content/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Cookie Demo</h1>
  <p>Check the response headers.</p>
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

    # Set a simple session cookie
    location = /set-cookie {
        add_header Set-Cookie "theme=dark; Path=/";
        return 200 "Cookie set: theme=dark\n";
    }

    # Set a cookie with attributes
    location = /set-secure-cookie {
        add_header Set-Cookie "session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=3600";
        return 200 "Secure cookie set: session_id=abc123\n";
    }

    # Set multiple cookies at once
    location = /set-multiple {
        add_header Set-Cookie "lang=en; Path=/; Max-Age=86400";
        add_header Set-Cookie "region=us; Path=/; Max-Age=86400";
        return 200 "Two cookies set: lang=en, region=us\n";
    }

    # Show what cookies the client sent
    location = /read-cookies {
        add_header X-Received-Cookies $http_cookie always;
        return 200 "Cookies received: $http_cookie\n";
    }
}
```

How it works:

The key directive is `add_header Set-Cookie "..."`. It adds a `Set-Cookie` header to the response, which tells the browser to store a cookie. We place it inside different `location` blocks so that each URL sets a different cookie:

- **`/set-cookie`** — Sets a simple cookie (`theme=dark`) with no expiration. This is called a **session cookie** — the browser keeps it in memory and deletes it when you close the browser.

- **`/set-secure-cookie`** — Sets a cookie with security attributes that control how the browser handles it. We cover these attributes in the testing section below.

- **`/set-multiple`** — Uses two `add_header Set-Cookie` lines to set two separate cookies in a single response.

- **`/read-cookies`** — Does not set any cookies. Instead, it reads the `Cookie` header that the browser sent and echoes it back. The `$http_cookie` variable is built into Nginx — it contains whatever cookies the client included in the request.

## Running the Container

    docker run -d --name nginx-cookies -p 8091:80 \
        -v "$(pwd)/content:/usr/share/nginx/html:ro" \
        -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
        nginx:1.30.8

Verify the server is running:

    curl http://localhost:8091/

## Testing

### Setting a Cookie

```bash
curl -I http://localhost:8091/set-cookie
```

```
HTTP/1.1 200 OK
Set-Cookie: theme=dark; Path=/
```

The server responds with a `Set-Cookie` header. A real browser (Chrome, Firefox, etc.) would automatically store this cookie on disk and include it in every subsequent request to this server.

Curl does **not** do this automatically — it shows you the header but does not remember it. Each curl command starts fresh with no cookies. To simulate a browser's behavior, you need to explicitly pass cookies with `-b` (shown below) or use a cookie jar file (shown at the end).

### Sending Cookies Back

Curl does not store cookies automatically like a browser does. Use the `-b` flag to send a cookie manually:

```bash
curl http://localhost:8091/read-cookies -b "theme=dark"
```

```
Cookies received: theme=dark
```

The server reads the `Cookie` header from the request (via `$http_cookie`) and echoes it back.

### Cookie with Security Attributes

```bash
curl -I http://localhost:8091/set-secure-cookie
```

```
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=3600
```

All the attributes are part of the `Set-Cookie` header. The browser interprets them:

| Attribute | Meaning |
| --- | --- |
| `Path=/` | Cookie is sent for all paths on this domain |
| `HttpOnly` | JavaScript cannot access this cookie (`document.cookie` won't show it) |
| `Secure` | Cookie is only sent over HTTPS connections |
| `SameSite=Strict` | Cookie is not sent with cross-site requests (prevents CSRF) |
| `Max-Age=3600` | Cookie expires in 3600 seconds (1 hour) |

### Multiple Cookies

```bash
curl -I http://localhost:8091/set-multiple
```

```
HTTP/1.1 200 OK
Set-Cookie: lang=en; Path=/; Max-Age=86400
Set-Cookie: region=us; Path=/; Max-Age=86400
```

Each cookie gets its own `Set-Cookie` header. The browser stores them separately and sends them together in a single `Cookie` header on subsequent requests:

```bash
curl http://localhost:8091/read-cookies -b "lang=en; region=us"
```

```
Cookies received: lang=en; region=us
```

### Using Curl's Cookie Jar

Curl can also store and replay cookies automatically, like a browser:

```bash
curl -c cookies.txt http://localhost:8091/set-cookie
curl -b cookies.txt http://localhost:8091/read-cookies
```

The `-c` flag saves cookies to a file, and `-b` reads them back. This simulates a browser's cookie storage.

For more details on cookie attributes, security concerns, and how cookies interact with caching, see [HTTP Cookies](13-http-cookies.md).

## Cleanup

```bash
docker rm -f nginx-cookies
```

---

[← Previous: Nginx URL Redirection](26-nginx-url-redirection.md) | [Next: Nginx HTTP Authentication →](28-nginx-http-authentication.md)
