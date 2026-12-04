# URL Redirection

This chapter focuses on **URL redirection** — a technique for directing clients from one URL to another using HTTP redirect responses.

## Overview

When a resource moves to a new URL, the old URL should not simply break. Instead, the server can respond with an HTTP redirect — typically a `301`, `302`, `307`, or `308` status code accompanied by a `Location` header identifying the destination. The client can then make a new request to that destination, often automatically.

<img src="../pics/http-301-redirection.png" alt="HTTP 301 Redirection" width="650">

Redirection serves two audiences. For users, it provides a seamless experience — they reach the content without noticing the URL changed. For search engines, it signals whether the move is permanent or temporary, which affects how they index the pages.

Redirect status codes fall into three categories — **permanent**, **temporary**, and **special** — each with different implications for caching and request method handling:

| **Type**  | **Status Code** | **Cacheable by Default?** | **Method Preserved?** | **Details** |
| --------- | --- | --- | --- | --- |
| Permanent | 301 | Yes | No | POST may become GET |
| Permanent | 308 | Yes | Yes | Method stays the same |
| Temporary | 302 | No | No | POST may become GET |
| Temporary | 303 | No | No | Unsafe methods become GET; GET and HEAD preserved |
| Temporary | 307 | No | Yes | Method stays the same |
| Special   | 300 | Yes | — | Depends on selection |
| Special   | 304 | N/A | — | No redirection |

> **Note:** Status code `305 Use Proxy` was deprecated due to security concerns — it allowed servers to force clients through an arbitrary proxy. Modern browsers ignore it.

**Cacheable by default** — When a redirect is cacheable, the browser remembers it. Next time you visit the old URL, the browser goes straight to the new URL without asking the server again. Redirects marked "Yes" are cached automatically; redirects marked "No" are not cached unless the server explicitly includes cache headers like `Cache-Control`. See [HTTP Caching](10-http-caching.md) for more on how caching works.

**Method preserved** — The browser uses the **same HTTP method** when it follows the redirect. For example, imagine you submit a form (a POST request) and the server redirects you. With `307` or `308` (method preserved = Yes), the browser sends another POST to the new URL. With `301` or `302` (method preserved = No), the browser may change the POST into a GET — so instead of re-submitting the form, it just loads the new page. This matters most for form submissions and API calls; for regular page visits (GET requests), there is no difference.

## Permanent Redirections

A permanent redirect tells the client — and search engines — that a resource has moved to a new URL and the old URL should no longer be used. Common scenarios include:

- **Domain changes** — `www.oldsite.com` redirects to `www.newsite.com`.
- **URL restructuring** — `/blog/old-path` redirects to `/blog/new-path` after a site reorganization.
- **Domain consolidation** — after an acquisition, multiple domains redirect to a single one.
- **Typo domains** — an organization registers `exmple.com` and redirects it to `example.com`.

Permanent redirects signal to search engines that the destination URL should replace the original in search results, and search engines may consolidate ranking signals at the destination. Browsers may also cache permanent redirects, making them difficult to reverse immediately. Changes to search engine indexes depend on recrawling and may take time.

### 301 (Moved Permanently)

The resource has been permanently moved to a new URL. The server includes the new URL in the `Location` header, and clients should use it for all future requests.

However, browsers may change the request method from `POST` to `GET` when following a `301` redirect. If the original method must be preserved — for example, a form submission to a permanently redirected endpoint — use `308` instead.

### 308 (Permanent Redirect)

Similar to `301`, except that the client must not change the request method when automatically following the redirect. If the client follows a `308` redirect in response to a `POST` request, the new request must also use `POST`.

## Temporary Redirections

A temporary redirect tells the client that a resource is temporarily available at a different URL, but the original URL should continue to be used for future requests. Common scenarios include:

- **Promotional campaigns** — a product page temporarily redirects to a sale page, then reverts when the campaign ends.
- **Maintenance** — a page redirects to a maintenance notice while the server is being updated.

Temporary redirects generally signal to search engines that the original URL should remain in search results. However, search engines may still index the destination URL based on other signals.

### 302 (Found)

The resource is temporarily available at a different URL. The client should continue using the original URL for future requests.

Browsers may change the request method from `POST` to `GET` when following a `302` redirect. If the original method must be preserved, use `307` instead.

> **Note:** A common pattern in web applications is the **Post/Redirect/Get (PRG)** pattern. After processing a `POST` request (such as a form submission), the server responds with a `303` (or `302`) redirect to a URL that the browser retrieves using `GET`. This prevents a normal page refresh from resubmitting the original `POST` request.

### 307 (Temporary Redirect)

Similar to `302`, except that the client must not change the request method when automatically following the redirect. If the client follows a `307` redirect in response to a `POST` request, the new request must also use `POST`.

### 303 (See Other)

The server directs the client to retrieve an indirect response at a different URL using a retrieval method (`GET` or `HEAD`) rather than repeating the original operation. If the original request used `GET` or `HEAD`, the client preserves that method. For unsafe methods such as `POST`, the client switches to `GET`. This is the explicit form of the Post/Redirect/Get pattern described above.

## Special Redirections

### 300 (Multiple Choices)

The requested resource has multiple representations, and the server is providing a list so the client can choose the most appropriate one. This is called **agent-driven negotiation** (see [HTTP Content Negotiation](08-http-content-negotiation.md)). If the server has a preferred choice, it includes a `Location` header identifying that representation, which the client may follow automatically. In practice, this status code is rarely used because there is no standardized format for the response body.

### 304 (Not Modified)

The client sent a **conditional** `GET` or `HEAD` request (using `If-Modified-Since` or `If-None-Match`), and the server determines that the stored representation is still valid. The server responds with `304` and no body, telling the client to reuse its cached copy.

Although `304` is classified as a `3xx` status code, it is not a redirect to a different URL — it is a signal to reuse the locally cached response. The conditional request mechanism is covered in detail in [HTTP Caching — Validation](10-http-caching.md#validation).

### 305 (Use Proxy)

The server indicates that the requested resource must be accessed through a proxy specified in the `Location` header.

> **Note:** This status code is deprecated by [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.6) due to security concerns. Modern clients should not honor it, and servers should not send it. The `306` status code, defined in an earlier HTTP specification, is also no longer used and is reserved.

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, §15.4](https://www.rfc-editor.org/rfc/rfc9110#section-15.4) | Redirection 3xx status codes |
| [RFC 9110, §10.2.2](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.2) | Location header |
| [RFC 9110, §15.4.1](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.1) | 300 Multiple Choices |
| [RFC 9110, §15.4.2](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.2) | 301 Moved Permanently |
| [RFC 9110, §15.4.3](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.3) | 302 Found |
| [RFC 9110, §15.4.4](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.4) | 303 See Other |
| [RFC 9110, §15.4.5](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.5) | 304 Not Modified |
| [RFC 9110, §15.4.6](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.6) | 305 Use Proxy (deprecated) |
| [RFC 9110, §15.4.8](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.8) | 307 Temporary Redirect |
| [RFC 9110, §15.4.9](https://www.rfc-editor.org/rfc/rfc9110#section-15.4.9) | 308 Permanent Redirect |

---

[← Previous: HTTP Tunneling](11-http-tunneling.md) | [Next: HTTP Cookies →](13-http-cookies.md)
