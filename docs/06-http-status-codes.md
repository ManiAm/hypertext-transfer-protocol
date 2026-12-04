# HTTP Status Codes

The [previous chapter](05-http-methods.md) covered HTTP methods — what the client asks the server to do. This chapter covers **status codes** — how the server reports the result. As introduced in [HTTP Messages](04-http-messages.md#status-line), every HTTP response includes a three-digit status code that tells the client what happened with its request.

## Overview

Status codes are grouped into five categories based on their first digit:

| **Category** | **Meaning**   | **Description** |
| ------------ | ------------- | --------------- |
| `1xx`        | Informational | The request was received; the server is sending an interim response before the final result. |
| `2xx`        | Success       | The request was successfully received, understood, and accepted. |
| `3xx`        | Redirection   | Further action is needed to complete the request (typically following a new URL). |
| `4xx`        | Client Error  | The request appears to be faulty — the problem is on the client's side. |
| `5xx`        | Server Error  | The server failed to fulfill a valid request (internal error, upstream failure, or unsupported functionality). |

The following flowchart shows how a server decides which status code category to use:

<img src="../pics/http-status-code-flowchart-new.png" alt="HTTP status code decision flowchart" width="700">

> For a more detailed interactive version, see [Choosing an HTTP Status Code](https://www.codetinkerer.com/2015/12/04/choosing-an-http-status-code.html).

A popular (and crude) cheat sheet that circulates among developers makes the five categories easy to remember:

<img src="../pics/http-status-codes-in-a-nutshell.jpg" alt="HTTP status codes in a nutshell" width="200">

> **Note:** The reason phrase (e.g., "OK", "Not Found") is an optional human-readable label that accompanies the status code in HTTP/1.x. Clients rely on the numeric code, not the phrase. HTTP/2 and HTTP/3 do not carry reason phrases at all.

### Fallback Rule for Unrecognized Codes

Not every three-digit number has a defined meaning — the HTTP specification only assigns specific codes (like `200`, `404`, or `503`). But what happens if a client receives a code it doesn't recognize?

The rule is **look at the first digit**. Within each category, the `x00` code serves as the fallback. If a client receives `491` and doesn't know what it means, it treats it as `400 Bad Request` — the generic client error. Similarly, an unknown `592` would be treated as `500 Internal Server Error`.

## Informational `1xx`

Informational responses are **interim** — they indicate that the server has received the request and the client should continue or wait. They are not the final result.

A single HTTP request can produce zero or more informational (`1xx`) responses before a **final (`2xx`–`5xx`) response**. Most HTTP exchanges involve a single final response. Interim responses are used in specific scenarios such as `Expect: 100-continue` or `103 Early Hints`.

### `100` Continue

The server is willing to accept the request body — go ahead and send it. This is used when the client includes the `Expect: 100-continue` header — typically before sending a large body — to check whether the server is willing to accept it.

In the diagram below, the client wants to upload a file, but before sending the (potentially large) body, it asks the server "are you OK with this?" The server replies with `100 Continue` (interim), the client sends the body, and finally the server replies with `201 Created` (final).

<img src="../pics/interim.png" alt="Interim and final response" width="500">

> Note that receiving `100` does not guarantee that the complete request will eventually be accepted; the server may still reject it after reviewing the body.

### `101` Switching Protocols

The server agrees to switch to the protocol requested by the client via the HTTP/1.1 `Upgrade` header — for example, upgrading to a WebSocket connection.

### `103` Early Hints

The server sends preliminary `Link` headers so the client can start loading resources (such as stylesheets or scripts) before the final response arrives.



## Success `2xx`

Success responses indicate that the request was received, understood, and accepted.

### `200` OK

The request succeeded. This is the most common status code. The meaning depends on the method: for `GET`, the response body contains a representation of the requested resource; for `POST`, the body contains the result of the action.

### `201` Created

The request succeeded and a new resource was created. This is the typical response to a `POST` or `PUT` request that creates a resource. The server usually includes a `Location` header with the URL of the new resource.

### `202` Accepted

The request has been accepted for processing, but the processing has not been completed. The server makes no guarantee about the outcome — the client may check back later or be notified through another mechanism, but is not required to.

### `203` Non-Authoritative Information

The request succeeded, but an intermediary proxy has modified the content of the origin server's original `200 OK` response. This status code informs the client that the returned content has undergone a transformation.

### `204` No Content

The request succeeded, but the server has no content to return in the response body. This is commonly used for successful `DELETE` or `PUT` requests where no response body is needed.

### `205` Reset Content

The request succeeded. The server asks the client to reset the view that sent the request — for example, clearing a form after a successful submission.

### `206` Partial Content

The server is delivering only part of the resource because the client sent a `Range` header requesting specific byte ranges. This is commonly used for resuming interrupted downloads. The response may contain a single byte range or multiple byte ranges in a `multipart/byteranges` body.



## Redirection `3xx`

Redirection responses indicate that the client must take additional action — usually following a new URL provided in the `Location` header — to complete the request. The most common redirect codes are:

| **Code** | **Name** | **Description** |
| --- | --- | --- |
| `300` | Multiple Choices | Multiple representations are available; the client or user should choose one. |
| `301` | Moved Permanently | The resource has been permanently moved to a new URL. |
| `302` | Found | The resource is temporarily at a different URL. |
| `303` | See Other | The response to the request can be found at a different URL using `GET` or `HEAD`. |
| `304` | Not Modified | The cached copy is still valid; no need to transfer the resource again. |
| `307` | Temporary Redirect | Same as `302`, but the client must not change the request method. |
| `308` | Permanent Redirect | Same as `301`, but the client must not change the request method. |

> **Note:** `304 Not Modified` is a special case — it is not a redirect to a different URL but rather a signal that the client's cached version is still up to date. It is used with conditional `GET` and `HEAD` requests (see [HTTP Methods](05-http-methods.md#get)).

Redirect status codes are covered in detail in [URL Redirection](12-http-redirection.md).



## Client Error `4xx`

Client error responses indicate that the request cannot be fulfilled due to a problem on the client's side — whether bad syntax, missing authentication, insufficient permissions, or other constraints.

### `400` Bad Request

The server cannot process the request due to a client error, such as malformed syntax, invalid parameters, or a request the server considers deceptive.

### `401` Unauthorized

The request requires authentication. The client either did not provide credentials or the credentials are invalid. The server includes a `WWW-Authenticate` header indicating the authentication scheme to use. See [HTTP Authentication](14-http-authentication.md).

### `402` Payment Required

Reserved for future use. Not widely implemented.

### `403` Forbidden

The server understood the request but refuses to fulfill it. Unlike `401`, providing the same authentication credentials again will not help. However, different credentials with sufficient permissions may resolve the issue. Access may also be denied for reasons unrelated to authentication, such as an IP-based block.

### `404` Not Found

The server cannot find the requested resource. This is the most well-known HTTP error, commonly caused by a mistyped URL or a resource that has been moved or deleted. A server may also use `404` to intentionally conceal the existence of a resource it refuses to reveal.

### `405` Method Not Allowed

The request method is recognized by the server but is not allowed for the target resource. The server includes an `Allow` header listing the permitted methods.

### `406` Not Acceptable

The server cannot produce a response matching the client's `Accept` headers (media type, language, encoding, etc.). The server could provide a default representation but chooses not to.

### `407` Proxy Authentication Required

Similar to `401`, but the client must first authenticate with the proxy server. The proxy includes a `Proxy-Authenticate` header indicating the authentication scheme to use. See [HTTP Intermediaries](09-http-intermediaries.md#forward-proxy).

### `408` Request Timeout

The server timed out waiting for the client to finish sending the request.

### `409` Conflict

The request conflicts with the current state of the resource. For example, trying to update a resource that another client has modified since the last read.

### `410` Gone

The target resource is no longer available at the origin server, and this condition is likely to be permanent. Unlike `404`, `410` indicates that the server has reason to believe the resource will remain unavailable.

### `411` Length Required

The server requires a `Content-Length` header, and the request did not include one.

### `412` Precondition Failed

A condition specified in the request headers (such as `If-Match` or `If-Unmodified-Since`) evaluated to false. This prevents the client from accidentally overwriting changes made by another client.

### `413` Content Too Large

The request body is larger than the server is willing or able to process.

### `414` URI Too Long

The request URL is longer than the server can handle. This may occur when query strings become excessively long.

### `415` Unsupported Media Type

The request body uses a media type or content encoding that the server does not support. For example, sending XML to an endpoint that only accepts JSON, or using an unsupported compression format.

### `416` Range Not Satisfiable

The client requested a byte range (via the `Range` header) that is not valid for the resource. For example, requesting bytes 3000–4000 of a 2400-byte file.

### `417` Expectation Failed

The server cannot meet the expectation specified in the request's `Expect` header.

### `421` Misdirected Request

The request was directed at a server that is not able to produce an authoritative response for the target URI. For example, a server that hosts multiple domains may reject a request that was routed to the wrong domain via connection reuse.

### `422` Unprocessable Content

The server understands the request and its syntax is correct, but it cannot process the contained instructions. For example, a JSON body that is valid JSON but contains semantic errors (such as a negative age value).

### `425` Too Early

The server is unwilling to process a request that might be replayed. This is used with TLS early data (0-RTT) to protect against replay attacks.

### `426` Upgrade Required

The server refuses to process the request using the current protocol and requires the client to upgrade to a different protocol, as indicated by the `Upgrade` header in the response.

### `428` Precondition Required

The server requires the request to be conditional (e.g., include an `If-Match` header). This is used to prevent lost updates — the server wants the client to prove it has read the current state of the resource before modifying it.

### `429` Too Many Requests

The client has sent too many requests in a given time period (rate limiting). The server may include a `Retry-After` header indicating when the client can try again.

### `431` Request Header Fields Too Large

The server refuses to process the request because the request header fields are too large, either individually or in total.

### `451` Unavailable for Legal Reasons

The server is denying access to the resource as a consequence of a legal demand. The status code is a reference to Ray Bradbury's novel *Fahrenheit 451*.



## Server Error `5xx`

Server error responses indicate that the server failed to fulfill a valid request. This may be due to an internal error, an upstream failure, or unsupported functionality.

### `500` Internal Server Error

A generic error indicating that the server encountered an unexpected condition. This is the catch-all status code for server-side problems.

### `501` Not Implemented

The server does not support the functionality required to fulfill the request. For example, the server receives an HTTP method that it does not recognize and cannot support for any resource.

> The distinction between `405` and `501` is important: `405 Method Not Allowed` means the server recognizes the method but the target resource does not support it. `501 Not Implemented` means the server does not recognize or implement the required functionality at all.

### `502` Bad Gateway

The server, acting as a gateway or proxy, received an invalid response from an upstream server it contacted on the client's behalf.

### `503` Service Unavailable

The server is temporarily unable to handle the request, usually due to overload or scheduled maintenance. The server may include a `Retry-After` header indicating when the client should try again.

### `504` Gateway Timeout

The server, acting as a gateway or proxy, did not receive a timely response from an upstream server.

### `505` HTTP Version Not Supported

The server does not support, or refuses to support, the major HTTP version used in the request.

### `511` Network Authentication Required

The client needs to authenticate to gain network access. This is typically used by captive portals (such as Wi-Fi login pages at airports or hotels) that intercept traffic before allowing internet access.



## Commonly Confused Status Codes

Some status codes have subtle but important differences. The following comparisons highlight the key distinctions:

| **Codes** | **Key Difference** |
| --- | --- |
| `200` vs `201` | General success vs. creation of a new resource. |
| `201` vs `202` | Resource already created vs. processing not yet completed. |
| `200` vs `204` | Success with content vs. success without content. |
| `301` vs `308` | Both permanent redirects; only `308` guarantees the request method is preserved. |
| `302` vs `307` | Both temporary redirects; only `307` guarantees the request method is preserved. |
| `401` vs `403` | Authentication required (provide or fix credentials) vs. access denied regardless (different credentials or permissions may help, but re-sending the same ones will not). |
| `404` vs `410` | Resource not found (or concealed) vs. known to be permanently unavailable. |
| `405` vs `501` | Resource does not allow this method vs. server does not implement this method at all. |
| `409` vs `412` | Resource state conflict vs. failed explicit request precondition. |
| `415` vs `422` | Unsupported content format or encoding vs. correct format but semantically invalid content. |
| `408` vs `504` | Timeout receiving a client's request vs. timeout waiting for an upstream server. |
| `502` vs `503` | Invalid upstream response vs. temporary service unavailability. |
| `502` vs `504` | Invalid upstream response vs. upstream response timeout. |



## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110 — Section 15](https://www.rfc-editor.org/rfc/rfc9110#section-15) | HTTP status code semantics |
| [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585) | Additional HTTP status codes (`428`, `429`, `431`, `511`) |
| [RFC 8297](https://www.rfc-editor.org/rfc/rfc8297) | `103` Early Hints |
| [RFC 8470](https://www.rfc-editor.org/rfc/rfc8470) | `425` Too Early |
| [RFC 7725](https://www.rfc-editor.org/rfc/rfc7725) | `451` Unavailable for Legal Reasons |
| [IANA HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes) | Official registry of all HTTP status codes |

---

[← Previous: HTTP Methods](05-http-methods.md) | [Next: HTTP Entities →](07-http-entities.md)
