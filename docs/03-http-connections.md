# HTTP Connections

The [previous chapter](02-http-versions.md) introduced persistent connections and pipelining as key HTTP/1.1 improvements. This chapter examines HTTP connection models in more detail — how connections are established, managed, and terminated — and briefly covers the connection models introduced in HTTP/2 and HTTP/3.

> For a full comparison of all versions, see the [protocol comparison table](02-http-versions.md#protocol-comparison) in the HTTP Versions chapter.

## Connection Establishment

The server listens for incoming connections on a designated port. The default port for HTTP is **port 80**. How the connection is established and managed depends on the HTTP version:

- **HTTP/0.9**: the client opens a TCP connection; non-persistent; closed after the response.
- **HTTP/1.0**: the client opens a TCP connection; non-persistent by default; some implementations support `Connection: keep-alive`.
- **HTTP/1.1**: the client opens a TCP connection; persistent by default; either endpoint can send `Connection: close` to end the session.
- **HTTP/2**: the client opens a TCP connection; persistent and multiplexed using binary frames.
- **HTTP/3**: the client opens a QUIC connection (over UDP) instead of TCP; persistent and multiplexed.

## Non-Persistent Connections

In HTTP/0.9 and HTTP/1.0, the default connection model is **non-persistent**: a TCP connection is opened, a single request-response exchange takes place, and the connection is closed.

The advantage of this model is its simplicity. The problem is that it becomes inefficient when a client needs to fetch many resources from the same server. A typical Web page includes not just an HTML file but also images, stylesheets, and scripts — each requiring its own TCP connection. Every new connection requires a TCP three-way handshake (a short exchange of packets that establishes the connection), introducing additional network latency, control packets, and connection-management overhead.

<img src="../pics/connection-non-persistent.png" alt="segment" width="600">

To illustrate: imagine calling someone to ask a series of questions, but after each answer the other person hangs up and you have to dial again. That is essentially what happens with non-persistent connections.

> **Note:** Non-persistent connections were not a design flaw — they were appropriate for the early Web, when most pages were plain text contained in a single file. It was only as pages evolved into media-rich documents with dozens of embedded resources that the overhead became a significant concern.

## Persistent Connections

HTTP/1.1 addresses this overhead by using **persistent connections** by default. Instead of closing the TCP connection after each response, the connection is kept open so that subsequent requests and responses can be exchanged without establishing a new connection. Either the client or the server may close the connection — for example, when it is no longer needed, an idle timeout expires, or resource limits are reached.

<img src="../pics/connection-persistent.png" alt="segment" width="600">

> **Note:** Some HTTP/1.0 implementations supported persistent connections through the non-standard `Connection: keep-alive` header. HTTP/1.1 made persistent connections the default behavior, removing the need for this extension.

The benefits of persistent connections include:

- **Faster page loads** — avoids repeated connection-establishment latency.
- **Reduced server overhead** — reduces repeated connection creation and teardown.
- **Reduced network overhead** — eliminates unnecessary TCP handshakes and connection teardown packets.

### Pipelining

Persistent connections also enable **pipelining**: a client can send multiple requests in rapid succession without waiting for each response. For example, if a client needs files A, B, and C, it can send all three requests back-to-back on the same connection. The server may process eligible requests concurrently, but it must send the corresponding responses in the same order in which the requests were received.

| **Model** | **Description** |
| --- | --- |
| Sequential requests | One persistent connection; each request waits for the previous response before being sent |
| Pipelining | Multiple outstanding requests on one connection, but responses must remain ordered |

<img src="../pics/pipelining.png" alt="segment" width="700">

The problem with this ordering rule is **head-of-line blocking**: if Response A is slow (for example, a large file or a slow database query), Responses B and C must wait behind it — even if they are already ready to send. The slow response at the "head of the line" holds up everything behind it. Because of this limitation, pipelining was never widely enabled in browsers; most chose to open multiple parallel TCP connections instead. Opening too many connections, however, can monopolize server resources and degrade performance — particularly on mobile devices.

### Complications of Persistent Connections

Persistent connections introduce a data-boundary challenge. With non-persistent connections, the client knows the response is complete when the TCP connection closes. With persistent connections, however, the server sends multiple responses over the same connection, and the client must determine where one response ends and the next begins.

Since TCP delivers data as an unstructured byte stream, HTTP must provide its own mechanisms for indicating message boundaries. HTTP/1.1 provides two primary mechanisms for delimiting message bodies while keeping the connection open:

- The `Content-Length` header specifies the exact size of the message body in bytes.

- Chunked transfer encoding (via the `Transfer-Encoding: chunked` header) allows the server to send the body in pieces, terminated by a zero-length chunk, when the total size is not known in advance. This is covered in more detail in [Chunked Transfer Encoding](07-http-entities.md#chunked-transfer-encoding).

Additional rules apply in special cases — for example, responses to `HEAD` requests and responses with status codes such as `1xx`, `204`, and `304` are defined to have no message body regardless of headers. The complete message-body-length determination rules are specified in RFC 9112 Section 6.3.

To reuse a persistent connection, the server must consume the entire request body and the client must consume the entire response body. Otherwise, remaining bytes could be incorrectly interpreted as part of the next HTTP message.

### Connection Termination

A persistent connection ends in one of two ways:

**Graceful termination:** Either the client or the server can signal its intention to close the connection using the `Connection: close` header. If the client includes this header in a request, the server sends the corresponding response and then initiates connection closure. The client must not send additional requests on that connection. If the server initiates termination, the client cannot assume that additional outstanding pipelined requests will be processed.

**Abrupt termination:** Either side may close the connection unexpectedly. A client might conclude that the server has become unresponsive if too much time passes without a reply. A server might shut down due to an administrator command or resource constraints. Servers generally avoid closing a connection in the middle of sending a response.

Both clients and servers must handle abrupt termination:

- **Servers** release resources associated with the closed connection. Any application-side operations already performed (such as database updates) may remain in effect — closing the connection does not automatically undo completed work.

- **Clients** must determine which requests received complete responses and which remain outstanding. **Idempotent** requests (such as `GET`, `HEAD`, `PUT`, and `DELETE`) can generally be retried on a new connection, while **non-idempotent** requests (such as `POST`) require additional safeguards to prevent duplicate operations. Clients may use exponential backoff to avoid repeatedly overwhelming an unavailable or overloaded server.

> **Note:** RFC 9112 recommends that clients recovering from a failed pipelined connection should not immediately pipeline requests on the replacement connection.

For more on which methods are idempotent and safe to retry, see [HTTP Methods](05-http-methods.md).

## HTTP/2 Connection Model

HTTP/2 fundamentally changes how concurrent HTTP exchanges are carried over a connection. Instead of pipelining (where responses must arrive in strict request order), HTTP/2 uses **multiplexing** — each request-response exchange is assigned its own **stream**, and frames from different streams can be **interleaved** on a single TCP connection.

<img src="../pics/multiplexing.png" alt="HTTP/2 multiplexing: frames from multiple streams interleaved on a single connection" width="600">

The diagram above shows three requests (A, B, C) sent on separate streams over one connection. Unlike pipelining, the server does not have to finish Response A before sending parts of B or C. Each response is split into binary frames (A1, A2, B1, B2, etc.), and the server sends whichever frames are ready — in this case: A1, B1, C1, A2, C2, B2. The client reassembles each response from its frames using the stream ID.

This eliminates HTTP/1.1's application-layer head-of-line blocking: a slow Response A no longer holds up Responses B and C. However, because HTTP/2 still runs over TCP, a lost TCP packet can temporarily block delivery of *all* streams on that connection. This TCP-level head-of-line blocking remains a limitation.

## HTTP/3 Connection Model

HTTP/3 addresses the TCP-level head-of-line blocking in HTTP/2 by replacing TCP with **QUIC** (over UDP). QUIC provides reliable, ordered delivery independently for each stream. Packet loss can stall affected streams without necessarily blocking unrelated streams, eliminating TCP-style head-of-line blocking across streams.

> **Note:** QUIC streams still share connection-level congestion control, so packet loss can indirectly affect the throughput of the entire connection.

As of 2026, HTTP/3 is enabled by default in all major browsers and is supported by over 95% of browsers in use worldwide:

| **Browser** | **Enabled by Default Since** |
| --- | --- |
| Google Chrome | Version 87 (November 2020) |
| Microsoft Edge | Version 87 (November 2020) |
| Mozilla Firefox | Version 88 (April 2021) |
| Apple Safari | Version 16 (September 2024) |

Approximately 40% of the top 10 million websites support HTTP/3.

---

[← Previous: HTTP Versions](02-http-versions.md) | [Next: HTTP Messages →](04-http-messages.md)
