# HTTP Cookies

HTTP is **stateless** — the protocol does not inherently maintain application state across requests. Each request can be understood independently of previous requests. Even HTTP/1.1 persistent connections, which reuse a single TCP connection for multiple request-response exchanges, do not change this property.

For many modern web applications — shopping carts, login sessions, user preferences — this statelessness is a problem. The most widely used solution is a mechanism called **HTTP state management**, more commonly known as **cookies**. Other approaches exist as well, such as URL parameters and authorization tokens, but cookies remain the dominant method for maintaining session state on the web.

> The term "cookie" may seem unusual, but it refers to a small piece of meaningful data passed between programs — a concept that predates the web (e.g., the cookie field in BOOTP/DHCP). Most web users know what a "cookie" is even if they have never heard of the "HTTP state management mechanism."



## How Cookies Work

When a server needs to maintain state across multiple requests, it sends a small piece of data called a **cookie** to the client. A cookie is a name-value pair — for example, `sessionId=abc123` — that the server includes in its response. The client (typically a web browser) stores this cookie and automatically attaches it to future requests that match the cookie's scope, security rules, and lifetime. The server can read the cookie, update it, and send it back. This back-and-forth exchange gives the client and server a shared memory that persists across multiple HTTP transactions.

> Cookies are most commonly set by servers, but they can also be created and read through client-side JavaScript using the `document.cookie` API.

### Standardization History

The cookie mechanism was originally developed by Netscape in the 1990s and has been refined through several Internet standards:

| Specification | Published | Status |
| --- | --- | --- |
| Netscape cookie specification | 1990s | Original mechanism |
| RFC 2109 | February 1997 | Obsolete |
| RFC 2965 | October 2000 | Obsolete |
| RFC 6265 | April 2011 | Current standard |
| RFC 6265bis | Internet-Draft | Modern revision (in progress) |

**RFC 6265** is the specification that browsers follow today. **RFC 6265bis** is a draft update that formalizes newer behaviors such as `SameSite` cookies and tighter security requirements. Cookies are not defined within the core HTTP specification itself — they are an extension, defined in a separate **HTTP state management** specification that adds two header fields: `Set-Cookie` (server → client) and `Cookie` (client → server). Despite being an extension, cookies are supported by virtually all web browsers.



## Set-Cookie Response Header

A server tells the browser to store a cookie by including a `Set-Cookie` header in its HTTP response. The browser saves the cookie and automatically sends it back in future requests that match the cookie's scope. If the browser does not support cookies or has them disabled, the header is simply ignored.

The basic syntax is a name-value pair separated by an equals sign:

```http
Set-Cookie: <cookie-name>=<cookie-value>
```

For example, `Set-Cookie: theme=light` creates a cookie named `theme` with the value `light`.

**Naming rules:**

- A cookie **name** can use most US-ASCII characters, but must avoid control characters, spaces, tabs, and separator characters: `( ) < > @ , ; : \ " / [ ] ? = { }`.
- A cookie **value** can optionally be wrapped in double quotes and must avoid control characters, whitespace, double quotes, commas, semicolons, and backslashes.

In practice, sticking to simple alphanumeric names and URL-safe values avoids most encoding issues.

**Setting multiple cookies:** Each cookie requires its own `Set-Cookie` header. Combining multiple cookies into a single comma-separated header is not valid:

```text
✓  Set-Cookie: theme=light
   Set-Cookie: sessionToken=abc123

✗  Set-Cookie: theme=light, sessionToken=abc123
```

### Example Exchange

The following diagram shows a complete cookie exchange between a client and server:

<img src="../pics/cookie.png" alt="Cookie exchange between client and server" width="550">

The browser sends its first request:

```http
GET /index.html HTTP/1.1
Host: www.example.org
...
```

The server responds with two `Set-Cookie` headers:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: theme=light
Set-Cookie: sessionToken=abc123
...
```

When the browser makes its next request, it includes both cookies in a single `Cookie` request header:

```http
GET /spec.html HTTP/1.1
Host: www.example.org
Cookie: theme=light; sessionToken=abc123
...
```

The server can now associate this request with the previous one. It may also include additional `Set-Cookie` headers in the response to add, modify, or delete cookies.



## Cookie Attributes

In addition to a name and value, cookies can have one or more **attributes**. Attributes control the cookie's scope, lifetime, and security behavior. Browsers use attributes internally to decide when to send, block, or delete a cookie — they are **never** sent back to the server. Only the cookie's name and value appear in the `Cookie` request header.

### 1. Domain

The `Domain` attribute controls **which hosts** the browser should send the cookie to. A server can set a cookie for its own domain or a parent domain it belongs to, but **not** for an unrelated domain or a **public suffix** (a shared top-level domain like `.com` or `.co.uk`).

For example, if a response comes from `shop.example.com`:

| Domain attribute | Accepted? | Why |
| --- | --- | --- |
| *(omitted)* | ✓ | Host-only cookie — sent only to `shop.example.com` |
| `shop.example.com` | ✓ | Exact match |
| `example.com` | ✓ | Valid parent domain — includes all subdomains |
| `other.example.com` | ✗ | Different subdomain — not a parent |
| `example.net` | ✗ | Completely unrelated domain |
| `com` | ✗ | Public suffix — not allowed |

When `Domain` is omitted, the cookie becomes a **host-only cookie**: it is sent only to the exact host that set it. When `Domain` is explicitly set, all subdomains are included. For example, a cookie set by `foo.com` without a `Domain` attribute is sent only to `foo.com`, but a cookie set with `Domain=foo.com` is also sent to `docs.foo.com`.

### 2. Path

The `Path` attribute controls **which URL paths** the browser should send the cookie with. Matching respects **slash boundaries** — a cookie with `Path=/docs` matches `/docs`, `/docs/`, and `/docs/web`, but does **not** match `/docs2` or `/docs-old`.

```http
Set-Cookie: lu=Rg3; Domain=example.com; Path=/
```

This cookie is sent with every request to `example.com` and all its subdomains, for any URL path (because `Path=/` matches everything).

If `Path` is omitted, the browser uses the **directory portion** of the request URL as the default — it strips the filename, keeping only the directory:

| Request URL path | Default cookie path |
| --- | --- |
| `/index.html` | `/` |
| `/docs/index.html` | `/docs` |
| `/docs/web/index.html` | `/docs/web` |
| `/docs/` | `/docs` |

This behavior is defined in RFC 6265, Section 5.1.4.

> **Note:** `Path` is a routing convenience, **not** a security boundary. A script running on any path within the same origin can access cookies set for other paths via `document.cookie` (unless `HttpOnly` is set). Do not rely on `Path` for access control.

### 3. Expires and Max-Age

These attributes control **how long** a cookie lives. There are two ways to set an expiration:

1. **`Expires=<date>`** — Specifies an exact date and time when the browser should delete the cookie. The date is interpreted using the client's clock, not the server's.

2. **`Max-Age=<number>`** — Specifies a lifetime in seconds, counting from the moment the browser receives the cookie. Setting this to zero or a negative number deletes the cookie immediately.

If both are present, `Max-Age` takes precedence.

```http
Set-Cookie: lu=Rg3; Expires=Thu, 01 Jan 2032 00:00:00 GMT
Set-Cookie: lu=Rg3; Max-Age=3600
```

The first example expires on January 1, 2032. The second expires 3600 seconds (one hour) after the browser receives it.

**Session cookies vs. persistent cookies:**

- A cookie with **neither** `Expires` nor `Max-Age` is called a **session cookie**. It is normally removed when the browser session ends — for example, when the user closes the browser. However, what counts as a "session end" is up to the browser. Browsers with session restoration may preserve session cookies across restarts.

- A cookie **with** a valid `Expires` or `Max-Age` is called a **persistent cookie**. It survives browser restarts and remains usable until its expiration time, unless the browser deletes it earlier due to storage limits, privacy policies, or user action.

**Deleting a cookie:**

To delete an existing cookie, the server sends a `Set-Cookie` header with the same name, domain, and path, but sets `Max-Age=0` (or an `Expires` date in the past). This tells the browser to discard it:

```http
Set-Cookie: sessionToken=; Max-Age=0; Path=/
```

**Replacing a cookie:**

To update an existing cookie's value, the server sends a new `Set-Cookie` header that matches the original cookie's name, domain, and path. The browser overwrites the old cookie with the new one.

### 4. Secure and HttpOnly

These two attributes act as flags — they have no value, and their presence alone turns on the behavior.

**`Secure`** — Only send this cookie over HTTPS:

- The browser sends the cookie only over encrypted (HTTPS) connections, never over plain HTTP.
- Modern browsers also reject attempts to *set* a `Secure` cookie from an unencrypted page (with limited exceptions like `localhost`).
- Important: `Secure` does **not** encrypt the cookie in the browser's local storage — it only protects the cookie while in transit.

**`HttpOnly`** — Hide this cookie from JavaScript:

- The browser blocks client-side JavaScript from reading the cookie via `document.cookie`.
- This reduces the risk of cookie theft through Cross-Site Scripting (XSS) attacks — even if an attacker injects a script, it cannot read the cookie's value.
- However, the browser still sends the cookie with HTTP requests initiated by JavaScript (e.g., `fetch` or `XMLHttpRequest`). `HttpOnly` prevents *reading* the cookie from script, not *sending* it with requests.
- Important: `HttpOnly` does **not** prevent XSS attacks themselves — it only prevents the exfiltration of the cookie value via script.

```http
Set-Cookie: sessionid=38afes7a8; HttpOnly; Secure; Path=/
```

This example creates a cookie that is only sent over HTTPS and cannot be read by JavaScript — a good baseline for session cookies.

> **Note:** Even with `Secure` and `HttpOnly`, cookies should not be used to store highly sensitive data such as passwords. The cookie mechanism is not designed for secure data storage.

### 5. SameSite

To understand this attribute, you first need to know the difference between a **site** and an **origin** — two terms that look similar but mean different things:

- A **site** is determined by the scheme (http/https) and the **registrable domain** — the part you register with a registrar, like `example.com`. Subdomains such as `www.example.com` and `api.example.com` are part of the same site.

- An **origin** is more specific: it includes the scheme, the **full hostname**, and the **port**. So `https://www.example.com` and `https://api.example.com` are the same site but different origins.

| Destination (from `https://www.example.com`) | Same site? | Same origin? |
| --- | --- | --- |
| `https://www.example.com` | ✓ | ✓ |
| `https://api.example.com` | ✓ | ✗ (different hostname) |
| `https://www.example.com:8443` | ✓ | ✗ (different port) |
| `https://other.com` | ✗ (different domain) | ✗ |
| `http://www.example.com` | ✗ (different scheme) | ✗ |

The `SameSite` attribute uses the **site** definition above to control whether a cookie is sent with **cross-site requests** — requests that go from one site to another. Its primary purpose is to mitigate Cross-Site Request Forgery (CSRF) attacks and reduce cross-site information leakage. It accepts three values:

| Value | Behavior |
| --- | --- |
| **`Strict`** | The cookie is sent **only** in same-site contexts. Even clicking a link from another site to yours will not include the cookie. Best for sensitive operations like banking. |
| **`Lax`** | The cookie is sent for same-site requests **and** cross-site top-level navigations that use safe methods like GET (e.g., clicking a link). It is withheld from cross-site sub-requests such as images, iframes, and POST form submissions. This balances security and usability. |
| **`None`** | The cookie is sent in both same-site and cross-site contexts. Requires the `Secure` attribute. Does not override third-party cookie blocking. Use this when you intentionally need cross-site delivery (e.g., embedded widgets). |

```http
Set-Cookie: id=a3fWa; SameSite=Strict
Set-Cookie: id=a3fWa; SameSite=Lax
Set-Cookie: id=a3fWa; SameSite=None; Secure
```

**Default behavior:** Many modern browsers treat cookies without an explicit `SameSite` attribute as if they were set to `Lax`. Some browsers also have a brief grace period (approximately two minutes) during which a newly created cookie without `SameSite` may accompany cross-site top-level POST requests — this is slightly more permissive than an explicitly set `SameSite=Lax`.

The `SameSite` attribute was introduced in Chrome 51 (2016) and later adopted by Firefox, Edge, and other browsers. As of Chrome 80 (2020), `Lax` became the default for cookies that do not explicitly specify a `SameSite` value.


## Cookie Prefixes

Earlier sections covered cookie attributes like `Secure`, `Domain`, and `Path` that control how a cookie behaves. But what if an attacker manages to set a cookie — for example, through a compromised subdomain — without those protections? Cookie prefixes solve this by letting the browser **enforce** security rules based on the cookie's name. If the name starts with a recognized prefix but the cookie doesn't meet the requirements, the browser rejects it.

There are two prefixes:

**`__Secure-`** — Guarantees the cookie was set over HTTPS:
- The cookie must include the `Secure` attribute.
- The cookie must be set over an HTTPS connection.
- If either condition is missing, the browser rejects the cookie.

**`__Host-`** — The strictest option. Guarantees the cookie is locked to a single host:
- Must include the `Secure` attribute (HTTPS only).
- Must **not** include a `Domain` attribute — this makes it a host-only cookie, so subdomains cannot access it.
- Must have `Path=/`.
- If any condition is missing, the browser rejects the cookie.

```http
Set-Cookie: __Host-sessionid=abc123; Secure; Path=/; HttpOnly
Set-Cookie: __Secure-token=xyz789; Secure; Path=/
```

| Prefix | Requires `Secure`? | Allows `Domain`? | Requires `Path=/`? | Use case |
| --- | --- | --- | --- | --- |
| `__Secure-` | Yes | Yes | No | Cookie must travel over HTTPS |
| `__Host-` | Yes | No | Yes | Cookie locked to one exact host — best for session IDs |

These prefixes are supported by all major browsers and are recommended for sensitive cookies such as session identifiers.


## Cookie Size and Storage Limits

Cookies are designed to carry small amounts of data. RFC 6265 recommends that browsers support at least:

- **4096 bytes** per cookie (name + value + attributes combined)
- **50 cookies** per domain
- **3000 cookies** total

When these limits are exceeded, the browser may silently discard the oldest or least recently used cookies. For this reason, cookies should carry minimal data — typically just an identifier — with the actual application data stored server-side.


## Cookie Uses

Cookies serve three primary purposes on the modern web:

| Purpose | Examples |
| --- | --- |
| **Session management** | Login sessions, shopping carts, game scores |
| **Personalization** | User preferences, themes, language settings |
| **Tracking** | Recording and analyzing user behavior across pages or sites |

### Session Management

Cookies were originally introduced so users could add items to a shopping cart while browsing an online store — **without creating an account or logging in first**. Without cookies, every page request looks the same to the server — it has no way to know that "the person viewing shoes" and "the person who just added a hat" are the same user.

Today, the actual cart contents are stored in a database on the server. The cookie carries a **session identifier** — a long, random string that links the browser to its data on the server. For example:

1. A user visits `shop.com` for the first time. The server creates an anonymous session and sends back a cookie: `Set-Cookie: session_id=abc123`.

2. The user adds a hat to the cart. The browser sends the request along with `Cookie: session_id=abc123`. The server looks up session `abc123`, adds the hat to that session's cart, and stores it in the database.

3. The user browses to another page and adds shoes. The browser again sends `Cookie: session_id=abc123`. The server finds the same cart and adds shoes.

4. When the user is ready to pay, the store asks them to log in or check out as a guest. At this point the server can link the anonymous session to an account.

No login was needed for steps 1–3 — the session cookie alone was enough to keep the cart consistent. This was the original problem cookies were designed to solve.

Cookies also power login systems. After a user logs in, the server records that the session identifier belongs to an authenticated user. On each subsequent request, the server checks the session cookie to decide whether to grant access or require a login. For security, the server should **regenerate the session identifier** after a successful login to prevent session fixation attacks.

> **Terminology note:** A **session cookie** (one with no `Expires` or `Max-Age`) is not the same as a **session ID cookie** (a cookie that carries an application session identifier). A session ID cookie can be persistent — this is how "remember me" features keep users logged in across browser restarts.

### Personalization

Cookies allow websites to remember user preferences — such as display language, theme, or the number of search results per page. When a user submits preferences through a settings form, the server stores them in a cookie and sends it back. On every subsequent visit, the browser includes the cookie, and the server customizes the page accordingly.

### Tracking

Tracking cookies let websites or analytics services recognize the same browser across multiple visits. The cookie itself holds only an identifier — the actual browsing data is recorded separately on the server. Here is how it typically works:

1. A user visits a site for the first time. Because no cookie exists yet, the server creates a unique identifier, stores it in a cookie, and sends the page.

2. On every subsequent page request, the browser automatically sends the cookie. The server logs the requested URL, the timestamp, and the cookie identifier.

3. By analyzing these logs, the service builds a profile of the user's browsing patterns — which pages were visited, in what order, and how often.



## Issues with Cookies

Despite their usefulness, cookies raise several well-known concerns.

### Transmission of Sensitive Information

If a cookie contains login credentials or session tokens and the connection is not encrypted (HTTPS), the cookie can be intercepted in transit through a man-in-the-middle attack. Even locally, someone with access to the user's machine could extract cookies from the browser's storage.

### Privacy and Undesirable Tracking

Any server can set a cookie for any reason. Some servers use cookies to track the sites a user visits without the user's knowledge or explicit consent. Since many browsers do not prominently notify users when cookies are set, users may be unaware of this tracking. The collected data can be aggregated and sold to third parties for targeted advertising.

### Third-Party Cookies

A third-party cookie is set by a domain other than the one the user is directly visiting. For example, if a webpage on `news.com` includes an advertising image hosted on `ads.example.com`, the ad server can set a cookie on the user's browser — even though the user never navigated to `ads.example.com` directly.

Advertising companies exploit this by placing content — images, scripts, or tracking pixels — across many websites. For the third-party cookie to function in a cross-site context, it typically requires `SameSite=None; Secure`:

```http
Set-Cookie: tracking_id=abc123; SameSite=None; Secure
```

Each time the user visits any of these sites, the third-party cookie is sent to the ad server, allowing it to build a cross-site browsing profile.

<img src="../pics/third-part-cookies-can-be-used-to-track-users.png" alt="Figure 432: Third-party cookies can be used to track users" width="650">

Historically, RFC 2109 and RFC 2965 recommended restrictive handling of third-party cookies. RFC 6265 leaves third-party cookie policies to individual browsers. Modern browsers increasingly restrict cross-site tracking through cookie blocking and partitioning:

| Browser | Default behavior |
| --- | --- |
| **Safari** | Blocks conventional third-party cookies, subject to exceptions |
| **Firefox** | Blocks known cross-site tracking cookies and partitions other cross-site cookies |
| **Chrome** | Generally allows third-party cookies in regular browsing unless restricted by user settings or policies |
| **Chrome Incognito** | Blocks third-party cookies by default |

Chrome previously planned to phase out third-party cookies entirely but announced in April 2025 that it would retain its existing user-choice approach instead.

### Cookie Regulation

The privacy concerns above prompted a legal response. The European Union introduced two key regulations that affect how websites use cookies:

1. **ePrivacy Directive (2009 amendment)** — Directive 2009/136/EC requires websites to obtain **informed consent** before storing non-essential cookies on a user's device. Strictly necessary cookies — such as shopping cart session cookies and login cookies — are **exempt** and do not require consent. This law is commonly known as the **"EU Cookie Law"** and is the reason cookie consent banners first appeared on websites.

2. **General Data Protection Regulation (GDPR, 2018)** — The GDPR raised the standard for valid consent: it must be freely given, specific, informed, and unambiguous. Simply continuing to browse a site no longer counts as consent. Websites must provide a clear way to both accept and reject non-essential cookies.

These regulations apply to any website that serves users in the EU, regardless of where the website is hosted. As a result, most websites worldwide now display cookie consent banners. However, not all cookies require consent — the distinction depends on purpose:

| Cookie type | Consent required? | Example |
| --- | --- | --- |
| **Strictly necessary** | No | Session cookies, authentication cookies, load-balancing cookies |
| **Tracking and analytics** | Yes | Behavioral analytics, advertising cookies |
| **Third-party advertising** | Yes | Cross-site tracking cookies from ad networks |
| **Social media plugins** | Yes | Like/share buttons that track users across sites |


## Managing Cookie Use

There is no single right answer to how cookies should be handled — it depends on your personal comfort level with privacy trade-offs. Some users allow all cookies and never encounter problems. Others disable cookies entirely, which reduces cookie-based tracking but can break functionality on interactive websites. Disabling cookies does not eliminate all privacy concerns, since websites can use other tracking mechanisms such as browser fingerprinting, local storage, URL tracking parameters, and IP address correlation.

The best approach is usually somewhere in the middle. Modern browsers provide granular cookie controls:

- **Block or allow cookies** globally or per-site
- **Distinguish first-party from third-party cookies**, with options to block third-party cookies while allowing first-party ones
- **Inspect and delete individual cookies** through developer tools or settings panels
- **Automatic clearing** of cookies when the browser is closed

Additionally, browser extensions and privacy tools can identify and remove tracking cookies. Most browsers also support a "clear browsing data" feature that lets users remove all cookies at once.

---

[← Previous: URL Redirection](12-http-redirection.md) | [Next: HTTP Authentication →](14-http-authentication.md)
