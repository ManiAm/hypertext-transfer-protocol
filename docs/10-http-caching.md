# HTTP Caching

The [previous chapter](09-http-intermediaries.md) covered HTTP intermediaries and forward proxies. This chapter focuses on **HTTP caching** — storing copies of previously received responses so they can be reused without contacting the origin server.

Caching is especially valuable for HTTP because a single web page often triggers dozens of requests for images, scripts, and stylesheets. Even when the HTML changes daily, many of these supporting assets remain the same. For example, a news site's headlines change every day, but the site logo, navigation icons, and CSS files stay the same for weeks. Caching those shared assets avoids redundant network transfers and speeds up every page load.

## Where Caches Live

Caches can be placed at different points along the request/response chain. The placement involves a fundamental tradeoff: **proximity vs. sharing**. The closer a cache is to the user, the faster it responds — but the fewer people benefit from it. The farther away it is, the more users share it — but the less latency it saves per user.

<img src="../pics/http-cache.png" alt="HTTP cache placement" width="650">

### Browser Cache (Private)

The most familiar cache is the one built into your web browser. It stores responses you have recently received so they can be reused if you request the same resource again. Because it lives on your own machine, a cache hit requires no network request at all — the response is immediate. However, only you benefit from it, which is why it is called a **private cache**.

### Proxy Cache (Shared)

A forward proxy can also maintain its own cache. When one user fetches a resource, the proxy stores a copy of the response. If another user behind the same proxy requests the same resource and the stored response is still fresh, the proxy serves it directly without contacting the origin server. Because many users share this cache, it is called a **shared cache**. This is particularly useful within organizations where many employees access the same resources.

<img src="../pics/impact-of-caching-on-http-request-response-chain.png" alt="Impact of caching on the HTTP request/response chain" width="550">

The diagram above shows how a shared cache short-circuits the request/response chain. If the intermediary has a suitable cached response, it returns that response directly to the client. The origin server is never contacted — it does not even know a request was made.

> **Note:** Having a stored response does not automatically mean it can be reused. The cache must verify that the response is still fresh and that caching directives permit reuse. These rules are covered in the sections below.

### Server Cache

A **reverse proxy** can sit in front of an application server and cache HTTP responses. When a request arrives for a resource that is already cached and still fresh, the reverse proxy serves it directly — without forwarding the request to the application server. The same HTTP caching headers (`Cache-Control`, `Expires`) and the same freshness, staleness, and revalidation rules described in this chapter apply.

> **Note:** Reverse proxying is outside the scope of this guide. For a hands-on example of server-side content caching with Nginx, see [Nginx Content Caching](https://github.com/ManiAm/web-infrastructure/blob/master/docs/24_nginx_content_caching.md).

> **Note:** Server-level HTTP caching is different from **application-level caching**. An application might cache database query results or computed data in memory (e.g., using an in-memory store) to avoid repeating expensive operations. That is a performance optimization internal to the application — it does not involve HTTP headers, freshness lifetimes, or any of the HTTP caching mechanisms described here.

## What Can Be Cached

Whether a response can be cached depends on both the request method and the response status code.

### Cacheable Methods

Caching only makes sense for requests that **retrieve** data without changing it. If a client asks for the same page twice, the cache can serve a stored copy the second time. But if a client submits an order or deletes a record, there is nothing meaningful to cache — the point of those requests is their side effect on the server, not the response body.

For this reason, caches typically store responses to `GET` and `HEAD` requests only:

| **Method** | **Response cacheable?** | **Why** |
| ---------- | ----------------------- | ------- |
| GET        | Yes | Retrieves a resource — the most common cached method |
| HEAD       | Yes | Same as GET but without the body — useful for checking freshness |
| POST       | Rarely | Only when the response includes explicit freshness information **and** a `Content-Location` header matching the request URI |
| PUT        | No | Replaces a resource — caching the response would be meaningless |
| DELETE     | No | Removes a resource — nothing to cache |
| OPTIONS    | No | Describes server capabilities — not typically reused |
| TRACE      | No | Diagnostic method — not cacheable |
| CONNECT    | No | Establishes a tunnel — not an HTTP response in the usual sense |

> **Note:** Even when a `POST` response is cached, it can only satisfy a subsequent `GET` or `HEAD` request for that URI — not another `POST`.

### Cacheable Status Codes

Most responses need an explicit `Cache-Control` or `Expires` header before a cache will store them. However, certain status codes are considered safe to cache even without those headers — this is called **heuristic caching**, where the cache estimates a reasonable freshness lifetime on its own.

The status codes eligible for heuristic caching are:

| **Status code** | **Meaning** | **Why it can be cached** |
| --------------- | ----------- | ------------------------ |
| 200 | OK | The standard successful response — the most commonly cached |
| 203 | Non-Authoritative Information | A modified copy of the original response — still useful to reuse |
| 204 | No Content | Confirms the request succeeded with no body — lightweight to store |
| 206 | Partial Content | A range of the resource — cacheable so subsequent range requests can be served |
| 300 | Multiple Choices | The set of alternatives is unlikely to change frequently |
| 301 | Moved Permanently | The redirect is permanent — safe to remember |
| 308 | Permanent Redirect | Same as 301 but preserves the request method |
| 404 | Not Found | Avoids repeating lookups for a resource that does not exist |
| 405 | Method Not Allowed | The server's supported methods for this URI rarely change |
| 410 | Gone | The resource is permanently gone — no reason to ask again |
| 414 | URI Too Long | A server-side limit — unlikely to change between requests |
| 501 | Not Implemented | The server does not support this method — that is unlikely to change soon |

Two takeaways:

- **Even error responses** (such as `404` or `410`) can be cached. A cache that remembers "this page does not exist" saves the origin server from answering the same question repeatedly.

- **Responses with other status codes** (such as `302` or `500`) are not heuristically cacheable, but they can still be cached if the server includes explicit freshness information like `Cache-Control: max-age`.


## Cache Key

When a cache stores a response, it needs a way to find it again later. The **cache key** is the lookup label for a stored response — like a filename in a folder. At a minimum, the cache key is built from the **request method** and the **URI**. For example, `GET /images/logo.png` and `GET /style.css` produce different cache keys, so their responses are stored separately.

When the response includes a `Vary` header, the cache key also incorporates the values of the listed request headers. This allows the cache to store multiple versions of the same URI. For example, if a response has `Vary: Accept-Encoding`, the cache stores separate entries for clients that accept `gzip` and clients that accept `br` — even though the URI is identical.

## Cache Hit, Miss, and Revalidation

When a cache receives a request, one of three things happens:

- **Cache hit** — a stored response matches the cache key and is still fresh. The cache serves it directly, with no request to the origin server.

- **Cache miss** — no matching response is stored. The cache forwards the request to the origin server and stores the response for future use.

- **Cache revalidation** — a stored response matches the cache key but is stale or requires validation. The cache sends a conditional request to the origin server using the mechanism described in [Validation](#validation). The server either confirms the stored response is still valid (`304 Not Modified`) or returns the full updated response.

<img src="../pics/cache-hit-miss.png" alt="segment" width="650">


## Freshness and Staleness

When a cache stores a response, it does not keep it forever. Every cached response has a **freshness lifetime** — a window of time during which the cache can serve it without contacting the origin server. Once that window closes, the response becomes **stale** and the cache should check with the server before using it again.

Freshness is based on **time**, not on whether the actual content has changed:

- **Fresh** — the freshness lifetime has not expired. The cache can serve the response directly.

- **Stale** — the freshness lifetime has expired. The cache should check with the origin server before reusing it, though certain directives (such as `max-stale`) can allow a client to accept stale responses.

It is important to understand that freshness is a **policy**, not a guarantee of correctness. Consider two scenarios:

- A news article is cached for 1 hour (`max-age=3600`). The editor corrects a typo 5 minutes later. The cached response is still **fresh** according to the timer, but its content is already **outdated**.

- A company's logo is cached for 1 hour. After 1 hour, the cached response becomes **stale** — but the logo has not changed at all. The content is still perfectly **up to date**.

<img src="../pics/freshness.png" alt="segment" width="850">

### Expiration

When the server sends a response, it can attach a timer that tells the cache: *"You can reuse this for the next N seconds without asking me again."* This is **expiration**. The server sets it using one of two headers:

- **`Cache-Control: max-age=N`** — fresh for `N` seconds from when the response was generated (e.g., `max-age=3600` = 1 hour).
- **`Expires`** — an absolute date. For example, `Expires: Thu, 01 Dec 2026 16:00:00 GMT` means "this response is fresh until that moment."

When both are present, `max-age` takes precedence because it avoids clock-synchronization issues.

Once the timer runs out, the cache does not automatically discard the response or fetch a new one. It simply marks the response as stale. The next time a client requests that resource, the cache performs **validation** before serving it.

### Validation

When a cached response is stale, the cache does not need to throw it away and download a full copy from scratch. Instead, it can ask the origin server a lightweight question: *"Has this changed since I last fetched it?"* This is called a **conditional request**, and it works like this:

1. The cache sends a normal `GET` request but includes one extra header:
   - **`If-None-Match: "abc123"`** — sends the stored response's `ETag` (a version identifier the server assigned earlier)
   - **`If-Modified-Since: Tue, 01 Dec 2026 12:00:00 GMT`** — sends the stored response's `Last-Modified` date

2. The server checks whether the resource has changed and responds:

| **Server's answer** | **Status code** | **What happens** |
| --- | --- | --- |
| "Nothing changed — your copy is still good" | `304 Not Modified` (no body) | The cache refreshes the stored response's freshness timer and serves it — saving bandwidth |
| "Here is the updated version" | `200 OK` (full body) | The cache stores the new response and forwards it to the client |

The `304` response is small (just headers, no body), so validation is much cheaper than downloading the entire resource again. This is the key benefit — the cache avoids redundant transfers while still ensuring the content is current.

> **Note:** Expiration does not automatically trigger a network request. A cache may retain a stale response until a client requests the resource again. At that point, the cache validates it. Some caches also support background revalidation, refreshing stale entries before they are requested.


## Cache Invalidation

Caching works well for `GET` requests because they just read data — the same request always expects the same response. But when a client sends an **unsafe** request — one that changes data on the server, such as `PUT`, `POST`, or `DELETE` — the previously cached response for that resource is no longer reliable.

When a cache sees a successful response (2xx or 3xx) to such a request, it **invalidates** the stored entry for that URI. This means discarding the cached response or marking it so the cache must revalidate with the origin server before serving it again. The same applies to non-standard methods whose safety is unknown.

For example, suppose a cache has a stored `GET` response for `/article/42`. A client then sends `DELETE /article/42` and the server responds with `200 OK`. The cache knows the resource has changed, so it invalidates its stored copy. The next `GET /article/42` will go all the way to the origin server instead of being served from cache.

However, invalidation only affects caches that **directly observe** the exchange. It does not propagate automatically across the network. A proxy that never sees the `DELETE` request has no way of knowing the resource changed and may continue serving its stored copy until it expires naturally.


## End-to-End vs. Hop-by-Hop Headers

When a message travels from server to client, it may pass through one or more intermediaries (proxies, caches). Some headers are meant for the final recipient, while others are only relevant to the immediate next hop. HTTP distinguishes between the two:

- **End-to-end headers** travel all the way from the origin server to the client (or vice versa) and are preserved when a response is cached and later served. Examples include `Content-Type`, `Cache-Control`, and `ETag` — the client needs all of these regardless of how many intermediaries the response passed through.

- **Hop-by-hop headers** are consumed by the very next participant in the chain and must not be forwarded further. They describe how two *adjacent* machines communicate — not the content itself. Examples include `Connection` (which manages the TCP connection between two neighbors) and `Transfer-Encoding` (which describes how the body is encoded for that one link). Intermediaries must remove these headers before forwarding or storing a response.

This distinction matters for caching because a cache stores a response and later serves it to a different client over a different connection. If it replayed a hop-by-hop header like `Connection: keep-alive` from the original exchange, the new client could misinterpret an old connection instruction as something meant for it.

## Cache-Control

The `Cache-Control` header is the primary mechanism for controlling caching behavior in HTTP. It carries one or more comma-separated **directives** — short instructions that tell caches what they may or must do with a response:

```http
Cache-Control: public, max-age=3600
```

Directives can appear in both responses and requests. When the **server** includes them in a response, they define the rules for how caches store and serve that response. When the **client** includes them in a request, they express preferences about which cached responses the client is willing to accept. The tables below summarize the most important directives.

### Response Directives

These are sent by the **server** to control how caches store and serve its responses.

| **Directive** | **Meaning** |
| --- | --- |
| `public` | Any cache (browser or proxy) may store this response |
| `private` | Only private caches (browsers) may store this response — shared caches (proxies) must not, because the response may contain user-specific data |
| `no-cache` | The cache may store the response, but must **revalidate** with the origin server every time before serving it |
| `no-store` | The response must not be stored in any cache — typically used for sensitive data such as banking pages or personal health records |
| `max-age=N` | The response is fresh for `N` seconds (e.g., `max-age=3600` means fresh for 1 hour) |
| `s-maxage=N` | Like `max-age`, but applies only to shared caches and overrides both `max-age` and `Expires`. It also implies `proxy-revalidate` — once stale, the shared cache must revalidate before serving |
| `must-revalidate` | Once stale, the cache must revalidate with the origin server before serving the response — it must never serve stale content, even if the client would accept it |
| `proxy-revalidate` | Same as `must-revalidate`, but applies only to shared caches — browsers can still serve stale content if appropriate |
| `no-transform` | Intermediaries must not modify the response body (for example, a proxy must not recompress images to save bandwidth) |

The distinction between `max-age` and `s-maxage` is useful when browsers and shared caches should cache for different durations:

```http
Cache-Control: public, max-age=600, s-maxage=3600
```

| **Cache type** | **Freshness lifetime** |
| --- | --- |
| Browser (private cache) | 10 minutes (`max-age=600`) |
| Proxy (shared cache) | 60 minutes (`s-maxage=3600`) |

### Request Directives

These are sent by the **client** to tell caches what it is willing to accept. For example, a browser's hard refresh typically sends `Cache-Control: no-cache` to bypass cached copies.

| **Directive** | **Meaning** |
| --- | --- |
| `no-cache` | Do not serve a cached copy without revalidating with the origin server first |
| `no-store` | Do not store any part of the request or response |
| `max-age=N` | Accept a cached response only if it is no older than `N` seconds |
| `max-stale` or `max-stale=N` | Accept a stale response; if `N` is given, accept one that has been stale for at most `N` seconds |
| `min-fresh=N` | Accept a response only if it will remain fresh for at least `N` more seconds |
| `only-if-cached` | Only return a response if it is already in the cache; if nothing is cached, respond with `504 Gateway Timeout` instead of contacting the origin server |
| `no-transform` | Do not modify the response body |

> **Note:** Caches are not required to honor every request directive. Additionally, a `no-store` request does not delete a previously stored response — it only instructs the cache not to store this particular exchange.

### Freshness Lifetime Calculation

When a cache needs to determine how long a response is fresh, it uses the first applicable rule:

1. **`s-maxage=N`** (shared caches only) — the freshness lifetime is `N` seconds. This takes highest precedence in shared caches.

2. **`max-age=N`** — the freshness lifetime is `N` seconds.

3. **`Expires`** — the freshness lifetime is the `Expires` date minus the `Date` header value. When both `Expires` and `max-age` are present, `max-age` takes precedence (see [Expiration](#expiration) above).

4. **Heuristic** — if none of the above are present and the status code is eligible for heuristic caching (see [Cacheable Status Codes](#cacheable-status-codes)), the cache guesses a reasonable freshness lifetime on its own. A common approach is the **10% rule**: take the time between when the resource was last modified and when the response was generated, and use 10% of that as the freshness lifetime — (`Date` − `Last-Modified`) ÷ 10. For example, if a resource was last modified 100 days ago, the cache might keep it fresh for about 10 days. This percentage is not mandated by the specification.

<img src="../pics/freshness-order.png" alt="segment" width="350">

A response is considered fresh when:

```text
freshness_lifetime > current_age
```

The `current_age` is how long ago the response was generated or last validated by the origin server. It accounts for time the response spent sitting in upstream caches and traveling across the network. When a cache forwards a stored response, it includes an `Age` header to report this value (see [Other Caching Headers](#other-caching-headers) below).

## Other Caching Headers

While `Cache-Control` is the primary caching mechanism, several other headers play important roles.

**`Expires`** — specifies an absolute date and time after which the response is considered stale. It is an older mechanism; when both `Expires` and `Cache-Control: max-age` are present, `max-age` takes precedence. See [Expiration](#expiration) above for details and examples.

**`Age`** — tells the recipient how many seconds the response has been sitting in caches since it was generated or last validated by the origin server. Caches add this header when forwarding a stored response so the next recipient can calculate how much freshness remains. For example:

```http
Cache-Control: max-age=3600
Age: 1200
```

This means the response has been in cache for about 1200 seconds (20 minutes). Since the total freshness lifetime is 3600 seconds (60 minutes), there are roughly 2400 seconds (40 minutes) of freshness left before the response becomes stale.

**`Vary`** — tells the cache that the response depends on certain request headers, so the cache must store separate versions for different header values. These header values become part of the [cache key](#cache-key). For example, `Vary: Accept-Encoding` means a gzip-compressed cached response must not be served to a client that only accepts `br` — the cache keeps separate entries for each encoding. Setting `Vary: *` effectively disables caching for that resource, since no two requests can be guaranteed to match. See [HTTP Content Negotiation](08-http-content-negotiation.md) and [HTTP Response Headers](18-http-response-headers.md) for more on how `Vary` relates to content negotiation.

**`ETag`** — a server-generated identifier for a specific version of a resource. ETags come in two forms: a **strong** ETag (e.g., `"abc123"`) guarantees byte-for-byte equality, while a **weak** ETag (prefixed with `W/`, e.g., `W/"abc123"`) indicates the content is semantically equivalent but not necessarily identical. Caches use ETags in conditional requests via `If-None-Match` (see [Validation](#validation) above).

**`Last-Modified`** — the date the representation was last changed. Caches use it in conditional requests via `If-Modified-Since` (see [Validation](#validation) above).


## Privacy

Shared caches (such as proxy caches) serve many users, which creates a risk: if User A's account page is cached, User B might receive it. To prevent this, the server marks user-specific responses with `Cache-Control: private` (described below), which tells shared caches not to store them. The browser's own private cache can still store the response — it only serves one user, so there is no risk of leaking data to someone else.

A related concern involves authenticated requests. When a request includes an `Authorization` header (for example, to access a protected API), shared caches generally must not reuse the response for other users. However, the server can explicitly opt in to shared caching by including `public`, `s-maxage`, or `must-revalidate` in the response — each of which permits shared caching under its own rules. See [Caching and Authentication](14-http-authentication.md#caching-and-authentication) for more detail.


## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, §3.8](https://www.rfc-editor.org/rfc/rfc9110#section-3.8) | HTTP caches |
| [RFC 9110, §8.8](https://www.rfc-editor.org/rfc/rfc9110#section-8.8) | Validators (ETag, Last-Modified) |
| [RFC 9110, §9.3.3](https://www.rfc-editor.org/rfc/rfc9110#section-9.3.3) | POST method (caching conditions) |
| [RFC 9110, §15.1](https://www.rfc-editor.org/rfc/rfc9110#section-15.1) | Heuristically cacheable status codes |
| [RFC 9111, §2](https://www.rfc-editor.org/rfc/rfc9111#section-2) | Overview of cache operation |
| [RFC 9111, §3](https://www.rfc-editor.org/rfc/rfc9111#section-3) | Storing responses |
| [RFC 9111, §3.5](https://www.rfc-editor.org/rfc/rfc9111#section-3.5) | Storing responses to authenticated requests |
| [RFC 9111, §4.1](https://www.rfc-editor.org/rfc/rfc9111#section-4.1) | Cache keys and Vary |
| [RFC 9111, §4.2](https://www.rfc-editor.org/rfc/rfc9111#section-4.2) | Freshness |
| [RFC 9111, §4.3](https://www.rfc-editor.org/rfc/rfc9111#section-4.3) | Validation |
| [RFC 9111, §4.4](https://www.rfc-editor.org/rfc/rfc9111#section-4.4) | Invalidation |
| [RFC 9111, §5](https://www.rfc-editor.org/rfc/rfc9111#section-5) | Caching header fields |

---

[← Previous: HTTP Intermediaries](09-http-intermediaries.md) | [Next: HTTP Tunneling →](11-http-tunneling.md)
