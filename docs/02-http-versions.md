# HTTP Versions

As introduced in the [previous chapter](01-world-wide-web.md), HTTP is the application-layer protocol that powers the Web. It has evolved through several major versions, each addressing limitations of its predecessor.

| **Year** | **Version** | **Specification** | **Major Advancement** |
| --- | --- | --- | --- |
| 1991 | HTTP/0.9 | W3C documentation | Simple hypertext retrieval |
| 1996 | HTTP/1.0 | RFC 1945 | Headers, status codes, media types |
| 1997 | HTTP/1.1 | RFC 2068 | Persistent connections, virtual hosting |
| 2015 | HTTP/2 | RFC 7540 | Binary framing, multiplexing |
| 2022 | HTTP/3 | RFC 9114 | QUIC transport, independent streams |

## HTTP/0.9

HTTP/0.9 was designed to be as simple as possible so that early Web implementations would be easy to build. The entire protocol works in three steps: a browser opens a TCP connection to a Web server, sends a single `GET` request for a resource, and receives the file back as a stream of text before the connection is closed. The specification is only a couple of pages long.

<img src="../pics/http-0.9.png" alt="segment" width="500">

While functional, HTTP/0.9 was extremely limited. It was designed to transfer HTML documents and provided no mechanism for identifying other media types. It had no headers, no status codes, and no metadata of any kind, so there was no way for the client and server to exchange information about the request or response beyond the raw document itself. HTTP/0.9 never had a dedicated RFC, though it was subsequently documented in RFC 1945. The name "HTTP/0.9" was assigned retroactively.

## HTTP/1.0

The basic functionality of HTTP/0.9 formed the foundation for a rapid evolution of the protocol in the early 1990s. As the Web grew, many new ideas and features were incorporated into HTTP, culminating in the publication of the HTTP/1.0 specification as RFC 1945 in May 1996, which documented practices already in widespread use.

> **Note:** RFC 1945 was published as an Informational RFC, not a Standards Track RFC. It documented existing HTTP/1.0 practices rather than defining a formal standard.

HTTP/1.0 transformed HTTP from a trivial request/response mechanism into a true messaging protocol. Key improvements included:

- Structured request and response messages with headers.
- HTTP version identifiers.
- Response status codes, such as `200 OK` and `404 Not Found`.
- Additional request methods, including `HEAD` and `POST`.
- Support for multiple media types through MIME-inspired headers, borrowing concepts from the **Multipurpose Internet Mail Extensions** (MIME) standard used in e-mail[^1].
- Backward compatibility with HTTP/0.9 servers and clients.

HTTP/1.0 was widely deployed during the mid-1990s as Web traffic surged. By default, HTTP/1.0 used a separate TCP connection for each request-response exchange. Although some implementations supported persistent connections through the `Keep-Alive` extension, connection reuse was not standardized as the default behavior.

<img src="../pics/http-1.0.png" alt="segment" width="750">

When Web pages evolved from plain text into media-rich documents with dozens of embedded images, this one-connection-per-request model created significant overhead. Each connection required a full TCP handshake, consuming server resources and network bandwidth. These performance problems motivated the development of the next version.

## HTTP/1.1

As users joked about the "World Wide Wait," the IETF (Internet Engineering Task Force) continued to improve HTTP. HTTP/1.1 was first published in January 1997 as RFC 2068 and later revised as RFC 2616 in June 1999. The specification was updated again by RFCs 7230–7235 in 2014, and most recently by RFC 9110 (HTTP Semantics) and RFC 9112 (HTTP/1.1) in 2022.

HTTP/1.1 retains backward compatibility with both HTTP/1.0 and HTTP/0.9. It introduces several key improvements:

- **Virtual Hosting:** HTTP/1.1 makes the `Host` request header mandatory, allowing a Web server to distinguish requests for different domain names hosted on the same IP address. This enables name-based virtual hosting and reduces the need for separate IP addresses for individual websites.

- **Persistent Connections:** HTTP/1.1 uses persistent TCP connections by default, allowing multiple request-response exchanges over a single connection. This reduces connection establishment overhead and improves performance compared with HTTP/1.0.

- **Request Pipelining:** HTTP/1.1 allows a client to send multiple requests over a persistent connection without waiting for each preceding response. However, the server must return responses in request order, which can lead to **head-of-line blocking** — a situation where a slow response holds up all responses queued behind it. In practice, pipelining was never widely enabled in browsers because of this limitation.

- **Chunked Transfer Encoding:** HTTP/1.1 allows a server to transmit a message body in chunks without knowing its total size in advance. This is particularly useful for dynamically generated and streaming content.

- **Partial Resource Selection:** A client can request only part of a resource (a byte range) rather than the entire document, which reduces server load and saves transfer bandwidth.

- **Better Caching and Proxying Support:** HTTP/1.1 includes many provisions to make caching and proxying more efficient and effective than they were in HTTP/1.0, improving performance by providing clients with faster replies while reducing the load on servers.

- **Content Negotiation:** HTTP/1.1 standardizes and extends content negotiation mechanisms, allowing clients and servers to select the most appropriate representation of a resource based on factors such as media type, language, and encoding.

- **Improved Authentication:** HTTP/1.1 expands HTTP authentication capabilities, including support for proxy authentication. Confidentiality and transport-level security are provided separately through TLS (Transport Layer Security), commonly known as HTTPS.

## HTTP/2

HTTP/2 is a major revision of HTTP, derived from the experimental **SPDY** (pronounced "speedy") protocol originally developed by Google. It was first published as RFC 7540 in May 2015, later superseded by RFC 9113 in June 2022. HTTP/2 preserves the familiar HTTP semantics — methods, status codes, header fields, and URIs — while introducing a **binary framing layer** that changes how HTTP messages are encoded and transported between clients and servers.

Key improvements in HTTP/2 include:

- **Binary Framing:** HTTP/2 encodes HTTP messages into binary frames, each associated with a stream or the connection itself. Frames belonging to different streams can be interleaved over a single TCP connection, enabling concurrent request-response exchanges.

- **Multiplexing:** Multiple requests and responses can be in progress simultaneously over a single TCP connection. This eliminates the response-ordering constraint of HTTP/1.1 pipelining, addressing application-layer head-of-line blocking. However, TCP-level head-of-line blocking remains possible.

- **Header Compression:** HTTP/2 uses the HPACK algorithm to compress headers, reducing overhead for repeated requests to the same server.

- **Server Push:** HTTP/2 allows servers to proactively send resources that a client has not yet requested. Although part of the protocol specification, this feature saw limited practical adoption and is no longer supported by some major browsers.

- **Stream Prioritization:** HTTP/2 supports priority signaling to help servers determine how to schedule responses. The original prioritization mechanism was later deprecated in favor of newer mechanisms such as the extensible prioritization scheme defined in RFC 9218.

> **Note:** Under HTTP/1.1, Web developers worked around the one-request-at-a-time limitation by **bundling** multiple files into fewer, larger files and using techniques like CSS sprites. HTTP/2's multiplexing makes many of these workarounds unnecessary.

Because HTTP/2 still runs over a single TCP connection, head-of-line blocking can occur at the TCP layer — if a single TCP packet is lost, all streams sharing that connection must wait for retransmission. This TCP-level limitation motivated the development of HTTP/3.

HTTP/2 replaces HTTP/1.1's chunked transfer encoding with its own framing mechanism for data streaming.

## HTTP/3

HTTP/3, published as RFC 9114 in June 2022, addresses the TCP-level head-of-line blocking problem in HTTP/2 by replacing TCP with **QUIC** — a transport protocol built on UDP (defined in RFC 9000).

Because QUIC provides independent, ordered delivery within each stream, the loss of data belonging to one stream does not prevent other streams with available data from making progress. This eliminates the connection-wide transport-layer head-of-line blocking caused by TCP's ordered byte-stream delivery.

> **Note:** QUIC streams still share connection-level congestion control. However, unlike TCP, a lost packet only blocks the specific stream(s) whose data it carried, not the entire connection.

As with HTTP/2, the developer-facing interface remains unchanged — the same methods, status codes, and headers apply. The changes are entirely in the transport layer. Additional improvements include:

- **Header Compression:** HTTP/3 uses **QPACK** (RFC 9204) instead of HPACK, adapting header compression to QUIC's independent stream delivery while minimizing compression-related blocking.

- **Built-in Encryption:** QUIC integrates TLS 1.3 directly into the transport layer, providing encryption by default.

- **Faster Connection Establishment:** QUIC often requires fewer round trips than TCP + TLS to establish a connection.

- **Connection Migration:** QUIC uses connection identifiers that can allow an established connection to survive changes in the client's network address, such as switching from Wi-Fi to a cellular network.

## Protocol Comparison

| **Feature** | **HTTP/0.9** | **HTTP/1.0** | **HTTP/1.1** | **HTTP/2** | **HTTP/3** |
| --- | --- | --- | --- | --- | --- |
| Transport | TCP | TCP | TCP | TCP | QUIC (UDP) |
| Message format | Simple text | Text-based | Text-based | Binary frames | Binary frames |
| Headers | No | Yes | Yes | Yes | Yes |
| Status codes | No | Yes | Yes | Yes | Yes |
| Persistent connections | No | Optional extension | Yes | Yes | Yes |
| Pipelining | No | No | Yes | Replaced by multiplexing | Replaced by multiplexing |
| Multiplexing | No | No | No | Yes | Yes |
| Ordered responses required | N/A | N/A | Yes | No | No |
| Header compression | No | No | No | HPACK | QPACK |
| Chunked transfer encoding | No | No | Yes | No (binary framing) | No (binary framing) |
| TCP-level HOL blocking | Applicable | Applicable | Applicable | Applicable | Eliminated |
| Integrated TLS | No | No | No | No | TLS 1.3 |
| Connection migration | No | No | No | No | Yes |

## Authoritative Specifications

| **RFC** | **Description** |
| --- | --- |
| RFC 1945 | HTTP/1.0 (Informational) |
| RFC 9110 | HTTP Semantics |
| RFC 9111 | HTTP Caching |
| RFC 9112 | HTTP/1.1 |
| RFC 9113 | HTTP/2 |
| RFC 9114 | HTTP/3 |
| RFC 9000 | QUIC Transport |
| RFC 9204 | QPACK Header Compression |
| RFC 9218 | HTTP Prioritization |

[^1]: Unlike e-mails, HTTP messages are not designed to be read by humans. They are read and interpreted by the HTTP server and HTTP client (browser).

---

[← Previous: World Wide Web (WWW)](01-world-wide-web.md) | [Next: HTTP Connections →](03-http-connections.md)
