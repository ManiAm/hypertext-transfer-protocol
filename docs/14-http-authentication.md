# HTTP Authentication

Most web resources are publicly available — anyone can access them. Sometimes, however, a server needs to restrict access: an employee portal, a paid subscription service, or an API with per-user rate limits. In these cases, the server needs a way to verify who is making the request before deciding whether to allow it.

This verification process is called **authentication** — proving that an entity (a person, a client, or a server) is who it claims to be. The entity proving its identity is the **claimant**, and the party checking that identity is the **verifier**. In HTTP, the client is typically the claimant and the server is the verifier.

HTTP provides two built-in authentication schemes: **Basic** and **Digest**. Both use the knowledge factor — the client proves its identity with a username and password — but they differ in how the password is handled.

## Overview

Before looking at HTTP's built-in authentication, it helps to see the range of access-restriction approaches and their trade-offs:

| Approach | Method | Security considerations |
| --- | --- | --- |
| Hidden URLs | Keep URLs secret | Vulnerable to URL leakage |
| Host-based access control | Restrict by IP address or hostname | Does not establish individual user identity |
| **HTTP Basic authentication** | Base64-encoded username and password | Requires HTTPS to protect credentials |
| **HTTP Digest authentication** | Hash-based challenge-response | Provides limited replay protection but remains vulnerable to password-guessing attacks |



## Approaches Without Authentication

### Hidden URLs

The simplest way to restrict access is to keep the URL secret — if nobody knows the address, nobody can access the resource. This is about as secure as hiding a house key under the doormat: it works only as long as nobody discovers it.

The problem is that URLs leak easily. A user might share the link with a friend, who shares it with someone else, until it ends up on a public forum or gets indexed by a search engine crawler. Once the URL is known, there is no access control at all — anyone can retrieve the resource.

Simply hiding a predictable URL should not be considered a security mechanism. However, **capability URLs** — which use cryptographically unpredictable tokens, expiration times, and scope restrictions — can provide meaningful controlled access. Examples include password-reset links, signed download URLs, and temporary cloud storage access URLs.

### Host-based Access Control

Most web servers allow administrators to restrict access based on the client's IP address or DNS hostname. For example, an organization might allow requests only from its internal IP range, effectively limiting access to employees on the corporate network.

| Method | Advantage | Disadvantage |
| --- | --- | --- |
| IP address filtering | Simple to configure; works well for intranets | IP addresses may be shared through NAT (Network Address Translation) or proxies, and an attacker with access to an authorized network may bypass restrictions |
| DNS hostname filtering | Survives IP address changes | DNS itself can be attacked (DNS spoofing) |

Host-based access control can complement authentication but should not replace it. It restricts access based on network identity or location rather than authenticating individual users.



## Basic Authentication

Basic authentication (defined in RFC 7617) is the simplest HTTP authentication scheme. The client sends the username and password encoded in Base64. The password is sent directly — it is encoded but not protected.

### How It Works

**Step 1** — The client requests a protected resource. The browser does not know the page requires authentication, so it sends a normal request:

```
GET /admin/dashboard HTTP/1.1
Host: www.example.com
```

**Step 2** — The server does not allow anonymous access, so it rejects the request with status `401 Unauthorized` and includes a `WWW-Authenticate` header. This header tells the client two things: which authentication scheme to use (Basic) and which **realm** the resource belongs to. A realm is a named protected area on the server — for example, `"Admin Area"`. Together, the server's origin and the realm form what the specification calls a **protection space**. The browser shows the realm name in the login dialog so the user knows which credentials to enter.

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Admin Area"
```

**Step 3** — The user enters their username and password. The browser combines them with a colon separator, encodes the result in Base64, and resends the request with an `Authorization` header:

```http
Authorization: Basic cm9sZjp0ZXN0
```

The Base64 value decodes to the original credentials:

```text
rolf:test  ───(Base64 encode)───>  cm9sZjp0ZXN0
```

**Step 4** — The server decodes the credentials and verifies them. If valid, it returns the requested resource (for example, the admin dashboard). If the credentials are valid but the user does not have permission for that specific resource, the server returns `403 Forbidden` instead.

Once the server accepts the credentials, the browser remembers them. For every subsequent request to the same protection space (same server and realm), the browser automatically attaches the `Authorization` header — the user does not see another login prompt. This continues until the browser is closed or the credentials are cleared.

<img src="../pics/auth-basic.png" alt="Basic authentication challenge-response flow between client and server" width="650">

### Limitations

- **Credentials sent in readable form** — Base64 is an encoding, not encryption. Anyone who intercepts the request can decode the username and password. Without HTTPS, credentials are fully exposed to eavesdropping.

- **Vulnerable to replay attacks** — An attacker who captures the `Authorization` header can resend it to gain access. The server cannot distinguish the replayed request from a legitimate one.

Digest authentication was designed to solve both of these problems — it never sends the password, and it uses a nonce to make each authentication exchange unique.

> **Note:** Despite these limitations, Basic authentication is still used today — but almost always over **HTTPS**. The TLS (Transport Layer Security) encryption layer protects the credentials in transit, addressing both weaknesses. Without HTTPS, Basic authentication should be considered insecure.



## Digest Authentication

Digest authentication (defined in RFC 7616) was designed to address Basic authentication's most critical weakness: sending the password over the network. Instead of transmitting the password, the client proves it *knows* the password by computing a **hash** (a one-way mathematical function) that the server can verify. In cryptography, this is known as a **challenge-response** scheme — the server sends a unique value (a nonce), and the client uses it along with the password to compute a response, without ever sending the password itself.

### How It Works

**Step 1** — The client requests a protected resource:

```http
GET /admin/dashboard HTTP/1.1
Host: www.example.com
```

**Step 2** — The server rejects the request and sends back a challenge — a set of values the client must use to prove it knows the password:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Digest realm="Admin Area", nonce="7f2a1b3c", algorithm=SHA-256, qop="auth"
```

Here is what each parameter means:

| Parameter | Description |
| --- | --- |
| **realm** | The name of the protected area (same concept as in Basic authentication). |
| **nonce** | A one-time value generated by the server. The client must include it in its response, which ties the response to this specific challenge and helps prevent replay attacks. |
| **algorithm** | The hash function to use. RFC 7616 defines SHA-256 as the preferred algorithm. |
| **qop** (Quality of Protection) | The protection mode: `auth` means the server requires authentication only; `auth-int` adds limited message integrity protection. |

**Step 3** — The client computes a **digest** — a hash value that proves it knows the password without sending it. The client also generates two values of its own:

- **cnonce** (client nonce) — a random value the client creates. It adds an extra layer of unpredictability and supports mutual authentication.
- **nc** (nonce count) — a counter that tracks how many requests the client has made with the same server nonce. The server uses this to detect replayed requests.

The general formula for `qop=auth` with a non-session algorithm such as SHA-256 is:

```text
H1 = hash(username:realm:password)
H2 = hash(method:requestURI)

response = hash(H1:nonce:nc:cnonce:qop:H2)
```

Substituting the values from this exchange:

```text
H1 = SHA-256(rolf:Admin Area:test)
H2 = SHA-256(GET:/admin/dashboard)

response = SHA-256(H1:7f2a1b3c:00000001:9a8b7c6d:auth:H2)
```

In plain English: `H1` hashes the user's identity and password. `H2` hashes the request method and URI. The final response hash combines both with the server's nonce, the client's nonce, the nonce count, and the quality of protection — binding the proof to this specific user, this specific challenge, and this specific request. The colons are literal separators, and all intermediate hash values are represented in lowercase hexadecimal.

**Step 4** — The client sends the computed digest along with all the values the server needs to verify it:

```http
GET /admin/dashboard HTTP/1.1
Host: www.example.com
Authorization: Digest username="rolf", realm="Admin Area", uri="/admin/dashboard",
    algorithm=SHA-256, nonce="7f2a1b3c", nc=00000001, cnonce="9a8b7c6d",
    qop=auth, response="eb37dd5810237298f79fc2c29f6775ce7e2576df1e28d443246ec49dfe08596a"
```

Notice that the password never appears in this header. The server receives everything it needs — the username, realm, nonces, and the computed hash — to independently verify the client's identity.

**Step 5** — The server looks up its stored credential verifier for user `rolf`, computes the same hash using the same inputs, and compares the result with the client's `response` value. If they match and the user is authorized, it returns the resource:

```http
HTTP/1.1 200 OK
```

Once the server accepts the credentials, the browser remembers them — just like with Basic authentication. For every subsequent request to the same protection space, the browser recomputes the digest (incrementing the nonce count each time) and attaches the `Authorization` header automatically. The user does not see another login prompt. This continues until the browser is closed, the credentials are cleared, or the server's nonce expires and a new challenge is issued.

<img src="../pics/auth-digest.png" alt="Digest authentication challenge-response flow between client and server" width="650">

> **Note:** The short nonces and weak password in this example are intentionally simplified for educational purposes. Production implementations should use appropriately generated nonces and strong passwords.

### Comparison with Basic Authentication

| Property | Basic | Digest |
| --- | --- | --- |
| Password transmitted directly | Yes (Base64-encoded) | No |
| Vulnerable to eavesdropping without TLS | Yes | Yes — an attacker can capture the exchange and perform offline password guessing |
| Offline password guessing from captured messages | Not necessary — password is directly recoverable | Possible |
| Built-in replay protection | None | Partial — nonce and nonce count help detect replays |
| Plaintext password storage required | No — the server can use a salted password hash | No — the server stores a Digest-compatible credential verifier |
| Request method and URI included in authentication | No | Yes |
| HTTPS recommended | Yes | Yes |

> **Note:** Both Basic and Digest authentication transmit information that can be exploited without TLS. Basic sends the password in a recoverable form. Digest does not send the password, but an attacker who captures a Digest exchange can mount an offline dictionary attack by guessing passwords and comparing the resulting hash against the captured value. HTTPS is recommended for both.

### Limitations

- **Credential verifier compromise** — The server does not store the raw password. Instead, it stores a hash derived from the username, realm, and password — for example, `SHA-256(rolf:Admin Area:test)`. However, if an attacker steals these stored hashes, they can use them directly to impersonate users without needing to know the original password. The realm is included in the hash so that a breach on one realm does not automatically compromise the same user on a different realm, but the exposed realm is fully compromised.

Digest authentication is rarely used in modern web applications. Most modern websites use HTTPS to encrypt the connection and handle login through application-level mechanisms — such as a login form that creates a session cookie, or token-based authentication (e.g., OAuth). Where Basic authentication is still used (for example, in internal APIs), it should always be protected by HTTPS. For a full explanation of how TLS and HTTP authentication work at different layers and complement each other, see [Securing Web Traffic](15-http-security.md).


## Server Authentication

Both Basic and Digest authentication share a fundamental limitation: **neither gives the client a strong way to verify the server's identity**. In both cases, the client proves who it is to the server (by sending a password or a hash), but the server does not prove who it is to the client. This means that without HTTPS, a man-in-the-middle attacker could impersonate the server, present the same authentication challenge, and collect the client's credentials or digest response.

Digest authentication takes a small step toward addressing this. After the client authenticates, the server can include an `rspauth` value in the `Authentication-Info` response header. This value proves that the server also knows the password — a form of mutual authentication. However, `rspauth` is optional, and even when present, it only proves shared knowledge of the password. It does not verify the server's identity the way an HTTPS certificate does (where a trusted Certificate Authority confirms the server is who it claims to be).

For this reason, HTTPS is recommended for both schemes. TLS encrypts the connection *and* authenticates the server, closing the gap that neither Basic nor Digest can fill on their own.


## Authentication with Proxy Servers

When a proxy server sits between the client and the origin server, authentication must work transparently — the proxy forwards `WWW-Authenticate` and `Authorization` headers without modifying them.

If the **proxy itself** needs to authenticate the client (before forwarding the request), it uses a separate pair of headers:

| Scenario                                   | Challenge header     | Credentials header    | Status code |
| ------------------------------------------ | -------------------- | --------------------- | --- |
| **Origin server** authenticates the client | `WWW-Authenticate`   | `Authorization`       | `401 Unauthorized` |
| **Proxy server** authenticates the client  | `Proxy-Authenticate` | `Proxy-Authorization` | `407 Proxy Authentication Required` |

Both authentication layers can coexist in the same exchange — the client may need to authenticate with both the proxy and the origin server.

Proxy authentication applies to the specific proxy hop, whereas origin authentication applies to the destination resource. A proxy consumes the `Proxy-Authorization` credentials intended for itself rather than forwarding them to the origin server.



## Caching and Authentication

When a user requests a protected resource, the response often contains sensitive or user-specific information — for example, a personalized dashboard or account details. A problem arises when a shared cache (such as a proxy cache) sits between the client and the server. If the proxy caches that response, it might serve one user's private data to another user who requests the same URL. (For a broader introduction to cache privacy, see [Privacy](10-http-caching.md#privacy) in the HTTP Caching chapter.)

To prevent this, HTTP has a default rule: a shared cache must **not** reuse a cached response to a request that contained an `Authorization` header — unless the server explicitly says it is safe to do so (RFC 9111, Section 3.5).

The server can opt in to shared caching using these `Cache-Control` directives:

| Directive | Behavior |
| --- | --- |
| **`public`** | Tells shared caches they are allowed to store and reuse this response. |
| **`must-revalidate`** | Shared caches may store the response, but once it becomes stale, they must check with the origin server before reusing it. |
| **`s-maxage`** | Like `must-revalidate`, but also specifies how long the shared cache can consider the response fresh. |

Conversely, the server can restrict caching to protect sensitive content:

| Directive | Behavior |
| --- | --- |
| **`private`** | Only the user's own browser may cache this response. Shared caches (proxies) must not store it. |
| **`no-store`** | No cache — neither the browser nor any proxy — should store this response. |

For example, a personalized dashboard might return:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Cache-Control: private, no-store
```

This tells every cache along the path: do not store this response. Only the user who requested it should see it.

---

[← Previous: HTTP Cookies](13-http-cookies.md) | [Next: Securing Web Traffic →](15-http-security.md)
