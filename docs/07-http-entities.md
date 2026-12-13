# HTTP Entities

This chapter covers **entities** — the data carried in the body of an HTTP message, and the mechanisms HTTP uses to identify, encode, and transfer that data.

> **Terminology:** Earlier HTTP specifications (RFC 2616) used the term *entity* to describe data and metadata carried in an HTTP message. Modern specifications (RFC 9110) replace this with more precise terms: a **representation** is the data and metadata reflecting the state of a resource, the **message body** carries that data over the wire, and **message content** is the body after any transfer codings are removed. This chapter retains the traditional term *entity* where appropriate.

## Overview

The earliest version of HTTP (HTTP/0.9) could only retrieve HTML documents. It had no response headers and no way to tell the recipient what kind of data was being sent. As the Web grew to include images, audio, video, and application data, HTTP needed to solve two problems:

1. **Identifying** — How does the recipient know whether the body is an HTML page, a JPEG image, or a JSON file?
2. **Encoding** — How can the body be compressed or packaged for efficient and reliable delivery?

For **identification**, HTTP borrowed directly from **MIME** (Multipurpose Internet Mail Extensions), a standard originally developed so that e-mail could carry more than plain text. HTTP adopted MIME's media type system (the `type/subtype` naming scheme) and the `Content-Type` header, which labels every piece of content with its media type.

For **encoding**, HTTP was inspired by MIME's approach but designed its own mechanisms better suited to the Web. MIME uses `Content-Transfer-Encoding` (e.g., base64) to squeeze binary data through e-mail's 7-bit ASCII channels. HTTP does not need that — it runs over TCP, which handles binary data natively. Instead, HTTP defined two encoding layers of its own: `Content-Encoding` for compressing the content end-to-end, and `Transfer-Encoding` for packaging the message hop-by-hop. Both are covered later in this chapter.

Although HTTP borrows concepts from MIME, HTTP messages are **not** required to be MIME-compliant — for example, HTTP does not use the `MIME-Version` header that MIME requires.

## Media Types

When a server sends a response body — say, a web page or an image — the recipient needs to know what kind of data it is. This is where **media types** come in. A media type (also called a MIME type) is a standardized label that describes the content. It consists of a **type** (the broad category) and a **subtype** (the specific format), optionally followed by parameters:

```text
<type>/<subtype> [; parameter1 ; parameter2 … ; parameterN ]
```

For example:

| **Media Type** | **Meaning** |
| --- | --- |
| `text/html` | An HTML document |
| `text/html; charset=UTF-8` | An HTML document encoded in UTF-8 |
| `image/png` | A PNG image |
| `application/json` | JSON data |
| `audio/mpeg` | An MP3 audio file |
| `video/mp4` | An MP4 video file |

Media types appear in two key headers:

- **`Content-Type`** — tells the recipient what type of data the body contains. The sender should include it whenever the media type is known. It may also appear in responses without a body (such as responses to `HEAD` requests) to describe what the body *would* contain.

- **`Accept`** — sent by the client to tell the server which media types the client prefers or is willing to accept. The server uses this to choose the best representation of the resource. This is part of the [content negotiation](08-http-content-negotiation.md) process.

Here, the server is sending an HTML page (`Content-Type`), and the client had indicated it would accept either HTML or JSON (`Accept`):

```http
Content-Type: text/html; charset=UTF-8
Accept: text/html, application/json
```

> Reference: [RFC 9110, Section 8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.3).

### Filename Extensions and MIME Sniffing

So `Content-Type` is how HTTP identifies content — but what happens when things go wrong?

A **filename extension** (such as `.html`, `.png`, or `.zip`) is a suffix appended to a filename that hints at the file's content type. However, there is no guaranteed standard mapping between extensions and media types, and not all operating systems treat extensions as meaningful. A server might serve a `.csv` file as `text/plain` instead of `text/csv`, or fail to recognize an uncommon extension like `.svgz` altogether — sending neither the correct `Content-Type` nor the required `Content-Encoding`.

Browsers rely on the **`Content-Type` header** — not the filename extension — to decide how to process a response. But when `Content-Type` is missing or appears incorrect, some browsers fall back to **MIME sniffing**: inspecting the raw bytes of the response to guess the actual content type. Techniques include:

- Looking for **magic numbers** — known byte sequences at the start of a file. For example, PNG files always begin with `89 50 4E 47` and GIF files begin with `47 49 46 38 39`.
- Searching for characteristic byte patterns or substrings.
- Using statistical heuristics.

#### Security Risk

MIME sniffing is helpful, but it opens a door for attackers. Here is how:

1. An attacker uploads a file named `photo.jpg` to a website.
2. The file is not actually an image — it contains HTML and JavaScript.
3. The server stores and serves the file with `Content-Type: image/jpeg` (based on the extension).
4. A browser that sniffs the content detects HTML, **overrides** the declared type, and renders the file as a web page.
5. The embedded JavaScript executes in the context of the site — a **Cross-Site Scripting (XSS)** attack.

To prevent this, servers can send the `X-Content-Type-Options: nosniff` response header, which instructs browsers to always trust the declared `Content-Type` and never override it by sniffing. This header should be used together with correctly configured `Content-Type` values.



## Content Encoding vs. Transfer Encoding

When you download a web page, the data may be encoded in two completely different ways at the same time — one to **shrink the content** and another to **package the message for delivery**. HTTP/1.1 treats these as separate layers, each with its own header and its own rules.

The following diagram shows the full picture before we dive into the details:

<img src="../pics/encoding.png" alt="Content encoding and transfer encoding" width="650">

On the left, the **sender** compresses the original HTML with gzip (content encoding), then splits it into numbered chunks for delivery (transfer encoding). On the right, the **recipient** reassembles the chunks and decompresses the data to recover the original HTML.

### Content Encoding (End-to-End)

A **content encoding** compresses or transforms the content itself. It stays in place for the entire journey from sender to final recipient — this is why it is called **end-to-end**. No matter how many intermediaries (proxies, gateways) sit between the server and the browser, the content encoding typically remains unchanged.

The server declares what encoding it used with the `Content-Encoding` header. The client tells the server which encodings it can handle using the `Accept-Encoding` request header:

```http
Accept-Encoding: gzip, deflate, br
Content-Encoding: gzip
```

In this example, the client says "I understand gzip, deflate, and Brotli." The server chose gzip and labeled the response accordingly.

Compression can significantly reduce transfer sizes — often by 60–80% or more for text-based resources like HTML, CSS, and JavaScript. Whether compression is applied depends on client preferences, server configuration, and the nature of the content (compressing an already-compressed JPEG, for example, provides little benefit).

Common content coding values include:

| **Encoding** | **Description** |
| --- | --- |
| `gzip` | GZIP compressed data format (the most widely supported) |
| `deflate` | DEFLATE-compressed data wrapped in the zlib format |
| `br` | Brotli compressed data format (often better compression than gzip) |
| `zstd` | Zstandard compressed data format (newer, very fast) |
| `compress` | UNIX compress data format (largely obsolete) |
| `identity` | No content encoding; reserved for content negotiation |

> **Note:** The `identity` token means "no encoding has been applied." When a client sends `Accept-Encoding: identity`, it is saying "I accept unencoded content." `identity` should not normally appear in `Content-Encoding`. If the client omits `Accept-Encoding` entirely, it means it has no preference — the server may send the content with or without encoding.

Intermediaries (proxies, gateways) generally leave the content encoding untouched, but they *are* allowed to compress or recompress content when permitted — for example, a proxy may apply Brotli compression to an uncompressed response before delivering it to the browser. The `Cache-Control: no-transform` directive forbids such transformations.

> Reference: [RFC 9110, Section 8.4](https://www.rfc-editor.org/rfc/rfc9110#section-8.4).

### Transfer Encoding (Hop-by-Hop)

A **transfer encoding** packages the message for safe transport between two adjacent participants — for example, between a server and a proxy, or between a proxy and the browser. This is called **hop-by-hop** because it only applies to one link in the chain. Each link can use a different transfer encoding, and the encoding is stripped off at the receiving end of each hop before the message is forwarded.

Common transfer coding values include:

| **Encoding** | **Description** |
| --- | --- |
| `chunked` | Body is split into pieces, each prefixed with its size |
| `gzip` | GZIP compressed data format |
| `deflate` | DEFLATE-compressed data wrapped in the zlib format |
| `compress` | UNIX compress data format |

The most important transfer encoding is `chunked`, which lets the server send a response in pieces when it doesn't know the total size in advance (covered in detail later in this chapter).

When `chunked` is combined with other transfer codings, `chunked` must be the **final** coding. This is because chunking is what gives the recipient the ability to find the boundaries of each piece — if another encoding were applied after chunking, those boundaries would be lost.

```http
Transfer-Encoding: chunked
Transfer-Encoding: gzip, chunked
```

In the second example, the body is first compressed with gzip and then split into chunks. The recipient removes them in reverse: reassemble the chunks first, then decompress.

> Reference: [RFC 9112, Section 7](https://www.rfc-editor.org/rfc/rfc9112#section-7).

### Why Does gzip Appear in Both Tables?

You may have noticed that `gzip` (and `deflate`) appear in both the content encoding table and the transfer encoding table above. This can be confusing — it is the same compression algorithm, but applied at a **different layer**:

| | **Content-Encoding: gzip** | **Transfer-Encoding: gzip** |
| --- | --- | --- |
| What is compressed | The content (e.g., HTML, JSON) | The entire message on this hop |
| Who decompresses | The final recipient (the browser) | The next participant (a proxy or the browser) |
| Stays compressed through proxies? | Yes (end-to-end) | No (removed at each hop) |

What if both are present at the same time?

```http
Content-Encoding: gzip
Transfer-Encoding: gzip, chunked
```

This means the content is gzip-compressed **twice** — once as a content encoding and once as a transfer encoding — before being chunked. The recipient would dechunk, decompress the transfer gzip, and then decompress the content gzip. This is technically valid but **wasteful in practice**: compressing already-compressed data provides negligible size reduction while costing extra CPU on both sides.

The realistic and common combination is:

```http
Content-Encoding: gzip
Transfer-Encoding: chunked
```

Here, gzip handles the **shrinking** (content encoding) and chunked handles the **packaging** (transfer encoding). No double compression — each layer does a different job.

### Comparison

| **Feature** | **Content Encoding** | **Transfer Encoding** |
| --- | --- | --- |
| What it encodes | The content itself | The message carrying the content |
| Scope | End-to-end (sender → final recipient) | Hop-by-hop (one link at a time) |
| Header | `Content-Encoding` | `Transfer-Encoding` |
| Negotiation | `Accept-Encoding` | `TE` |
| Primary purpose | Compressing or transforming the content | Framing the message for transport (e.g., chunking) |
| HTTP/1.1 | Supported | Supported |
| HTTP/2 and HTTP/3 | Supported | Not supported |

> **Note:** Transfer encoding is specific to HTTP/1.1. HTTP/2 and HTTP/3 do not use transfer encodings — they have their own built-in framing mechanisms for delimiting message content. Content encoding, however, is used across all HTTP versions.


## Chunked Transfer Encoding

As introduced in [HTTP Connections](03-http-connections.md#complications-of-persistent-connections), HTTP/1.1 uses `Content-Length` or chunked transfer encoding to delimit messages on a persistent connection. `Content-Length` works well when the server knows the body size in advance — for example, serving a static file from disk. But many responses are **generated dynamically**: a search results page, a live data feed, or the output of a server-side script. In these cases the server does not know the total size until all the data has been produced.

The server could wait, buffer the entire response in memory, and then send it with a `Content-Length` header. But this has two costs:

- **Wasted memory** — the server must hold the complete response before sending a single byte.
- **Added latency** — the client waits with nothing to display while the server finishes generating.

Chunked transfer encoding solves both problems. Instead of sending the body all at once, the server breaks it into **chunks** and sends each one as soon as it is ready. Each chunk is prefixed with its own size (in hexadecimal), so the recipient knows exactly how many bytes to read. A **zero-length chunk** signals "that was the last piece."

### Wire Format

In the format below, `\r\n` represents the CRLF (carriage return + line feed) that terminates each line on the wire:

```text
<chunk-size-in-hex>\r\n
<chunk-data>\r\n
...more chunks...
0\r\n
\r\n
```

Optionally, **trailer fields** — headers the sender could not compute until the body was fully generated (such as a content digest) — may appear between the zero-length chunk and the final empty line:

```text
0\r\n
<trailer-field>\r\n
\r\n
```

> **Note:** Chunked encoding is an HTTP-layer concept, not a TCP-layer concept. The chunks add framing to the HTTP body (each prefixed with its size), but they do not force data into separate TCP segments. If the entire chunked response fits within a single TCP segment (~1,460 bytes on Ethernet), it will all be sent in one packet. You would see multiple TCP segments only when the response body is large enough to exceed the TCP maximum segment size.

### Constraints

- **`Content-Length` and `Transfer-Encoding` must not both appear** in the same HTTP/1.1 message. If a recipient sees both, it cannot tell which one defines the true message boundary. Attackers can exploit this ambiguity (a technique known as **HTTP request smuggling**) to inject malicious requests.

- **`chunked` must be the final transfer coding** when combined with others, as described in the [transfer encoding section above](#transfer-encoding-hop-by-hop).

- **HTTP/2 and HTTP/3** have their own framing and [do not use chunked encoding](#comparison).

### Example

To see the difference chunking makes, consider a server that runs a script returning a file's size and last-modified date. The script produces output incrementally, so the total response size is unknown when sending begins.

**Without chunking** — the server buffers everything, then sends it with `Content-Length`:

```http
HTTP/1.1 200 OK
Date: Mon, 22 Mar 2004 11:15:03 GMT
Content-Type: text/html
Content-Length: 129

<html><body><p>The file you requested is 3,400 bytes long and was last modified: Sat, 20 Mar 2004 21:12:00 GMT.</p></body></html>
```

**With chunking** — the server sends pieces as soon as they are ready:

```http
HTTP/1.1 200 OK
Date: Mon, 22 Mar 2004 11:15:03 GMT
Content-Type: text/html
Transfer-Encoding: chunked
Trailer: Content-Digest

29
<html><body><p>The file you requested is 
5
3,400
23
 bytes long and was last modified: 
1d
Sat, 20 Mar 2004 21:12:00 GMT
13
.</p></body></html>
0
Content-Digest: sha-256=:WQRZxbXMad8nC65mmVgXwtdaMsy901lA8/9SnxMiDJo=:

```

Walking through the chunked version:

- **No `Content-Length`** — the server didn't know the total size when it started sending.
- **Five chunks** are sent as the script produces output. Each is preceded by its size in hexadecimal: `29` = 41 bytes, `5` = 5 bytes, `23` = 35 bytes, `1d` = 29 bytes, `13` = 19 bytes. The five chunks total **129 bytes** — identical to the `Content-Length` in the buffered version.
- **`0`** marks the final, zero-length chunk — "no more data."
- **`Content-Digest`** appears as a **trailer** after the body. The server could not include it in the initial headers because the digest is computed from the complete body content. The `Trailer: Content-Digest` header at the top gives the recipient advance notice to look for it. `Content-Digest` (RFC 9530) is one of the headers explicitly permitted in trailers.

### Chunking and Compression

Chunked transfer encoding splits data into pieces — it does **not** compress anything. If the server also wants to compress the content, it uses content encoding (e.g., `Content-Encoding: gzip`) *before* chunking. The recipient reassembles the chunks first and then decompresses — the same reverse order described in the [encoding section above](#how-they-work-together).



## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, Section 6.4](https://www.rfc-editor.org/rfc/rfc9110#section-6.4) | Message content |
| [RFC 9110, Section 6.5](https://www.rfc-editor.org/rfc/rfc9110#section-6.5) | Trailer fields |
| [RFC 9110, Section 8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.3) | Content-Type and media types |
| [RFC 9110, Section 8.4](https://www.rfc-editor.org/rfc/rfc9110#section-8.4) | Content-Encoding |
| [RFC 9110, Section 12.5.3](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.3) | Accept-Encoding |
| [RFC 9112, Section 6](https://www.rfc-editor.org/rfc/rfc9112#section-6) | Message body and length |
| [RFC 9112, Section 7](https://www.rfc-editor.org/rfc/rfc9112#section-7) | Transfer codings |
| [RFC 9530](https://www.rfc-editor.org/rfc/rfc9530) | Digest Fields |
| [IANA HTTP Parameters](https://www.iana.org/assignments/http-parameters/http-parameters.xhtml) | Content and transfer coding registries |

---

[← Previous: HTTP Status Codes](06-http-status-codes.md) | [Next: HTTP Content Negotiation →](08-http-content-negotiation.md)
