# HTTP General Headers

Traditionally, HTTP header fields have been grouped into four categories — general, request, response, and entity — as described in RFC 2616. Although modern HTTP specifications (RFC 9110 and later) no longer formally use this classification, it remains a useful way to organize headers for educational purposes and is the approach used throughout this guide.

This chapter covers **general headers** — headers that provide information about the message as a whole, such as when it was sent, how the connection should be managed, and what encoding was applied during transfer.

## Overview

General headers apply to the message itself rather than to the content it carries:

| **Header** | **Description** | **Status** |
| --- | --- | --- |
| `Cache-Control` | Controls caching behavior | Current |
| `Connection` | Specifies connection-specific options | HTTP/1.x |
| `Date` | Indicates message origination time | Current |
| `Pragma` | Legacy request caching directive | Deprecated |
| `Transfer-Encoding` | Specifies transfer codings | HTTP/1.1 |
| `Trailer` | Announces potential trailer fields | Current |
| `Upgrade` | Negotiates a protocol switch | HTTP/1.1 |
| `Via` | Identifies HTTP intermediaries | Current |
| `Warning` | Provides additional warning information | Obsolete |

> **Note:** Header field names are case-insensitive (e.g., `Content-Type` and `content-type` are equivalent), unlike HTTP method names (`GET`, `POST`, etc.), which are case-sensitive. The HTTP standard imposes no limit on the size of each header field or the number of fields, but most servers and proxies enforce practical limits for security reasons.

## Cache-Control

The `Cache-Control` header is the primary mechanism for controlling caching behavior in HTTP. It carries one or more comma-separated **directives** — short instructions that tell caches what they may or must do with a response:

```http
Cache-Control: no-cache
Cache-Control: max-age=3600
Cache-Control: private, no-store
```

Directives can appear in both requests and responses. When a **server** includes them in a response, they are **requirements** — compliant caches must follow them. When a **client** includes them in a request, they are **advisory** — expressing preferences that a cache is not strictly required to honor.

> **Note:** `Cache-Control` is a broad topic with many directives (such as `no-cache`, `no-store`, `public`, `private`, `max-age`, `s-maxage`, and others). See [HTTP Caching](10-http-caching.md#cache-control) for the full set of directives, their meanings, and how freshness lifetimes are calculated.
>
> Reference: [RFC 9111, Section 5.2](https://www.rfc-editor.org/rfc/rfc9111#section-5.2).

## Connection

The `Connection` header controls connection management between two adjacent HTTP participants. It has two roles:

**1. Connection persistence:** Its most common values decide whether the connection stays open or closes after the current exchange:

```http
Connection: keep-alive
Connection: close
```

- **`keep-alive`** — asks that the connection stay open for subsequent requests. In HTTP/1.1 connections are persistent by default, so this value is typically only needed with older HTTP/1.0 servers. Note that `keep-alive` is a request, not a guarantee — either side may close the connection at any time.

- **`close`** — signals that the sender will close the connection after this exchange, overriding HTTP/1.1's default keep-alive behavior.

**2. Hop-by-hop header listing:** The `Connection` header also names header fields that are meant only for the immediate recipient and must not be forwarded. A proxy that sees `Connection: keep-alive` must handle both `Connection` and `Keep-Alive` locally and strip them before passing the message along.

> **Note:** The `Connection` header must not be used with HTTP/2 or HTTP/3, which manage connections through their own framing mechanisms. See [HTTP Connections](03-http-connections.md) for a full discussion of persistent connections, pipelining, and connection termination.
>
> Reference: [RFC 9110, Section 7.6.1](https://www.rfc-editor.org/rfc/rfc9110#section-7.6.1).

## Date

The `Date` header records **when** the message was created — essentially a timestamp on every HTTP message. It uses a fixed-length format called **IMF-fixdate** (defined in RFC 9110), which is always expressed in UTC with the abbreviation `GMT`:

```http
Date: Wed, 06 Aug 2003 16:43:50 GMT
```

Why does this matter? Caches use the `Date` header to calculate how old a response is. If a cached response was generated an hour ago and its `Cache-Control: max-age` says it is fresh for only 30 minutes, the cache knows the response is stale and needs to be revalidated.

Receivers must also accept two older date formats for backward compatibility:

- **RFC 850 format** — `Wednesday, 06-Aug-03 16:43:50 GMT` (uses a two-digit year and full day name)
- **asctime format** — `Wed Aug  6 16:43:50 2003` (the format produced by C's `asctime()` function)

> Reference: [RFC 9110, Sections 5.6.7 and 6.6.1](https://www.rfc-editor.org/rfc/rfc9110#section-5.6.7).

## Pragma (Deprecated)

Before HTTP/1.1 introduced `Cache-Control`, HTTP/1.0 had no standard way to tell caches what to do. The `Pragma` header was the workaround. Its only standardized directive is `no-cache`:

```http
Pragma: no-cache
```

When a client included `Pragma: no-cache` in a **request**, it was asking caches along the way: "Don't serve me a stored copy — check with the origin server first." This served the same purpose that `Cache-Control: no-cache` serves today.

Two important caveats:

- `Pragma` was only designed for **requests**. Its meaning in responses was never standardized — a server could include `Pragma: no-cache` in a response, but caches were not required to honor it.
- RFC 9111 formally **deprecated** the `Pragma` header. Modern implementations should use `Cache-Control` instead.

> Reference: [RFC 9111, Section 5.4](https://www.rfc-editor.org/rfc/rfc9111#section-5.4).

## Transfer-Encoding

The `Transfer-Encoding` header tells the recipient how the message body was **packaged for transit** — not what the content itself is, but how it was wrapped for delivery between two adjacent participants. It is a **hop-by-hop** header: each link in the chain can use a different transfer coding.

The most common value is `chunked`, which breaks the body into pieces, each prefixed with its size — useful when the server does not know the total body size in advance:

```http
Transfer-Encoding: chunked
Transfer-Encoding: gzip, chunked
```

When multiple codings are combined, they are applied in the listed order, and `chunked` must always be last.

> **Note:** `Transfer-Encoding` is specific to HTTP/1.1 and must not be used in HTTP/2 or HTTP/3, which use their own framing mechanisms. See [HTTP Entities](07-http-entities.md#transfer-encoding-hop-by-hop) for a detailed comparison of transfer encoding vs. content encoding, the chunked wire format, and worked examples.
>
> Reference: [RFC 9112, Sections 6.1 and 7](https://www.rfc-editor.org/rfc/rfc9112#section-6.1).

## Trailer

Most HTTP headers appear **before** the message body. But sometimes the sender does not know a value until the entire body has been sent — for example, a content digest that can only be computed after the last byte. The `Trailer` header announces that certain header fields will appear **after** the body.

How trailers are carried depends on the HTTP version:

| **HTTP Version** | **How Trailers Are Carried** |
| --- | --- |
| HTTP/1.0 | No standardized trailer mechanism |
| HTTP/1.1 | After the terminating zero-sized chunk |
| HTTP/2 | Trailing HEADERS block |
| HTTP/3 | Trailing HEADERS frame |

> **Note:** See [HTTP Entities — Chunked Transfer Encoding](07-http-entities.md#chunked-transfer-encoding) for a worked example showing trailers in an HTTP/1.1 chunked response.
>
> Reference: [RFC 9110, Sections 6.5 and 6.6.2](https://www.rfc-editor.org/rfc/rfc9110#section-6.5).

## Upgrade

HTTP/1.1 was designed for request/response exchanges, but sometimes a client and server want to switch to a completely different protocol on the same connection — most commonly **WebSocket**, which provides real-time, two-way communication (e.g., live chat or stock tickers).

The `Upgrade` header lets the client propose such a switch. It must be paired with `Connection: Upgrade` so that intermediaries know this request is not meant to be forwarded as-is.

If the server agrees, it responds with `101 Switching Protocols`:

**Client request** (relevant headers):

```http
GET /chat HTTP/1.1
Host: example.com
Connection: Upgrade
Upgrade: websocket
```

**Server response** (relevant headers):

```http
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
```

> These are abbreviated examples; a complete WebSocket handshake requires additional `Sec-WebSocket-*` fields.

After the `101` response, the connection is no longer HTTP — it becomes a two-way channel for the new protocol. Any protocol-specific handshakes happen at this point, and the original request that initiated the upgrade can be completed over the new protocol.

> **Note:** The `Upgrade` header is specific to HTTP/1.1 and must not be used with HTTP/2 or HTTP/3. Modern HTTP/2 connections over TLS are negotiated using ALPN (Application-Layer Protocol Negotiation), while cleartext HTTP/2 uses prior knowledge.
>
> Reference: [RFC 9110, Section 7.8](https://www.rfc-editor.org/rfc/rfc9110#section-7.8).

## Via

An HTTP message often does not travel directly from client to server — it may pass through one or more **intermediaries** such as proxies and gateways. The `Via` header records this journey. Each intermediary that handles the message appends an entry with the HTTP version it received and its own identifier:

```http
Via: 1.0 fred, 1.1 example.com (Apache/1.1)
```

Reading this left to right: the message first passed through an intermediary called `fred` (which received it over HTTP/1.0), then through `example.com` running Apache/1.1 (which received it over HTTP/1.1). The version in each entry is the version the intermediary **received**, not necessarily the version it used to forward the message onward.

This header is valuable for debugging — if a response is arriving corrupted or slow, the `Via` trail helps identify which intermediary may be responsible.

Not every intermediary adds a `Via` entry:

| **Intermediary** | **Forwarded Requests** | **Forwarded Responses** |
| --- | --- | --- |
| HTTP proxy | Required | Required |
| HTTP-to-HTTP gateway | Required | Optional |
| Established tunnel | Not inserted | Not inserted |

Tunnels do not add `Via` entries because, once established, they forward data transparently without inspecting or modifying the HTTP messages passing through.

> Reference: [RFC 9110, Section 7.6.3](https://www.rfc-editor.org/rfc/rfc9110#section-7.6.3).

## Warning (Obsolete)

> **Note:** The `Warning` header and all associated warning codes were **obsoleted** by RFC 9111. It is documented here for understanding older HTTP traffic and historical specifications.

The `Warning` header provided extra context about a message — particularly around caching — that the status code alone did not convey. For example, a cache might serve a stale (expired) response because it could not reach the origin server; the `Warning` header told the client "this response is stale, just so you know."

Each warning consisted of a three-digit code, the agent that generated it, and a human-readable message:

```http
Warning: 110 anderson/1.3.37 "Response is stale"
```

More than one `Warning` header could appear in a message. The following table lists the warning codes that were defined in RFC 2616:

| **Code** | **Text** | **Description** |
| --- | --- | --- |
| 110 | Response is stale | The cached response has passed its expiration time. |
| 111 | Revalidation failed | The cache could not reach the origin server to revalidate, so it returned a stale copy. |
| 112 | Disconnected operation | The cache is disconnected from the rest of the network. |
| 113 | Heuristic expiration | The cache guessed a freshness lifetime greater than 24 hours, and the response is also older than 24 hours. |
| 199 | Miscellaneous warning | A catch-all code for non-specific warnings. |
| 214 | Transformation applied | An intermediary modified the content coding or media type of the message body. |
| 299 | Miscellaneous persistent warning | Similar to 199 but indicates a persistent warning condition. |

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 2616](https://www.rfc-editor.org/rfc/rfc2616) | Historical HTTP/1.1 specification (1999) |
| [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) | HTTP Semantics |
| [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) | HTTP Caching |
| [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112) | HTTP/1.1 |
| [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113) | HTTP/2 |
| [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114) | HTTP/3 |
| [RFC 9530](https://www.rfc-editor.org/rfc/rfc9530) | Digest Fields |

---

[← Previous: Securing Web Traffic](15-http-security.md) | [Next: HTTP Request Headers →](17-http-request-headers.md)
