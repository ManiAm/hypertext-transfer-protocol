# HTTP Request Headers

The [previous chapter](16-http-general-headers.md) covered general headers. This chapter covers **request headers** — headers that only appear in HTTP requests. They allow the client to provide information about itself, express preferences for the response, and control how the request is processed.

## Overview

| **Header** | **Description** |
| --- | --- |
| `Accept` | Preferred media types |
| `Accept-Charset` | Preferred character encodings (deprecated) |
| `Accept-Encoding` | Preferred content encodings (compression) |
| `Accept-Language` | Preferred languages |
| `Authorization` | Client credentials for the origin server |
| `Cookie` | Previously received cookies |
| `Expect` | Expected server behavior (e.g., `100-continue`) |
| `From` | E-mail address of the requesting user |
| `Host` | Target host and port (required in HTTP/1.1) |
| `If-Match` | Conditional: proceed only if ETag matches |
| `If-Modified-Since` | Conditional: proceed only if modified after this date |
| `If-None-Match` | Conditional: proceed only if ETag does not match |
| `If-Range` | Conditional range request |
| `If-Unmodified-Since` | Conditional: proceed only if unmodified since this date |
| `Max-Forwards` | Hop limit for TRACE and OPTIONS |
| `Origin` | Origin of a cross-origin request |
| `Proxy-Authorization` | Client credentials for a proxy |
| `Range` | Requested byte range(s) |
| `Referer` | URL of the referring page |
| `TE` | Acceptable transfer encodings |
| `User-Agent` | Client software identification |

## Content Negotiation Headers

The `Accept`, `Accept-Encoding`, `Accept-Language`, and `Accept-Charset` headers allow the client to express preferences for the response format. The server uses these headers to select the best representation of the requested resource.

```http
Accept: text/html, application/json
Accept-Encoding: gzip, br
Accept-Language: en-US, fr;q=0.5
```

Each header negotiates a different dimension — media type, compression, language, or character encoding. Options can be ranked using **quality values** (`q=0` to `q=1`) to indicate relative preference.

> **Note:** `Accept-Charset` is deprecated — UTF-8 has become nearly universal, making charset negotiation unnecessary. See [HTTP Content Negotiation](08-http-content-negotiation.md) for a full discussion of these headers, quality values, wildcards, and how the server selects a representation.

## Conditional Request Headers

Conditional headers make a request method contingent on a condition. The server evaluates the condition and either proceeds normally or returns a short response (such as `304 Not Modified` or `412 Precondition Failed`) without transferring the full body.

### If-Modified-Since / If-None-Match

These headers are primarily used for **cache validation**. A cache sends them to check whether a stored response is still current:

- **`If-Modified-Since`** — proceed only if the resource has been modified after the specified date.
- **`If-None-Match`** — proceed only if the resource's ETag does not match any of the specified values.

```http
If-Modified-Since: Sat, 29 Oct 1994 19:43:31 GMT
If-None-Match: "abc123", "def456"
```

If the condition is false (the resource has not changed), the server responds with `304 Not Modified` and no body, saving bandwidth. See [HTTP Caching — Validation](10-http-caching.md#validation) for a detailed explanation of how conditional requests work in the caching context.

### If-Match / If-Unmodified-Since

These headers are used for **safe updates** — preventing a client from accidentally overwriting changes made by another client (the **lost update problem**):

- **`If-Match`** — proceed only if the resource's current ETag matches one of the specified values.
- **`If-Unmodified-Since`** — proceed only if the resource has not been modified after the specified date.

```http
If-Match: "bfc13a64729c4290ef5b2c2730249c88ca92d82d"
If-Unmodified-Since: Sat, 29 Oct 1994 19:43:31 GMT
```

If the condition fails (the resource has changed since the client last read it), the server responds with `412 Precondition Failed`. This is especially useful with `PUT` — the client can ensure it is updating the version it expects, not a version modified by someone else in the meantime.

> **Note:** ETags are strings placed between double quotes and may be prefixed with `W/` to indicate a weak comparison. See [HTTP Caching — Other Caching Headers](10-http-caching.md#other-caching-headers) for details on strong vs. weak ETags.

### If-Range

Used in combination with the `Range` header to resume an interrupted download. `If-Range` specifies an ETag or date — if the resource has not changed, the server sends only the requested byte range; if it has changed, the server sends the entire resource. This avoids a separate conditional request followed by a range request.

## Authentication Headers

### Authorization

Presents credentials to the **origin server** to access a protected resource. The server typically triggers this by responding with `401 Unauthorized` and a `WWW-Authenticate` header indicating the required authentication scheme.

```http
Authorization: Basic YWxhZGRpbjpvcGVuc2VzYW1l
```

### Proxy-Authorization

Similar to `Authorization`, but presents credentials to a **proxy server**. The proxy triggers this by responding with `407 Proxy Authentication Required` and a `Proxy-Authenticate` header. This is a hop-by-hop header — it is consumed by the first proxy that requires it.

> **Note:** See [HTTP Authentication](14-http-authentication.md) for a full discussion of basic and digest authentication, including the challenge/response flow.

## Cookie

Sends cookies previously stored by the server via the `Set-Cookie` response header. Cookies are sent as a semicolon-separated list of name-value pairs:

```http
Cookie: PHPSESSID=298zf09hf012fh2; csrftoken=u32t4o3tb3gg43; _gat=1
```

> **Note:** See [HTTP State Management Using Cookies](13-http-cookies.md) for a full discussion of how cookies work, their attributes, and their security implications.

## Host

Specifies the target host and optional port number for the request. This header is required in all HTTP/1.1 requests and allows multiple websites to be served from the same IP address (**virtual hosting**).

```http
Host: www.example.com
Host: www.example.com:8080
```

If the port is omitted, the default for the scheme is assumed (80 for HTTP, 443 for HTTPS).

## User-Agent

Identifies the client software making the request — typically the browser name and version. Servers use this for logging, analytics, and occasionally to tailor responses for specific clients.

```http
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:12.0) Gecko/20100101 Firefox/12.0
```

Other types of user agents include search engine crawlers, mobile apps, and command-line tools. Proxies do not modify this header when forwarding a request — they use the `Via` header instead (see [HTTP General Headers](16-http-general-headers.md#via)).

## Expect

Indicates behavior the client expects from the server. The only standardized value is `100-continue`, which asks the server to confirm it is willing to accept the request body before the client sends it. This is useful for large uploads — the client can avoid sending a large body only to have it rejected.

```http
PUT /upload/video.mp4 HTTP/1.1
Host: example.com
Content-Type: video/h264
Content-Length: 1234567890987
Expect: 100-continue
```

The server responds with `100 Continue` to signal the client should proceed, or with an error status (such as `413 Content Too Large` or `417 Expectation Failed`) to reject the request before the body is sent. See [HTTP Status Codes](06-http-status-codes.md) for details on `100` and `417`.

## Range

Requests that the server send only a portion of the resource, specified as one or more byte ranges. This is commonly used to **resume interrupted downloads** or to fetch parts of a large file.

```http
Range: bytes=200-1000
Range: bytes=200-1000, 2000-6576, 19000-
```

If the range is valid, the server responds with `206 Partial Content` and the requested bytes. If the range cannot be satisfied, the server responds with `416 Range Not Satisfiable`.

## From

Contains the e-mail address of the human user or operator responsible for the request. This header is primarily used by automated agents (such as web crawlers) so that server administrators can contact the operator if the agent causes problems.

```http
From: webmaster@example.org
```

> **Note:** `From` is easily spoofed and should not be used for authentication or access control.

## Referer

Identifies the URL of the page that linked to the current request. When a user clicks a link on page A to load page B, the request for page B includes `Referer: <URL of page A>`. This is useful for analytics and logging.

```http
Referer: https://en.wikipedia.org/wiki/Main_Page
```

The `Referer` header is not included when the user types a URL directly into the browser's address bar, or when navigating from an HTTPS page to an HTTP page.

> **Note:** The correct spelling is "referrer." The misspelling was introduced in an early HTTP specification and preserved for backward compatibility.

## Origin

Identifies the **origin** (scheme, host, and optional port) of the request. Browsers add this header automatically for cross-origin requests and certain same-origin requests (such as `POST`). Unlike `Referer`, it does not include the path.

```http
Origin: https://www.example.com
```

The `Origin` header is a key part of the **Cross-Origin Resource Sharing (CORS)** mechanism, which controls whether a web page from one origin can access resources on a different origin.

## TE

Indicates which transfer encodings the client is willing to accept, and whether it supports trailers in chunked responses. This is a hop-by-hop header.

```http
TE: trailers, deflate
```

The value `trailers` signals that the client can process trailer fields appended after a chunked message body. See [HTTP General Headers — Trailer](16-http-general-headers.md#trailer) for more on trailers.

## Max-Forwards

Limits the number of times a request can be forwarded through intermediaries. It is used only with the `TRACE` and `OPTIONS` methods to diagnose forwarding paths or detect loops. Each intermediary decrements the value by one; when it reaches zero, the intermediary responds directly instead of forwarding.

```http
Max-Forwards: 10
```

This is conceptually similar to the **TTL (Time to Live)** field in IP packets.

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, §10.1](https://www.rfc-editor.org/rfc/rfc9110#section-10.1) | Request header fields overview |
| [RFC 9110, §10.1.1](https://www.rfc-editor.org/rfc/rfc9110#section-10.1.1) | Expect |
| [RFC 9110, §10.1.2](https://www.rfc-editor.org/rfc/rfc9110#section-10.1.2) | From |
| [RFC 9110, §10.1.4](https://www.rfc-editor.org/rfc/rfc9110#section-10.1.4) | Max-Forwards |
| [RFC 9110, §11.6](https://www.rfc-editor.org/rfc/rfc9110#section-11.6) | Authorization and credentials |
| [RFC 9110, §12.5](https://www.rfc-editor.org/rfc/rfc9110#section-12.5) | Content negotiation headers |
| [RFC 9110, §13](https://www.rfc-editor.org/rfc/rfc9110#section-13) | Conditional request headers |
| [RFC 9110, §14.2](https://www.rfc-editor.org/rfc/rfc9110#section-14.2) | Range requests |
| [RFC 9110, §7.1](https://www.rfc-editor.org/rfc/rfc9110#section-7.1) | Host and :authority |
| [RFC 9110, §10.1.5](https://www.rfc-editor.org/rfc/rfc9110#section-10.1.5) | User-Agent |
| [RFC 6265, §5.4](https://www.rfc-editor.org/rfc/rfc6265#section-5.4) | Cookie header |

---

[← Previous: HTTP General Headers](16-http-general-headers.md) | [Next: HTTP Response Headers →](18-http-response-headers.md)
