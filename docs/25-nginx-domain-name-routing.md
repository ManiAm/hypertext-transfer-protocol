# Nginx Domain Name Routing

Imagine you have two websites — a blog and a shop — but only one server. How does Nginx know which site to show? It looks at the **domain name** the client is requesting.

When a browser visits `blog.example.com`, it sends a `Host: blog.example.com` header. Nginx reads this header and matches it against the `server_name` directive in each `server` block to decide which site to serve.

This is called **virtual hosting** — one server, one IP address, multiple websites.

<img src="../pics/virtual-hosting.png" alt="segment" width="800">

## Project Setup

Create a working directory:

    mkdir nginx-vhosts
    cd nginx-vhosts

Inside this directory, create the following structure:

    nginx-vhosts/
    ├── default.conf
    ├── blog/
    │   └── index.html
    └── shop/
        └── index.html

Create the content directories and files:

    mkdir blog shop

```html
<!-- blog/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Welcome to the Blog</h1>
  <p>You reached blog.local</p>
</body>
</html>
```

```html
<!-- shop/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Welcome to the Shop</h1>
  <p>You reached shop.local</p>
</body>
</html>
```

## Nginx Configuration

```nginx
# default.conf

server {
    listen 80;
    server_name blog.local;
    root /usr/share/nginx/blog;
    index index.html;
}

server {
    listen 80;
    server_name shop.local;
    root /usr/share/nginx/shop;
    index index.html;
}

# Default server — catches requests that don't match any server_name
server {
    listen 80 default_server;
    server_name _;
    return 404 "Unknown Host\n";
}
```

How it works:

- All three `server` blocks listen on port 80.
- When a request arrives, Nginx reads the `Host` header and finds the `server` block whose `server_name` matches.
- `blog.local` serves files from `/usr/share/nginx/blog`, `shop.local` serves from `/usr/share/nginx/shop`.
- The `default_server` block catches any request whose `Host` header doesn't match either domain and returns `404`.

## Running the Container

    docker run -d --name nginx-vhosts -p 8088:80 \
        -v "$(pwd)/blog:/usr/share/nginx/blog:ro" \
        -v "$(pwd)/shop:/usr/share/nginx/shop:ro" \
        -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
        nginx:1.30.8

## Testing

There are two ways to test domain-based routing. Both work because Nginx only cares about the `Host` header in the HTTP request — not how the domain name was resolved.

### Approach 1: Using the Host Header Directly

The quickest way to test. Send requests to `localhost` but set the `Host` header manually with `-H`:

```bash
curl -H "Host: blog.local" http://localhost:8088/
```

```html
<!DOCTYPE html>
<html>
<body>
  <h1>Welcome to the Blog</h1>
  <p>You reached blog.local</p>
</body>
</html>
```

```bash
curl -H "Host: shop.local" http://localhost:8088/
```

```html
<!DOCTYPE html>
<html>
<body>
  <h1>Welcome to the Shop</h1>
  <p>You reached shop.local</p>
</body>
</html>
```

This works because curl connects to `localhost:8088` (which reaches Nginx) and sends `Host: blog.local` in the request. Nginx reads that header and routes to the matching `server` block. No DNS resolution is needed.

### Approach 2: Using /etc/hosts

If you want to use the actual domain names in the URL (as a browser would), you need your system to resolve `blog.local` and `shop.local` to `127.0.0.1`. Add these lines to `/etc/hosts`:

    127.0.0.1 blog.local
    127.0.0.1 shop.local

Now you can use the domain names directly:

```bash
curl http://blog.local:8088/
curl http://shop.local:8088/
```

This is what happens in the real world — DNS resolves the domain to the server's IP, the browser connects to that IP, and sends the domain name in the `Host` header. Nginx then routes based on that header.

### Default Server (No Match)

A request with no matching `Host` header hits the `default_server` block:

```bash
curl http://localhost:8088/
```

```
Unknown Host
```

All three requests hit the same Nginx instance on the same port. The `Host` header is the only difference.

## Cleanup

```bash
docker rm -f nginx-vhosts
```

---

[← Previous: Nginx Static Files](24-nginx-static-files.md) | [Next: Nginx URL Redirection →](26-nginx-url-redirection.md)
