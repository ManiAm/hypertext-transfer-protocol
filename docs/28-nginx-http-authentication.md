# Nginx HTTP Authentication

This lab puts the concepts from [HTTP Authentication](14-http-authentication.md) into practice using Nginx and curl. You will configure Basic and Digest authentication, observe the full HTTP message exchange, and verify every header described in the theory chapter.

Nginx natively supports **Basic authentication** through its `auth_basic` module. It does not natively support Digest authentication, but a third-party module (`ngx_http_auth_digest`) adds it. This lab covers both.

## Lab 1: Basic Authentication

### Project Setup

Create a working directory:

    mkdir nginx-auth
    cd nginx-auth

Inside this directory, create the following structure:

    nginx-auth/
    ├── default.conf
    ├── .htpasswd
    └── content/
        ├── index.html
        └── admin/
            └── index.html

Create the directories and content files:

    mkdir -p content/admin

```html
<!-- content/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Public Page</h1>
  <p>No authentication required.</p>
</body>
</html>
```

```html
<!-- content/admin/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Admin Dashboard</h1>
  <p>You are authenticated.</p>
</body>
</html>
```

### Password File

Nginx uses the same password file format as Apache (`htpasswd`). Generate a password entry for user `rolf` with password `test` using OpenSSL:

    echo "rolf:$(openssl passwd -apr1 test)" > .htpasswd

Verify the file:

    cat .htpasswd
    rolf:$apr1$89Bxcuoa$mGJdLit.Z4PnjgtmsvDrn0

The hash after `$apr1$` is an Apache MD5 hash of the password. The exact value will differ each time because a random salt is used.

### Nginx Configuration

```nginx
# default.conf

server {
    listen 80;

    root /usr/share/nginx/html;
    index index.html;

    location /admin {
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}
```

The two key directives:

| Directive | Purpose |
| --- | --- |
| `auth_basic "Admin Area"` | Enables Basic authentication. The string `"Admin Area"` becomes the **realm** value in the `WWW-Authenticate` header. |
| `auth_basic_user_file` | Points to the password file. Nginx checks credentials against this file. |

### Running the Container

    docker run -d --name nginx-auth -p 8080:80 \
        -v "$(pwd)/content:/usr/share/nginx/html:ro" \
        -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
        -v "$(pwd)/.htpasswd:/etc/nginx/.htpasswd:ro" \
        nginx:1.30.8

Verify the server is running:

    curl http://localhost:8080/

### Testing the Authentication Flow

**Public page — no authentication required:**

```
curl -i http://localhost:8080/
HTTP/1.1 200 OK
Content-Type: text/html
...
```

**Request the protected page without credentials:**

```
curl -i http://localhost:8080/admin/
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Admin Area"

<html>
<head><title>401 Authorization Required</title></head>
...
```

The server responds with:
- **`401 Unauthorized`** — the request was rejected
- **`WWW-Authenticate: Basic realm="Admin Area"`** — tells the client to use Basic authentication for the "Admin Area" realm

This matches Step 2 in [HTTP Authentication](14-http-authentication.md).

**Send credentials:**

```
curl -i -u rolf:test http://localhost:8080/admin/
HTTP/1.1 200 OK
Content-Type: text/html
...

<h1>Admin Dashboard</h1>
```

Use the `-v` flag to see the `Authorization` header that curl sends:

```
curl -v -u rolf:test http://localhost:8080/admin/
> GET /admin/ HTTP/1.1
> Host: localhost:8080
> Authorization: Basic cm9sZjp0ZXN0
> User-Agent: curl/7.81.0
> Accept: */*
>
< HTTP/1.1 200 OK
```

The `Authorization` header contains `Basic cm9sZjp0ZXN0`, which is the Base64 encoding of `rolf:test`:

```
echo -n "rolf:test" | base64
cm9sZjp0ZXN0
```

This matches Step 3 in [HTTP Authentication](14-http-authentication.md).

**Wrong password — still 401:**

```
curl -s -o /dev/null -w "%{http_code}\n" -u rolf:wrong http://localhost:8080/admin/
401
```

## Lab 2: Digest Authentication

Nginx does not include Digest authentication in its core, but the third-party `ngx_http_auth_digest` module adds it. This lab builds a custom Nginx image with the module and demonstrates the full Digest challenge-response exchange.

### Project Setup

Create a working directory:

    mkdir nginx-digest
    cd nginx-digest

Inside this directory, create the following structure:

    nginx-digest/
    ├── Dockerfile
    ├── nginx.conf
    ├── htdigest
    └── content/
        ├── index.html
        └── admin/
            └── index.html

Create the directories and content files:

    mkdir -p content/admin

```html
<!-- content/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Public Page</h1>
  <p>No authentication required.</p>
</body>
</html>
```

```html
<!-- content/admin/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Admin Dashboard (Digest)</h1>
  <p>You are authenticated.</p>
</body>
</html>
```

### Build the Custom Image

Digest authentication requires compiling the module from source. Create a `Dockerfile`:

```dockerfile
# Dockerfile

FROM nginx:1.30.8 AS builder

RUN apt-get update && apt-get install -y \
    git build-essential libpcre2-dev libssl-dev zlib1g-dev wget

RUN NGINX_VERSION=$(nginx -v 2>&1 | grep -oP '\d+\.\d+\.\d+') && \
    wget -q http://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz && \
    tar xzf nginx-${NGINX_VERSION}.tar.gz && \
    mv nginx-${NGINX_VERSION} /nginx-src

RUN git clone https://github.com/sysadmin-labs/nginx-http-auth-digest.git /nginx-auth-digest

WORKDIR /nginx-src
RUN ./configure --with-compat --add-dynamic-module=/nginx-auth-digest && \
    make modules

FROM nginx:1.30.8
COPY --from=builder /nginx-src/objs/ngx_http_auth_digest_module.so /usr/lib/nginx/modules/
```

Build the image:

    docker build -t nginx-digest .

### Password File

Digest authentication uses the `htdigest` format: `user:realm:MD5(user:realm:password)`. Compute the hash for user `rolf` with password `test` in the realm `Admin Area`:

    echo -n "rolf:Admin Area:test" | md5sum
    7d5823011f950074f43c6934f49e4497

Create the password file:

    echo "rolf:Admin Area:7d5823011f950074f43c6934f49e4497" > htdigest

Notice the difference from Basic auth — the file stores an MD5 hash of `user:realm:password`, not the password itself.

### Nginx Configuration

```nginx
# nginx.conf

load_module modules/ngx_http_auth_digest_module.so;

events {}

http {
    auth_digest_shm_size 4m;

    server {
        listen 80;

        root /usr/share/nginx/html;
        index index.html;

        location /admin {
            auth_digest "Admin Area";
            auth_digest_user_file /etc/nginx/htdigest;
        }
    }
}
```

How it works:

- **`load_module`** — Loads the third-party Digest module (not built into Nginx).
- **`auth_digest_shm_size 4m`** — Allocates shared memory for tracking nonces. The server generates a unique nonce for each authentication challenge and needs to remember which nonces are still valid.
- **`auth_digest "Admin Area"`** — Enables Digest authentication with the given realm (must match the realm in the password file).
- **`auth_digest_user_file`** — Points to the `htdigest` password file.

### Running the Container

    docker run -d --name nginx-digest -p 8092:80 \
        -v "$(pwd)/content:/usr/share/nginx/html:ro" \
        -v "$(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro" \
        -v "$(pwd)/htdigest:/etc/nginx/htdigest:ro" \
        nginx-digest

Verify the server is running:

    curl http://localhost:8092/

### Testing the Digest Authentication Flow

**Request without credentials — server sends the challenge:**

```bash
curl -I http://localhost:8092/admin/
```

```
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Digest algorithm="MD5", qop="auth", realm="Admin Area", nonce="1d7baf2b6b171d19"
```

Compare this to Basic auth's `WWW-Authenticate: Basic realm="Admin Area"`. The Digest challenge includes extra fields:

| Field | Purpose |
| --- | --- |
| `algorithm="MD5"` | The hashing algorithm to use |
| `qop="auth"` | Quality of protection — `auth` means the hash covers the credentials |
| `realm="Admin Area"` | The protected area name (same as Basic) |
| `nonce="..."` | A one-time random value — prevents replay attacks |

**Request with credentials — curl handles the challenge automatically:**

```bash
curl -v --digest -u rolf:test http://localhost:8092/admin/ 2>&1
```

```
> GET /admin/ HTTP/1.1
< HTTP/1.1 401 Unauthorized
< WWW-Authenticate: Digest algorithm="MD5", qop="auth", realm="Admin Area", nonce="..."

> GET /admin/ HTTP/1.1
> Authorization: Digest username="rolf", realm="Admin Area", nonce="...",
    uri="/admin/", cnonce="...", nc=00000001, qop=auth,
    response="f3ab65e516ef37831560624722978b49", algorithm=MD5

< HTTP/1.1 200 OK
< Authentication-Info: qop="auth", rspauth="...", cnonce="...", nc=00000001
```

Notice curl makes **two requests** — first without credentials to get the challenge, then with the computed digest response. The key fields in the `Authorization` header:

| Field | Purpose |
| --- | --- |
| `username="rolf"` | The username (sent in plain text — only the password is protected) |
| `nonce="..."` | The server's nonce, echoed back |
| `cnonce="..."` | A client-generated nonce — adds randomness from the client side |
| `nc=00000001` | Nonce count — how many times this nonce has been used (prevents replay) |
| `response="..."` | The MD5 hash that proves the client knows the password |

The server also sends `Authentication-Info` in the response — this lets the client verify the server's identity too (mutual authentication).

## Basic vs Digest Comparison

| Aspect | Basic | Digest |
| --- | --- | --- |
| Built into Nginx? | Yes | No — requires third-party module |
| `WWW-Authenticate` header | `realm` only | `realm`, `nonce`, `algorithm`, `qop` |
| `Authorization` header | Base64-encoded password | MD5 hash — password never sent |
| Password recoverable from traffic? | Yes — Base64 is just encoding | No (but offline guessing is possible) |
| Replay protection | None | Yes — via `nonce` and `nc` |
| Round trips to authenticate | 1 (after initial 401) | 2 (challenge + response) |
| Recommended use | Over HTTPS only | Over HTTPS (MD5 is considered weak) |

> **Note:** Both schemes should be used over HTTPS. Basic auth sends the password in Base64 (easily decoded), and Digest auth uses MD5 (considered weak). In practice, **Basic auth over HTTPS** is the standard approach — TLS encrypts everything, making Digest's complexity unnecessary. See [Nginx HTTPS](29-nginx-https.md) for how to set up TLS.

## Cleanup

```bash
docker rm -f nginx-auth nginx-digest
```

---

[← Previous: Nginx HTTP Cookies](27-nginx-http-cookies.md) | [Next: Nginx HTTPS →](29-nginx-https.md)
