# HTTP Response Headers

The [previous chapter](17-http-request-headers.md) covered request headers. This chapter covers **response headers** — headers that only appear in HTTP responses. They provide information about the server, the response, and instructions for how the client or intermediaries should handle it.

## Overview

| **Header** | **Description** |
| --- | --- |
| `Accept-Ranges` | Whether the server supports range requests |
| `Age` | Time the response has been in a cache |
| `ETag` | Version identifier for the resource |
| `Location` | URL for redirection or newly created resource |
| `Proxy-Authenticate` | Authentication challenge from a proxy |
| `Retry-After` | When the client should retry a failed request |
| `Server` | Server software identification |
| `Set-Cookie` | Sends cookies to the client |
| `Vary` | Which request headers affect the response |
| `WWW-Authenticate` | Authentication challenge from the origin server |

## Server

Identifies the software handling the request on the server side — the response counterpart of the `User-Agent` request header. Proxies do not modify this header when forwarding; they use the `Via` header instead (see [HTTP General Headers](16-http-general-headers.md#via)).

```http
Server: Apache/2.4.1 (Unix)
Server: nginx/1.25.3
```

> **Note:** Overly detailed `Server` values can reveal implementation details that make it easier for attackers to target known vulnerabilities. Many production servers truncate or omit this header.

## Vary

Tells caches that the response was selected based on specific request headers, so the cache must consider those headers when deciding whether a stored response can serve a future request.

```http
Vary: Accept-Encoding, Accept-Language
```

For example, `Vary: Accept-Encoding` means the server chose a particular content encoding (say, gzip) based on the client's `Accept-Encoding` header. A cache must not serve this gzip-compressed response to a client that only accepts Brotli — it must store separate entries for each encoding value. Setting `Vary: *` effectively disables caching for that resource.

This header is closely related to both [content negotiation](08-http-content-negotiation.md) and [caching](10-http-caching.md#other-caching-headers). The `Vary` values become part of the [cache key](10-http-caching.md#cache-key).

## Location

Specifies a URL that the client should use instead of (or in addition to) the originally requested URL. It appears in two contexts:

- **Redirects** (`3xx` responses) — indicates where the client should go next. See [URL Redirection](12-http-redirection.md) for details on permanent, temporary, and special redirects.
- **Resource creation** (`201 Created`) — indicates the URL of the newly created resource.

```http
Location: https://www.example.com/new-page
Location: /relative/path
```

The value can be an absolute URL or a relative URI reference, which the client resolves against the request URL.

> Reference: [RFC 9110, Section 10.2.2](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.2).

## Retry-After

Tells the client when it should try the request again. It appears in responses where the server cannot immediately fulfill the request:

- **`503 Service Unavailable`** — the server is temporarily overloaded or under maintenance.
- **`429 Too Many Requests`** — the client has exceeded a rate limit.
- **Redirect responses** (`301`, `302`, `307`) — how long the client should wait before following the redirect.

The value can be a number of seconds or an absolute date:

```http
Retry-After: 120
Retry-After: Fri, 07 Nov 2025 23:59:59 GMT
```

> Reference: [RFC 9110, Section 10.2.3](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3).

## Caching Headers

Several response headers are central to the HTTP caching mechanism. They are introduced briefly here; see [HTTP Caching](10-http-caching.md#other-caching-headers) for detailed explanations and examples.

**`Age`** — reports how many seconds the response has been sitting in a cache since it was generated or last validated by the origin server. A value of `0` typically means the response was just fetched.

```http
Age: 1200
```

**`ETag`** — a server-generated identifier for a specific version of a resource. ETags come in two forms: a **strong** ETag (e.g., `"abc123"`) guarantees byte-for-byte equality, while a **weak** ETag (prefixed with `W/`, e.g., `W/"abc123"`) indicates semantic equivalence. Caches use ETags in conditional requests via `If-None-Match`.

```http
ETag: "737060cd8c284d8af7ad3082f209582d"
```

## Accept-Ranges

Indicates whether the server supports **range requests** for the resource, allowing clients to request specific byte ranges (useful for resuming downloads or fetching parts of large files):

```http
Accept-Ranges: bytes
Accept-Ranges: none
```

- **`bytes`** — the server accepts byte-range requests. The client can use the `Range` request header to request specific portions.
- **`none`** — the server does not support range requests for this resource.

> **Note:** Despite the `Accept-` prefix, this is a *response* header — it is unrelated to the content negotiation `Accept` headers used in requests.

> Reference: [RFC 9110, Section 14.3](https://www.rfc-editor.org/rfc/rfc9110#section-14.3).

## Authentication Headers

**`WWW-Authenticate`** — included in a `401 Unauthorized` response. It specifies the authentication scheme the client must use to access the resource.

```http
WWW-Authenticate: Basic realm="Example"
```

**`Proxy-Authenticate`** — included in a `407 Proxy Authentication Required` response. It specifies the authentication scheme the client must use to authenticate with the proxy.

> **Note:** See [HTTP Authentication](14-http-authentication.md) for a full discussion of basic and digest authentication, including the challenge/response flow with these headers.

## Set-Cookie

Sends one or more cookies from the server to the client. The client stores them and includes them in subsequent requests via the `Cookie` header.

```http
Set-Cookie: sessionId=abc123; Path=/; HttpOnly; Secure
```

> **Note:** See [HTTP State Management Using Cookies](13-http-cookies.md) for a full discussion of cookie attributes, scope, security implications, and how state management works in HTTP.

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, §10.2](https://www.rfc-editor.org/rfc/rfc9110#section-10.2) | Response header fields |
| [RFC 9110, §10.2.2](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.2) | Location |
| [RFC 9110, §10.2.3](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3) | Retry-After |
| [RFC 9110, §10.2.4](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.4) | Server |
| [RFC 9110, §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3) | ETag |
| [RFC 9110, §12.5.5](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.5) | Vary |
| [RFC 9110, §14.3](https://www.rfc-editor.org/rfc/rfc9110#section-14.3) | Accept-Ranges |
| [RFC 9110, §11.6.1](https://www.rfc-editor.org/rfc/rfc9110#section-11.6.1) | WWW-Authenticate |
| [RFC 9111, §5.1](https://www.rfc-editor.org/rfc/rfc9111#section-5.1) | Age |
| [RFC 6265, §4.1](https://www.rfc-editor.org/rfc/rfc6265#section-4.1) | Set-Cookie |

---

[← Previous: HTTP Request Headers](17-http-request-headers.md) | [Next: HTTP Entity Headers →](19-http-entity-headers.md)
