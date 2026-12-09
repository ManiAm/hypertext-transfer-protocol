# Hypertext Transfer Protocol

A walkthrough of the World Wide Web and HTTP — how the Web is put together, how requests and responses move, and how caching, proxies, cookies, and security fit in.

> **See also:** [Web Infrastructure](https://github.com/ManiAm/web-infrastructure) — reverse proxying, load balancing, content caching, and other server-side topics that build on the HTTP concepts covered here.

## The Web

| # | Topic | Description |
| --- | --- | --- |
| 01 | [World Wide Web (WWW)](docs/01-world-wide-web.md) | Hypertext, HTML, URIs, links, browsers, and servers |

## HTTP Protocol

| # | Topic | Description |
| --- | --- | --- |
| 02 | [HTTP Versions](docs/02-http-versions.md) | HTTP/0.9 through HTTP/3 |
| 03 | [HTTP Connections](docs/03-http-connections.md) | Non-persistent connections, persistent connections, pipelining, and multiplexing |
| 04 | [HTTP Messages](docs/04-http-messages.md) | Generic, request, and response message formats |
| 05 | [HTTP Methods](docs/05-http-methods.md) | GET, HEAD, POST, PUT, and the rest, including safety and idempotence |
| 06 | [HTTP Status Codes](docs/06-http-status-codes.md) | 1xx through 5xx status codes |

## Entities

| # | Topic | Description |
| --- | --- | --- |
| 07 | [HTTP Entities](docs/07-http-entities.md) | Media types, compression, length, and chunked transfer |
| 08 | [HTTP Content Negotiation](docs/08-http-content-negotiation.md) | How the client and server choose a representation |

## Intermediaries

| # | Topic | Description |
| --- | --- | --- |
| 09 | [HTTP Intermediaries](docs/09-http-intermediaries.md) | Intermediary types, forward proxies, and how they work |
| 10 | [HTTP Caching](docs/10-http-caching.md) | Freshness, staleness, Cache-Control, and validation |
| 11 | [HTTP Tunneling](docs/11-http-tunneling.md) | The CONNECT method and tunneling non-HTTP traffic over HTTP |
| 12 | [URL Redirection](docs/12-http-redirection.md) | Permanent, temporary, and special redirects |

## State and Security

| # | Topic | Description |
| --- | --- | --- |
| 13 | [HTTP Cookies](docs/13-http-cookies.md) | Set-Cookie, cookie attributes, and the problems cookies create |
| 14 | [HTTP Authentication](docs/14-http-authentication.md) | Basic and digest authentication, including proxies |
| 15 | [Securing Web Traffic](docs/15-http-security.md) | Network, transport, and application-level security, and how TLS relates to HTTP authentication |

## Headers

| # | Topic | Description |
| --- | --- | --- |
| 16 | [HTTP General Headers](docs/16-http-general-headers.md) | General headers that apply to both requests and responses |
| 17 | [HTTP Request Headers](docs/17-http-request-headers.md) | Headers the client sends |
| 18 | [HTTP Response Headers](docs/18-http-response-headers.md) | Headers the server sends |
| 19 | [HTTP Entity Headers](docs/19-http-entity-headers.md) | Headers that describe the message body |

## Hands-On: Nginx

Practical labs applying the HTTP concepts above using Nginx as a web server.

### Getting Started

| # | Topic | Description |
| --- | --- | --- |
| 20 | [Nginx Getting Started](docs/20-nginx-getting-started.md) | Installing, configuring, and running Nginx with Docker |

### Serving and Optimization

| # | Topic | Description |
| --- | --- | --- |
| 21 | [Nginx HTTP/1.1 Connections](docs/21-nginx-http1-connections.md) | Non-persistent, persistent, and pipelined connections in practice |
| 22 | [Nginx Content Negotiation](docs/22-nginx-content-negotiation.md) | Hands-on `Accept` header negotiation for media type selection |
| 23 | [Nginx Response Compression](docs/23-nginx-response-compression.md) | Gzip and Brotli compression with `Accept-Encoding` |
| 24 | [Nginx Static Files](docs/24-nginx-static-files.md) | Serving static files and controlling browser caching headers |

### Routing

| # | Topic | Description |
| --- | --- | --- |
| 25 | [Nginx Domain Name Routing](docs/25-nginx-domain-name-routing.md) | Virtual hosting — serving different sites based on the Host header |
| 26 | [Nginx URL Redirection](docs/26-nginx-url-redirection.md) | Permanent (301) and temporary (302) redirects with Nginx |

### State

| # | Topic | Description |
| --- | --- | --- |
| 27 | [Nginx HTTP Cookies](docs/27-nginx-http-cookies.md) | Setting, reading, and securing cookies with Nginx |

### Security

| # | Topic | Description |
| --- | --- | --- |
| 28 | [Nginx HTTP Authentication](docs/28-nginx-http-authentication.md) | Hands-on Basic authentication with Nginx, plus Digest header comparison |
| 29 | [Nginx HTTPS](docs/29-nginx-https.md) | Self-signed certificates, Let's Encrypt, and enabling HTTPS |

### Proxy

| # | Topic | Description |
| --- | --- | --- |
| 30 | [Squid Forward Proxy](docs/30-squid-forward-proxy.md) | Hands-on forward proxy with Squid, caching, and access control |

### Advanced

| # | Topic | Description |
| --- | --- | --- |
| 31 | [Nginx HTTP/2 Connections](docs/31-nginx-http2-connections.md) | HTTPS setup, ALPN negotiation, multiplexing, and stream-based concurrency |
