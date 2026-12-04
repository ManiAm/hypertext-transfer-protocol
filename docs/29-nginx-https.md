# Nginx HTTPS

[HTTP Security](15-http-security.md) explained how TLS encrypts the connection between client and server, preventing eavesdropping and tampering. This chapter puts that into practice by configuring HTTPS on Nginx.

HTTPS is HTTP running over TLS. When you visit `https://example.com`, TLS provides:

- **Confidentiality** — requests and responses are encrypted in transit
- **Data integrity** — any tampering with the data is detected
- **Server authentication** — the server proves its identity with a certificate

Modern browsers mark plain HTTP sites as "Not Secure," making HTTPS essential for any public-facing website.

## Self-Signed vs CA-Signed Certificates

Before setting up HTTPS, you need a TLS certificate. There are two types:

| Type        | Signed by                                     | Trusted by browsers?         | Use case |
| ----------- | --------------------------------------------- | ---------------------------- | -------- |
| Self-signed | Yourself                                      | No — browsers show a warning | Development and testing |
| CA-signed   | A Certificate Authority (e.g., Let's Encrypt) | Yes — no warnings            | Production websites |

This lab uses a **self-signed certificate** for local testing. At the end, we cover how to get a real certificate from Let's Encrypt.

## Project Setup

Create a working directory:

    mkdir nginx-https
    cd nginx-https

Inside this directory, create the following structure:

    nginx-https/
    ├── default.conf
    ├── certs/
    └── content/
        └── index.html

Create the directories:

    mkdir content certs

```html
<!-- content/index.html -->

<!DOCTYPE html>
<html>
<body>
  <h1>Secure Page</h1>
  <p>This page is served over HTTPS.</p>
</body>
</html>
```

### Generate a Self-Signed Certificate

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/server.key -out certs/server.crt \
  -subj "/CN=localhost"
```

This creates two files:

- **`server.key`** — the private key (keep this secret)
- **`server.crt`** — the certificate (shared with clients)

The `-subj "/CN=localhost"` sets the Common Name to `localhost`, which must match the hostname you use to access the server. The `-nodes` flag means the key is not encrypted with a passphrase (convenient for testing, not recommended for production).

## Nginx Configuration

```nginx
# default.conf

server {
    listen 443 ssl;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    root /usr/share/nginx/html;
    index index.html;
}
```

How it works:

- **`listen 443 ssl`** — Listens on port 443 (the standard HTTPS port) with TLS enabled. Without the `ssl` keyword, Nginx would expect plain HTTP on this port.
- **`ssl_certificate`** — Path to the certificate file. This is what the server sends to the client during the TLS handshake to prove its identity.
- **`ssl_certificate_key`** — Path to the private key. Nginx uses this to complete the TLS handshake. This file must be kept secret.

## Running the Container

    docker run -d --name nginx-https -p 8443:443 \
        -v "$(pwd)/content:/usr/share/nginx/html:ro" \
        -v "$(pwd)/default.conf:/etc/nginx/conf.d/default.conf:ro" \
        -v "$(pwd)/certs:/etc/nginx/certs:ro" \
        nginx:1.30.8

Verify the server is running:

    curl -k https://localhost:8443/

You should see:

```html
<!DOCTYPE html>
<html>
<body>
  <h1>Secure Page</h1>
  <p>This page is served over HTTPS.</p>
</body>
</html>
```

The `-k` flag tells curl to accept the self-signed certificate. Without it, curl rejects the connection because the certificate is not signed by a trusted CA.

## Testing

### Verifying TLS Is Active

Use the `-v` flag to see the TLS handshake:

```bash
curl -vk https://localhost:8443/ 2>&1 | grep -E "SSL|TLS|subject|issuer|expire"
```

```
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
*  subject: CN=localhost
*  expire date: Dec  7 21:00:51 2027 GMT
*  issuer: CN=localhost
*  SSL certificate verify result: self-signed certificate (18), continuing anyway.
```

Key observations:

- **`TLSv1.3`** — the TLS version negotiated (the most recent and secure version)
- **`subject: CN=localhost`** — the certificate was issued for `localhost`
- **`issuer: CN=localhost`** — the issuer is the same as the subject (self-signed)
- **`self-signed certificate (18)`** — curl warns that this certificate is not trusted

### Plain HTTP Does Not Work

If you try to access the server over plain HTTP, it fails:

```bash
curl http://localhost:8443/
```

```html
<html>
<head><title>400 The plain HTTP request was sent to HTTPS port</title></head>
<body>
<center><h1>400 Bad Request</h1></center>
<center>The plain HTTP request was sent to HTTPS port</center>
<hr><center>nginx/1.30.8</center>
</body>
</html>
```

The server expects a TLS handshake on this port. A plain HTTP request does not start with a TLS `ClientHello`, so Nginx rejects it with a `400 Bad Request`.

### Redirecting HTTP to HTTPS

In production, you typically want to redirect all HTTP traffic to HTTPS. Add a second server block that listens on port 80:

```nginx
# Redirect HTTP to HTTPS
server {
    listen 80;
    return 301 https://$host$request_uri;
}

# HTTPS server
server {
    listen 443 ssl;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    root /usr/share/nginx/html;
    index index.html;
}
```

The `return 301 https://$host$request_uri` permanently redirects any HTTP request to the same URL over HTTPS. The `$host` and `$request_uri` variables preserve the original hostname and path.

### Basic Authentication over HTTPS

As noted in [HTTP Authentication](14-http-authentication.md), Basic authentication should always be used over HTTPS. Without TLS, anyone who captures the traffic can decode the Base64 credentials.

Adding Basic authentication to an HTTPS server block works the same way as over HTTP (see [Nginx HTTP Authentication](28-nginx-http-authentication.md)):

```nginx
server {
    listen 443 ssl;

    ssl_certificate     /etc/nginx/ssl/localhost.crt;
    ssl_certificate_key /etc/nginx/ssl/localhost.key;

    location /admin {
        auth_basic "Admin Area";
        auth_basic_user_file /etc/nginx/.htpasswd;
        root /usr/share/nginx/html;
        index index.html;
    }
}
```

The authentication flow is identical — `401`, `WWW-Authenticate`, `Authorization` — but the entire exchange is encrypted by TLS, so credentials cannot be intercepted.

## Packet-Level View

Since HTTPS encrypts all traffic with TLS, a normal packet capture only shows encrypted data — you cannot see the HTTP requests and responses inside. To inspect the actual content in Wireshark, you need to export the TLS session keys.

### Capturing Encrypted Traffic

**Step 1:** Start a packet capture in a separate terminal:

```bash
docker run -d --name tcpdump-https --net=host nicolaka/netshoot \
    tcpdump -i lo -nn -q port 8443 -w /tmp/https.pcap
```

**Step 2:** In another terminal, make a request while exporting the TLS keys:

```bash
SSLKEYLOGFILE=https-keys.log curl -sk https://localhost:8443/
```

The `SSLKEYLOGFILE` environment variable tells curl to write the TLS session keys to a file. Without these keys, the captured traffic is just encrypted bytes.

**Step 3:** Stop the capture and extract the pcap:

```bash
docker stop tcpdump-https
docker cp tcpdump-https:/tmp/https.pcap .
docker rm tcpdump-https
```

### Without Decryption

Open `https.pcap` in Wireshark. You will see:

- A **TCP handshake** (SYN, SYN-ACK, ACK)
- **TLS handshake** messages (`ClientHello`, `ServerHello`, `Certificate`, `Finished`)
- **Application Data** packets — these contain the HTTP request and response, but they are encrypted

You can see *that* a connection was made and how much data was transferred, but you **cannot** read the actual HTTP content.

<img src="../pics/https-no-decryption.png" alt="segment" width="1200">

### With Decryption

To decrypt the traffic:

1. Go to **Edit → Preferences → Protocols → TLS**.
2. Set **(Pre)-Master-Secret log filename** to the full path of `https-keys.log`.
3. Click **OK**.

Wireshark can now decrypt the TLS traffic. You should see:

- The **HTTP request**: `GET / HTTP/1.1`
- The **HTTP response**: `HTTP/1.1 200 OK` with the HTML body
- All headers (`Content-Type`, `Content-Length`, etc.) that were previously hidden

<img src="../pics/https-decryption.jpg" alt="segment" width="1000">

This is exactly why HTTPS protects your data — without the session keys, even someone who captures all your network traffic cannot read it. This is also why Basic authentication is safe over HTTPS — the Base64-encoded password is inside the encrypted TLS tunnel.

> **Note:** The `SSLKEYLOGFILE` trick only works when *you* control the client. In production, the session keys are never saved to disk, so captured traffic remains encrypted. See [Nginx HTTP/2 Connections](31-nginx-http2-connections.md) for another example of this technique with HTTP/2 traffic.

## Getting a Real Certificate with Let's Encrypt

For a production website with a real domain name, you can get a free, trusted certificate from [Let's Encrypt](https://letsencrypt.org/) using **Certbot**.

### Prerequisites

- A server with a **public IP address**
- A **domain name** pointing to that server (e.g., `example.com`)
- Nginx installed directly on the server (not in Docker)

### Install Certbot

On Debian/Ubuntu:

```bash
apt install certbot python3-certbot-nginx -y
```

### Generate and Install the Certificate

```bash
certbot --nginx -d example.com
```

Certbot will:

1. Verify you own the domain by placing a temporary file on your server
2. Generate a trusted certificate signed by Let's Encrypt
3. Automatically update your Nginx configuration to use the new certificate
4. Set up automatic renewal (certificates expire every 90 days)

After Certbot finishes, your Nginx config will include lines like:

```nginx
ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
```

You can verify the certificate is trusted by visiting `https://example.com` in a browser — no warnings.

### Automatic Renewal

Let's Encrypt certificates expire every 90 days. Certbot sets up a timer that automatically renews them. You can test the renewal process:

```bash
certbot renew --dry-run
```

## Cleanup

```bash
docker rm -f nginx-https
```

---

[← Previous: Nginx HTTP Authentication](28-nginx-http-authentication.md) | [Next: Squid Forward Proxy →](30-squid-forward-proxy.md)
