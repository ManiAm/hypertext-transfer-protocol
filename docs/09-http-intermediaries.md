# HTTP Intermediaries

This chapter introduces **HTTP intermediaries** — software or hardware that sits between the client and the origin server and participates in their communication.

## Types of Intermediaries

In the simplest HTTP exchange, a client talks directly to a server. In practice, however, one or more **intermediaries** often sit between them. HTTP defines three common forms:

- **Proxy** (also called a **forward proxy**) — acts on behalf of the client. It receives the client's request, forwards it to the origin server, and relays the response back. The client is usually explicitly configured to use it.

- **Gateway** (also called a **reverse proxy**) — acts on behalf of the server. It sits in front of one or more origin servers and appears to the client as the origin server itself. The client typically does not know the gateway is there. Reverse proxies are widely used in production for load balancing, SSL termination, and caching.

- **Tunnel** — blindly relays data between two connections without interpreting or modifying HTTP messages.

These forms are not mutually exclusive — a single intermediary can act as a proxy for some requests, a gateway for others, or switch roles depending on the nature of each request.

> **Scope:** Reverse proxies are outside the scope of this guide. Tunnels are covered in [HTTP Tunneling](11-http-tunneling.md). The rest of this chapter focuses on **forward proxies**, the most common intermediary that clients interact with directly.


## Forward Proxy

A **forward proxy** sits between a client and the Internet. The client is typically configured to send its requests to the proxy rather than directly to the origin server. The proxy forwards each request on behalf of the client, receives the response, and relays it back.

> **Note:** Some forward proxies, known as **transparent** (or **interception**) proxies, operate without explicit client configuration. They intercept traffic at the network level, so the client may not even know a proxy is involved.

### How It Works

When a client uses a forward proxy, the exchange follows four steps:

1. **Client → Proxy:** The client sends a request to the proxy.
2. **Proxy → Server:** The proxy processes the request — possibly modifying it — and forwards it to the origin server.
3. **Server → Proxy:** The origin server sends a response back to the proxy.
4. **Proxy → Client:** The proxy processes the response — possibly modifying it — and forwards it back to the client.

<img src="../pics/http-request-response-chain-using-intermediaries.png" alt="HTTP request/response chain using intermediaries" width="550">

Not every request reaches the origin server. The proxy can generate a response on its own — for example, by serving a cached copy, rejecting the request, or requiring proxy authentication.

Multiple intermediaries can be chained together. The HTTP standard uses the term **request/response chain** to describe the full path a message travels — from the client, through any intermediaries, to the origin server and back.

### Request Format

Without a proxy, the client sends requests directly to the origin server:

```http
GET /index.html HTTP/1.1
Host: www.example.com
Accept: text/html, */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
```

When a forward proxy is configured, the client sends the same request to the proxy instead. The key difference is that the request uses the **absolute-form** request target (the full URL including the scheme and host) rather than just the path. This tells the proxy where to forward the request:

```http
GET http://www.example.com/index.html HTTP/1.1
Host: www.example.com
Accept: text/html, */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
```

> **Note:** RFC 9110 requires forward proxies to include a `Via` header in every HTTP message they forward. Each entry records the received protocol version and an intermediary identifier, helping trace message forwarding and detect routing loops. See [HTTP General Headers](16-http-general-headers.md) for details.

### Common Uses

**Content filtering:** Organizations such as schools and businesses use proxies to block access to certain websites or to scan responses for malware. Governments also use proxies to restrict access to social or political content.

**Logging and monitoring:** Because all proxied traffic passes through the proxy, it can log connection information and any HTTP messages it can inspect. This is useful for auditing and troubleshooting.

**Bypassing restrictions:** A firewall may block direct access to certain websites. If the client can reach a proxy outside the restricted network, it can access those sites through the proxy.

**Anonymization:** A forward proxy hides the client's IP address from the origin server because the proxy establishes the upstream connection. However, this does not guarantee anonymity — the proxy may disclose the client's address through headers like `Forwarded` or `X-Forwarded-For`, and the client may still be identified through cookies or other mechanisms.

> **Note:** A proxy hides your IP from the destination, but the proxy operator can still see your IP address, your destinations, and any unencrypted content — it is a single point of trust. A **VPN** encrypts the tunnel between you and the VPN server, protecting traffic from your local network and ISP, but the VPN provider can still observe connection metadata — it too is a single point of trust. **Tor** provides the strongest anonymity by routing traffic through multiple relays with layered encryption, so no single relay knows both who you are and where you are going. Even so, none of these tools remove identity from account logins, cookies, or browser fingerprints.

**Caching:** A proxy can cache eligible HTTP responses and serve them to multiple clients, reducing bandwidth and latency. This is especially valuable on high-latency links — for example, a satellite ISP's proxy can cache images and other static assets, avoiding the 500+ ms round trip to the origin server for each resource. Caching is covered in detail in the [next chapter](10-http-caching.md).

> The capabilities described above apply to **plain HTTP** traffic. When a client uses HTTPS through a forward proxy, it establishes an end-to-end TLS tunnel (via the `CONNECT` method), and the proxy can only observe the destination hostname and port. It cannot read the encrypted content, cache it, or filter it. See [HTTP Tunneling](11-http-tunneling.md) for details on `CONNECT`.


## Common HTTP Forward Proxy Software

Several open-source HTTP forward proxies have been developed over the years, each with different strengths:

| Year | Software             | Description |
| ---- | -------------------- | --- |
| 1994 | **CERN httpd**       | The first web proxy. Built at CERN by Ari Luotonen, it gave clients behind firewalls access to the web and introduced HTTP caching. Development ended in 1996. |
| 1996 | **Apache mod_proxy** | A proxy module for the Apache HTTP Server, first included experimentally in Apache 1.1. Supports both forward and reverse proxying. |
| 1996 | **Squid**            | The most widely used open-source caching forward proxy. Forked from the Harvest object cache. Supports HTTP, HTTPS (via CONNECT), FTP, and access control lists. See [Squid Forward Proxy](30-squid-forward-proxy.md) for a hands-on lab. |
| 2000 | **CCProxy**          | A Windows-based forward proxy for internet sharing and access control in small office and home networks. Closed-source. |
| 2000 | **Tinyproxy**        | A lightweight, fast HTTP proxy designed for environments with limited system resources. Supports basic filtering and access control but not caching. |
| 2001 | **Privoxy**          | A non-caching, privacy-enhancing filtering proxy. Originated from Internet Junkbuster. Removes ads, trackers, and unwanted headers. Formerly bundled with Tor. |
| 2010 | **mitmproxy**        | An interactive TLS-capable intercepting proxy for developers and penetration testers. Lets users inspect, modify, and replay HTTP/HTTPS traffic in real time. |

> **Note:** This is not an exhaustive list. These are some of the most well-known open-source HTTP forward proxies, chosen to show how proxy software has evolved from basic caching gateways to specialized privacy and debugging tools.


## SOCKS Proxies

The forward proxy described above is an **HTTP proxy** — it understands HTTP messages and can inspect, modify, cache, and filter them when the content is accessible.

A **SOCKS proxy** is a protocol-agnostic alternative that operates between the application and transport layers. SOCKS5 ([RFC 1928](https://www.rfc-editor.org/rfc/rfc1928)) supports TCP connections and UDP relay without requiring knowledge of the application protocol — it can proxy HTTP, email, database connections, and other traffic through the same mechanism. Unlike an HTTP proxy, SOCKS does not inherently provide HTTP-aware caching, header rewriting, or content filtering. SOCKS proxies are commonly used with SSH dynamic port forwarding (`ssh -D`) and tools like Tor.

> **Note:** This guide focuses on HTTP proxies.

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, §3.7](https://www.rfc-editor.org/rfc/rfc9110#section-3.7) | HTTP intermediaries |
| [RFC 9110, §7.6](https://www.rfc-editor.org/rfc/rfc9110#section-7.6) | Message forwarding |
| [RFC 9110, §7.6.3](https://www.rfc-editor.org/rfc/rfc9110#section-7.6.3) | The Via header |
| [RFC 9112, §3.2.2](https://www.rfc-editor.org/rfc/rfc9112#section-3.2.2) | Absolute-form request target (proxy requests) |

---

[← Previous: HTTP Content Negotiation](08-http-content-negotiation.md) | [Next: HTTP Caching →](10-http-caching.md)
