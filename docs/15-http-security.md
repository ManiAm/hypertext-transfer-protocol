# Securing Web Traffic

## Security Layers

Security can be applied at different layers of the network stack. The diagram below shows four common approaches:

<img src="../pics/layers-security.png" alt="Security at different layers of the network stack" width="900">

| Layer           | Example          | Scope |
| --------------- | ---------------- | ----- |
| **Application** | S/MIME, Kerberos | Protects application-specific messages or data, rather than securing the entire communication channel |
| **Transport**   | TLS              | Secures the channel between application and transport — the dominant approach for the web |
| **Network**     | IPsec            | Protects selected IP traffic between hosts or security gateways — generally transparent to applications |
| **Data link**   | MACsec           | Encrypts traffic on a single physical or logical link — does not extend beyond that link |

> **Note:** TLS is conventionally described as transport-level security in this classification, although TLS over TCP technically operates above the transport layer. IPsec uses security policies to determine which traffic is protected, bypassed, or discarded, and can provide integrity and authentication without necessarily providing encryption.


## Where Does HTTP Fit?

HTTP was originally designed to carry academic documents, but today it transports sensitive data — login credentials, financial transactions, medical records. The HTTP standard defines two [authentication schemes](14-http-authentication.md) (Basic and Digest) for verifying the client's identity, but provides no built-in encryption, integrity protection, or server identity verification.

To close this gap, the web relies on **TLS (Transport Layer Security)** — a protocol that sits beneath HTTP and secures the communication channel. HTTP over TLS is called **HTTPS**.


## TLS: The Security Layer for the Web

For HTTP/1.1 and HTTP/2, TLS operates between HTTP and TCP. HTTP/3 uses QUIC, which integrates TLS 1.3 to provide equivalent security services over UDP.

When a browser connects to `https://example.com`, TLS provides three services:

1. **Confidentiality** — HTTP requests and responses — including headers, cookies, and message bodies — are encrypted in transit, preventing network eavesdroppers from reading their contents. Network-level metadata such as IP addresses and packet timing remains visible.

2. **Data integrity** — TLS uses cryptographic integrity protection to detect unauthorized modifications to protected data in transit. If verification fails, the affected data is rejected.

3. **Server authentication** — In a typical TLS handshake, the server presents a digital certificate and proves possession of the corresponding private key. The browser validates the certificate chain against its trusted Certificate Authorities and verifies that the certificate matches the requested hostname. This helps prevent server impersonation.

### Client Authentication

TLS also supports **client certificate authentication**, where the server verifies the client's identity using a digital certificate. When both the client and server authenticate each other using certificates, this is commonly known as **mutual TLS (mTLS)**. Client certificate authentication is optional and uncommon in typical public web browsing — it is more commonly used in enterprise systems, APIs, and service-to-service communication.

Most websites instead authenticate users at the application level — through login forms, session cookies, authentication tokens, or HTTP authentication schemes such as Basic and Digest.


## How TLS Relates to HTTP Authentication

Earlier chapters introduced two HTTP authentication schemes:

- [**Basic authentication**](14-http-authentication.md#basic-authentication) — the client sends the username and password encoded together using Base64.
- [**Digest authentication**](14-http-authentication.md#digest-authentication) — the client proves it knows the password by sending a computed challenge-response digest.

Both schemes operate at the HTTP (application) layer — they verify *who the client is*. TLS operates at a lower layer — it *encrypts the connection* and verifies *who the server is*. These solve different problems:

| Layer | What it does | Provided by |
| --- | --- | --- |
| **Transport security** | Provides confidentiality, integrity, server authentication, and optional client authentication | TLS (used by HTTPS) |
| **Application** | Authenticates users or application identities and establishes authenticated sessions | Basic, Digest, login forms, session cookies, tokens |

These layers address different but complementary security needs. Without TLS, Basic authentication exposes credentials to network eavesdroppers, and even Digest authentication is vulnerable to offline password guessing from captured exchanges. TLS protects the communication channel, while application-level authentication establishes the identity of the user or application making the request.

For hands-on HTTPS configuration, see [Nginx HTTPS](29-nginx-https.md).

---

[← Previous: HTTP Authentication](14-http-authentication.md) | [Next: HTTP General Headers →](16-http-general-headers.md)
