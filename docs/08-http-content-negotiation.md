# HTTP Content Negotiation

The [previous chapter](07-http-entities.md) covered how HTTP identifies and encodes the data it carries. This chapter explains **content negotiation** — the process by which the client and server agree on which representation of a resource to send and how to encode it.

## Negotiation Strategies

HTTP provides multiple strategies for negotiating response content.

### Server-Driven (Proactive) Negotiation

The client includes **preference headers** in its request — such as `Accept`, `Accept-Language`, or `Accept-Encoding` — to tell the server what it can handle and what it prefers. The server examines these headers and selects the best-matching representation. It may also factor in other information, such as the `User-Agent` header or the client's network address.

This is the most common approach used on the Web today. It is efficient because only one round trip is needed, but the server is making a **best guess** — it only knows what the client stated in a handful of headers, which may not capture every preference.

The server is not obligated to honor the client's preferences. If no acceptable representation is available, it may return **406 (Not Acceptable)** or simply send whichever representation it has.

### Agent-Driven (Reactive) Negotiation

The client sends a request, and the server responds with information about available alternative representations. The initial response may include a representation together with links to alternatives, or it may use a status code such as **300 (Multiple Choices)** or **406 (Not Acceptable)**.

The client then selects its preferred representation and, if necessary, sends another request to retrieve it. This gives the client **full control** over the choice but requires an additional round trip.

### Other Negotiations

**Request content negotiation:** RFC 9110 also defines a form of negotiation in the opposite direction. The server includes an `Accept` header in a *response* to tell the client which media types it prefers for future requests — allowing the client to choose an appropriate representation when *sending* data.

**Transparent content negotiation:** A separate, experimental approach described in [RFC 2295](https://www.rfc-editor.org/rfc/rfc2295) (1998) allows an intermediary (such as a cache) to participate in representation selection on behalf of the server. It has not been widely adopted.

### Comparison

| **Strategy** | **How it works** | **Used today?** |
| --- | --- | --- |
| Server-driven (proactive) | Client sends `Accept-*` headers; server picks the best match | ✅ Universal — every browser request uses it |
| Agent-driven (reactive) | Server returns a list of alternatives; client picks one | ❌ Rare — browsers do not act on `300` responses automatically |
| Request content negotiation | Server sends `Accept` in a *response* to guide future requests | ⚠️ Niche — mainly seen in `406` responses and `Accept-Patch` discovery |
| Transparent negotiation | An intermediary (cache/proxy) selects the representation | ❌ Abandoned — the experimental RFC 2295 was never widely adopted |

Server-driven negotiation dominates in practice. Agent-driven negotiation never gained traction because there is no standard format for the list of alternatives, the extra round trip hurts performance, and no major browser implements automatic selection from a `300` response.

## Preference Headers

In server-driven negotiation, the client expresses its preferences using a family of `Accept` headers. Each header negotiates a different aspect of the response:

| **Header**        | **What It Negotiates**          | **Example** |
| ----------------- | ------------------------------- | --- |
| `Accept`          | Media type                      | `Accept: text/html, application/json` |
| `Accept-Encoding` | Content coding (typically compression) | `Accept-Encoding: gzip, br` |
| `Accept-Language` | Natural language                | `Accept-Language: en-US, fr;q=0.5` |
| `Accept-Charset`  | Character encoding (deprecated) | `Accept-Charset: utf-8` |

The client can include any combination of these headers. If a header is omitted, the server assumes the client has no preference for that dimension.

### Accept

The `Accept` header tells the server which **media types** the client is willing to receive. It is the primary mechanism for selecting among different representations of a resource.

```http
Accept: text/html, application/json
```

The client lists one or more media types in `type/subtype` format, separated by commas. The server compares this list against its available representations and responds with the best match, identified by the `Content-Type` header.

For example, the header above says: "I can handle HTML or JSON — send whichever you have." If the server has both, it picks the one it considers the best match.

The client can also use **wildcards** to express broader preferences: `text/*` matches any text type (HTML, CSS, plain text, etc.), and `*/*` matches any type at all.

If the `Accept` header is omitted, the server assumes the client will accept any media type.

> The client can also indicate **how strongly** it prefers one type over another using quality values. See the [Quality Values](#quality-values) section below for details.

### Accept-Encoding

The `Accept-Encoding` header tells the server which **compression algorithms** the client supports. Unlike the other `Accept` headers, this does not select a different representation — the content stays the same, but the server may compress it before sending to save bandwidth.

```http
Accept-Encoding: gzip, deflate, br
```

The header above says: "I can decompress gzip, deflate, and Brotli — feel free to compress the response with any of them." The server picks one and reports its choice in the `Content-Encoding` response header. For a deeper look at how compression works in HTTP, see [HTTP Entities](07-http-entities.md#content-encoding-end-to-end).

The special token `identity` means "no compression." It is useful when the client wants to be explicit:

| **Request header** | **Meaning** |
| --- | --- |
| *Header omitted* | The client has no preference — the server may compress or not |
| `Accept-Encoding: gzip, br` | gzip and Brotli are acceptable; uncompressed content is also fine |
| `Accept-Encoding: identity` | Only uncompressed content is requested |

If the server cannot satisfy the client's encoding preferences, it should send the response uncompressed.

### Accept-Language

The `Accept-Language` header tells the server which **human languages** the client prefers. Languages are identified by short tags — for example, `en` for English, `en-US` for American English, or `fr` for French.

```http
Accept-Language: en-US, en, fr
```

The header above says: "I prefer American English. Plain English is fine too. French is also acceptable." The server picks the best match from whatever translations it has and reports its choice in the `Content-Language` response header.

A broader tag like `en` can match more specific variants (`en-GB`, `en-AU`) when an exact match is unavailable.

If the `Accept-Language` header is omitted, the server assumes the client has no language preference.

> The client can rank these languages by preference using quality values. See the [Quality Values](#quality-values) section below for details.

### Accept-Charset

The `Accept-Charset` header tells the server which **character encodings** the client can handle — for example, UTF-8, ISO-8859-1, or Shift_JIS.

```http
Accept-Charset: utf-8, iso-8859-1;q=0.5
```

> **Deprecated.** `Accept-Charset` is deprecated in modern HTTP (RFC 9110). UTF-8 has become nearly universal, making charset negotiation unnecessary. Additionally, sending a detailed list of supported charsets wastes bandwidth and makes passive fingerprinting easier. Modern browsers do not send this header, and servers should not rely on it.

### How It Works in Practice

The following example shows a typical exchange. A browser requests a page and states its preferences:

<img src="../pics/negotiation.png" alt="segment" width="650">

The server reads these headers and determines:

- The client wants HTML.
- It supports gzip, deflate, and Brotli compression.
- It prefers US English (`en-US`) and will accept English in general (`en`) at a slightly lower preference.

The server selects the best match and labels the response accordingly.

The `Vary` header tells caches which request headers influenced the server's choice. In this example, `Vary: Accept, Accept-Encoding, Accept-Language` means: "I picked this response based on what the client said in those three headers. If a future request has different values for any of them, do not reuse this cached copy — ask me again." For more on `Vary`, see [HTTP Response Headers](18-http-response-headers.md).

## Quality Values

The previous sections showed clients listing options without saying which they prefer most. **Quality values** (q-values) solve that — they let the client rank each option on a scale from `0` to `1`.

A q-value is written as `;q=` followed by a number. The higher the number, the stronger the preference:

| **q-value** | **Meaning** |
| ----------- | ----------- |
| `1.0`       | "This is my top choice" (the default when no q-value is given) |
| `0.5`       | "This is acceptable, but not my first choice" |
| `0.0`       | "Please do **not** send this" |

Here is an example using `Accept-Language`:

```http
Accept-Language: en, es;q=0.7, fr;q=0.3, de;q=0
```

Reading it left to right: "I prefer English (q=1.0, the default). Spanish is good too (0.7). French if that is all you have (0.3). But please do not send German (0)."

Quality values work the same way in all `Accept` headers — `Accept`, `Accept-Encoding`, and `Accept-Language`.

> **Note:** The name "quality value" is a bit misleading — it does not describe the quality of the content. It simply expresses the **client's preference**. A q-value of 0.3 for French does not mean the French version is low quality — it just means the client would rather receive English or Spanish first.

### Wildcards

Wildcards let the client say "anything else" as a fallback. The `*` symbol means "any option not already listed." In the `Accept` header, wildcards can appear at two levels:

- `text/*` — any text type (HTML, CSS, plain text, etc.)
- `*/*` — any type at all

Combining wildcards with quality values gives the client fine-grained control:

```http
Accept: text/html, text/*;q=0.6, */*;q=0.1
```

Reading it: "I prefer HTML (q=1.0). If not available, any other text format (q=0.6). As a last resort, any format at all (q=0.1)."

When multiple patterns match the same type, the **most specific** one wins. In the example above, an HTML response matches both `text/html` (q=1.0) and `text/*` (q=0.6) — but `text/html` is more specific, so its q-value of 1.0 applies.

The same wildcard principle works in the other headers — for example, `Accept-Encoding: gzip, *;q=0.1` means "I prefer gzip, but any other compression is acceptable at a lower preference."

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, Section 12](https://www.rfc-editor.org/rfc/rfc9110#section-12) | Content negotiation |
| [RFC 9110, Sections 12.1–12.3](https://www.rfc-editor.org/rfc/rfc9110#section-12.1) | Negotiation strategies |
| [RFC 9110, Section 12.4.2](https://www.rfc-editor.org/rfc/rfc9110#section-12.4.2) | Quality values |
| [RFC 9110, Section 12.5](https://www.rfc-editor.org/rfc/rfc9110#section-12.5) | Content negotiation headers |
| [RFC 9111, Section 4.1](https://www.rfc-editor.org/rfc/rfc9111#section-4.1) | Cache keys and the Vary header |
| [RFC 2295](https://www.rfc-editor.org/rfc/rfc2295) | Transparent content negotiation (experimental) |

---

[← Previous: HTTP Entities](07-http-entities.md) | [Next: HTTP Intermediaries →](09-http-intermediaries.md)
