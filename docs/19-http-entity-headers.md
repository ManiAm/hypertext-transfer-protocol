# HTTP Entity Headers

The [previous chapter](18-http-response-headers.md) covered response headers. This chapter covers **entity headers** — headers that describe the content carried in the body of an HTTP message, such as its type, encoding, length, and language.

Entity headers most often appear in responses, but they also appear in requests that carry a body (such as `POST` and `PUT`). A response to a `HEAD` request includes entity headers describing what the body *would* contain, even though no body is sent.

> **Terminology:** Earlier specifications (RFC 2616) used the term *entity*. Modern specifications (RFC 9110) use *representation* — the data and metadata reflecting the state of a resource. See [HTTP Entities](07-http-entities.md) for a detailed discussion.

## Overview

| **Header** | **Description** |
| --- | --- |
| `Allow` | Permitted methods for the resource |
| `Content-Encoding` | Compression applied to the content |
| `Content-Language` | Natural language(s) of the content |
| `Content-Length` | Size of the body in bytes |
| `Content-Location` | Alternate URL for the returned content |
| `Content-Range` | Byte range of a partial response |
| `Content-Type` | Media type of the content |
| `Expires` | Date after which the response is considered stale |
| `Last-Modified` | Date the resource was last changed |

## Content-Type

Specifies the **media type** of the body — telling the recipient whether it is HTML, JSON, an image, or any other format. In responses, it describes the content being sent; in requests (such as `POST`), it tells the server what type of data the client is sending.

```http
Content-Type: text/html; charset=utf-8
Content-Type: application/json
Content-Type: multipart/form-data; boundary=something
```

> **Note:** See [HTTP Entities — Media Types](07-http-entities.md#media-types) for a full discussion of media types, the `type/subtype` naming scheme, character sets, and MIME sniffing.
>
> Reference: [RFC 9110, Section 8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.3).

## Content-Encoding

Indicates any compression or transformation applied to the content. The recipient uses this header to decompress the body. This is an **end-to-end** encoding — it stays in place for the entire journey from sender to final recipient, unlike `Transfer-Encoding` which is hop-by-hop.

```http
Content-Encoding: gzip
Content-Encoding: br
```

> **Note:** See [HTTP Entities — Content Encoding](07-http-entities.md#content-encoding-end-to-end) for the full list of coding values, the difference between content encoding and transfer encoding, and how they interact.
>
> Reference: [RFC 9110, Section 8.4](https://www.rfc-editor.org/rfc/rfc9110#section-8.4).

## Content-Length

Specifies the size of the message body in bytes (octets). The recipient uses this to determine where the message ends, which is essential on [persistent connections](03-http-connections.md#complications-of-persistent-connections) where multiple messages share the same connection.

```http
Content-Length: 348
```

When the body size is not known in advance (e.g., dynamically generated content), the server uses [chunked transfer encoding](07-http-entities.md#chunked-transfer-encoding) instead. `Content-Length` and `Transfer-Encoding: chunked` must not both appear in the same message.

> Reference: [RFC 9110, Section 8.6](https://www.rfc-editor.org/rfc/rfc9110#section-8.6).

## Content-Language

Specifies the natural language(s) intended for the audience of the content. Multiple languages can be listed if the content is intended for a multilingual audience.

```http
Content-Language: en-US
Content-Language: de-DE, en-CA
```

Language tags follow the format defined by [BCP 47](https://www.rfc-editor.org/info/bcp47) — typically a two-letter language code (e.g., `en`, `fr`) optionally followed by a region (e.g., `en-US`, `fr-CA`). This header describes who the content is *for*, which may differ from all the languages *used in* the content.

> Reference: [RFC 9110, Section 8.5](https://www.rfc-editor.org/rfc/rfc9110#section-8.5).

## Content-Location

Provides the URL for the specific representation returned in the response body. This is useful when a resource is available at multiple URLs or in multiple formats.

```http
Content-Location: /documents/foo.json
```

For example, if a client requests `https://example.com/documents/foo` with `Accept: application/json`, the server returns the JSON representation and includes `Content-Location: /documents/foo.json` — the direct URL for that specific format. Future requests to that direct URL can skip content negotiation.

| **Request header** | **Response header** |
| --- | --- |
| `Accept: application/json` | `Content-Location: /documents/foo.json` |
| `Accept: application/xml` | `Content-Location: /documents/foo.xml` |
| `Accept: text/plain` | `Content-Location: /documents/foo.txt` |

> **Note:** `Content-Location` and `Location` serve different purposes. `Location` (a [response header](18-http-response-headers.md#location)) identifies a redirect target or the URL of a newly created resource. `Content-Location` identifies the direct URL of the representation in the current response body.
>
> Reference: [RFC 9110, Section 8.7](https://www.rfc-editor.org/rfc/rfc9110#section-8.7).

## Content-Range

Indicates which portion of a resource the response body contains, used when the server sends a partial response (`206 Partial Content`) in answer to a [Range request](17-http-request-headers.md#range). The value specifies the byte range and total resource size:

```http
Content-Range: bytes 0-1199/2000
Content-Range: bytes 500-999/2000
```

The first example means: "This response contains bytes 0 through 1199 of a 2000-byte resource." Bytes are numbered starting from 0.

> Reference: [RFC 9110, Section 14.4](https://www.rfc-editor.org/rfc/rfc9110#section-14.4).

## Allow

Lists the HTTP methods that the target resource supports. The server must include this header in a `405 Method Not Allowed` response so the client knows which methods are permitted.

```http
Allow: GET, HEAD, POST
```

> Reference: [RFC 9110, Section 10.2.1](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.1).

## Caching-Related Entity Headers

Two entity headers are central to the HTTP caching mechanism. They are introduced briefly here; see [HTTP Caching](10-http-caching.md) for detailed explanations.

**`Expires`** — specifies a date and time after which the response should be considered stale. When both `Expires` and `Cache-Control: max-age` are present, `max-age` takes precedence. See [HTTP Caching — Expiration](10-http-caching.md#expiration).

```http
Expires: Thu, 01 Dec 2025 16:00:00 GMT
```

**`Last-Modified`** — indicates when the server believes the resource was last changed. Caches use this value in conditional requests via `If-Modified-Since` to avoid downloading unchanged content. See [HTTP Caching — Validation](10-http-caching.md#validation).

```http
Last-Modified: Tue, 15 Nov 2024 12:45:26 GMT
```

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, §8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.3) | Content-Type |
| [RFC 9110, §8.4](https://www.rfc-editor.org/rfc/rfc9110#section-8.4) | Content-Encoding |
| [RFC 9110, §8.5](https://www.rfc-editor.org/rfc/rfc9110#section-8.5) | Content-Language |
| [RFC 9110, §8.6](https://www.rfc-editor.org/rfc/rfc9110#section-8.6) | Content-Length |
| [RFC 9110, §8.7](https://www.rfc-editor.org/rfc/rfc9110#section-8.7) | Content-Location |
| [RFC 9110, §14.4](https://www.rfc-editor.org/rfc/rfc9110#section-14.4) | Content-Range |
| [RFC 9110, §10.2.1](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.1) | Allow |
| [RFC 9111, §5.3](https://www.rfc-editor.org/rfc/rfc9111#section-5.3) | Expires |
| [RFC 9110, §8.8.2](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.2) | Last-Modified |

---

[← Previous: HTTP Response Headers](18-http-response-headers.md) | [Next: Nginx Getting Started →](20-nginx-getting-started.md)
