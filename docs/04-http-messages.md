# HTTP Messages

The [previous chapter](03-http-connections.md) covered how HTTP connections are established and managed. This chapter describes the structure of the messages that travel over those connections.

## Overview

All HTTP communication consists of **messages**, of which there are exactly two types:

- **Request messages** — sent by the client to ask the server for a resource or to perform an action.
- **Response messages** — sent by the server to communicate the result of a request.

> **Note:** The message format described in this chapter applies to HTTP/1.x, which uses a textual syntax for the start line and header fields. The message body may contain text or binary data. HTTP/2 and HTTP/3 preserve the same core HTTP semantics — methods, status codes, and header fields — but use binary framing and different field representations.

## Generic Message Format

Both request and response messages follow a common structure called the **generic message format**:

```text
<start-line>
<zero or more header fields>
<empty-line>
[<message-body>]
```

Each part serves a specific purpose:

- **Start line** — identifies the message type. In a request, it specifies the action and target resource. In a response, it reports the result.

- **Header fields** — zero or more name-value pairs that provide metadata about the message, the request, or the body content. Each header field follows the format `Header-Name: value`. Field names may repeat when defined rules allow it.

- **Empty line** — a blank line (containing only a carriage return and line feed, known as CRLF) that separates the headers from the body. This line is always required, even if there is no body.

- **Message body** — optional data carried by the message. In a response, this typically contains a representation of the requested resource (an HTML page, image, JSON data, etc.). In a request, it may contain data submitted by the client (such as form data in a `POST` request). Some responses cannot contain a message body, including responses to `HEAD` requests, `1xx` informational responses, `204 No Content`, and `304 Not Modified`.

> **Note:** When **chunked transfer encoding** is used in HTTP/1.1, an optional **trailer section** may appear after the final zero-length chunk. Trailer fields use the same syntax as header fields and can carry additional metadata generated during content transmission. See [HTTP Entities](07-http-entities.md) for details.

## Request Message Format

A request message asks the server to perform an action. Requests can be triggered by a user action (such as clicking a hyperlink) or generated automatically by the browser (such as fetching images referenced in an HTML page).

The request message format is:

```text
<request-line>
<headers>
<empty-line>
[<message-body>]
```

<img src="../pics/http-request-message-format.png" alt="HTTP Request Message Format" width="650">

### Request Line

The first line of a request message is the **request line**. It contains three elements:

```text
<method> <request-target> <HTTP-version>
```

**Example:**

```http
GET /index.html HTTP/1.1
```

Each element serves a distinct purpose:

- **Method** — the action the client wants the server to perform. Method names are case-sensitive, and standardized methods use uppercase letters. Common methods include `GET`, `HEAD`, and `POST`. Methods are covered in detail in [HTTP Methods](05-http-methods.md).

- **Request target** — identifies the resource the request applies to. HTTP/1.1 defines four request-target forms:

    | Form | Example | Usage |
    |------|---------|-------|
    | Origin-form | `/index.html?q=1` | Normal requests to origin servers |
    | Absolute-form | `http://example.com/index.html` | Requests to forward proxies |
    | Authority-form | `example.com:443` | `CONNECT` requests |
    | Asterisk-form | `*` | Server-wide `OPTIONS` requests |

    The most common is the **origin-form**, which contains only the path and query portion of the [URL](01-world-wide-web.md#uniform-resource-identifiers-uris). For example, if the user enters `http://www.example.com:8080/docs/page.html`, the request target contains only `/docs/page.html`, while the host information goes in the `Host` header:

    ```http
    GET /docs/page.html HTTP/1.1
    Host: www.example.com:8080
    ```

    The **absolute-form** is used in requests to a [forward proxy](09-http-intermediaries.md#forward-proxy), so the proxy knows which server to contact:

    ```http
    GET http://www.example.com:8080/docs/page.html HTTP/1.1
    ```

- **HTTP version** — indicates the protocol version used for the message (e.g., `HTTP/1.1`). This tells the server how to interpret the request and what features it can use in its response.

### Headers

After the request line, the client includes headers that provide additional details about the request. Headers are organized into three categories:

- **General headers** — apply to the message as a whole (not specific to requests or responses), such as `Date` and `Connection`.

- **Request headers** — specific to request messages, providing information about the client or the request itself, such as `Accept`, `User-Agent`, and `Host`.

- **Entity headers** — provide information about the representation or message content, including its media type, encoding, and length. Examples include `Content-Type` and `Content-Length`. Some of these headers may also appear in messages without a body (for example, a response to a `HEAD` request includes `Content-Length` to indicate how large the body would be in a corresponding `GET` response).

> **Note:** The classification of headers into general, request, response, and entity headers originates from earlier HTTP specifications (RFC 1945 and RFC 2616). Modern HTTP specifications (RFC 9110) use more precise terminology — such as representation metadata, content-related fields, and framing fields — but this traditional classification is retained here for educational purposes.

These are covered in detail in [HTTP General Headers](16-http-general-headers.md), [HTTP Request Headers](17-http-request-headers.md), and [HTTP Entity Headers](19-http-entity-headers.md).

## Response Message Format

For each request, the server normally sends a **final response** indicating the result and may optionally send one or more **informational responses** (`1xx`) before the final response. The response may also carry the requested representation in the message body.

The response message format is:

```text
<status-line>
<headers>
<empty-line>
[<message-body>]
```

<img src="../pics/http-response-message-format.png" alt="HTTP Response Message Format" width="650">

### Status Line

The first line of a response message is the **status line**. It contains two required elements and an optional reason phrase:

```text
<HTTP-version> <status-code> [<reason-phrase>]
```

**Example:**

```http
HTTP/1.1 200 OK
```

Each element serves a distinct purpose:

- **HTTP version** — the protocol version the server used for the response (e.g., `HTTP/1.1`).

- **Status code** — a three-digit number indicating the result of the request. It is intended for the client software to process programmatically. For example, `200` means success, `404` means the resource was not found.

- **Reason phrase** — an optional human-readable description of the status code, such as "OK" or "Not Found". Clients rely on the numeric status code rather than the reason phrase. HTTP/2 and HTTP/3 do not carry reason phrases.

Status codes are covered in detail in [HTTP Status Codes](06-http-status-codes.md).

### Headers

The server includes headers that provide additional information about the response:

- **General headers** — apply to the message as a whole, the same as in request messages.

- **Response headers** — specific to response messages, providing additional information about the server or the result, such as `Server` and `WWW-Authenticate`.

- **Entity headers** — provide information about the representation or message content, if any. Entity headers appear more often in responses than in requests, because responses more frequently carry a representation.

These are covered in detail in [HTTP General Headers](16-http-general-headers.md), [HTTP Response Headers](18-http-response-headers.md), and [HTTP Entity Headers](19-http-entity-headers.md).

## Request and Response Example

The following shows a simple HTTP/1.1 exchange — a client requesting a Web page and the server's response:

**Request:**

```http
GET /index.html HTTP/1.1
Host: www.example.com
Accept: text/html
```

**Response:**

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 88

<html>
  <head><title>Example</title></head>
  <body><p>Hello, World!</p></body>
</html>
```

In this exchange:
1. The client sends a `GET` request for `/index.html` on `www.example.com`.
2. The server responds with status `200 OK`, indicating success.
3. The response headers describe the body: it is HTML (`Content-Type: text/html`) and 88 bytes long (`Content-Length: 88`). Note that `Content-Length` measures the body in bytes (octets), not characters, and excludes the start line, headers, and separating empty line.
4. The body contains the HTML document, separated from the headers by an empty line.

---

[← Previous: HTTP Connections](03-http-connections.md) | [Next: HTTP Methods →](05-http-methods.md)
