# HTTP Tunneling

The previous chapters covered [intermediaries and forward proxies](09-http-intermediaries.md) and [HTTP caching](10-http-caching.md). This chapter focuses on **HTTP tunneling** — a technique that uses HTTP to establish or carry a communication channel through which other protocol traffic can be transported.

## Overview

Sometimes a client needs to send non-HTTP traffic — such as HTTPS or Telnet — through a network that only allows HTTP. HTTP tunneling solves this by creating a logical **tunnel** through which such traffic can travel using HTTP infrastructure. There are two common approaches:

- **CONNECT-based tunneling** — HTTP is used to *establish* a tunnel. After setup, the intermediary relays raw bytes between the endpoints without any HTTP framing. This is the standard mechanism for HTTPS through a forward proxy.

- **HTTP encapsulation-based tunneling** — data is embedded inside HTTP request and response bodies and extracted by the receiving endpoint. HTTP message structure is maintained throughout.

> **Note:** Tunneling does not imply encryption. When CONNECT is used for HTTPS, the encryption is provided by TLS negotiated within the tunnel — the tunnel itself is unencrypted.

## CONNECT-Based Tunneling

The `CONNECT` method asks a proxy to open a TCP connection to a destination server and then step aside, relaying bytes in both directions without interpreting them. This allows the client to negotiate TLS directly with the destination, preserving end-to-end encryption without requiring the proxy to decrypt the traffic.

The process works as follows:

1. The client sends a `CONNECT` request to the proxy, specifying the target host and port:

   ```
   CONNECT www.example.com:443 HTTP/1.1
   Host: www.example.com:443
   ```

2. If the proxy allows the connection, it opens a TCP connection to the specified host and port, then responds with a success status:

   ```
   HTTP/1.1 200 Connection Established
   ```

   The response contains only headers — no message body. The tunnel begins immediately after the blank line that terminates the response headers.

3. The client and destination server negotiate a TLS session and exchange encrypted data through the tunnel.

   The proxy can observe connection metadata — the destination hostname, port, traffic volume, and timing — as well as unencrypted portions of the TLS handshake (such as the SNI in the ClientHello). However, it cannot decrypt the application data unless it performs TLS interception.

<img src="../pics/http-connect-method-new.png" alt="HTTPS through a forward proxy using the CONNECT method" width="600">

> **Note:** Not all proxy servers support the `CONNECT` method. Some restrict it to port 443 only to prevent misuse.

### HTTP Version Differences

In **HTTP/1.1**, a successful `CONNECT` converts the entire TCP connection into a tunnel. No further HTTP requests can be sent on that connection.

In **HTTP/2** and **HTTP/3**, `CONNECT` establishes a tunnel over an individual stream, with tunneled bytes transported in DATA frames. Other streams on the same connection continue carrying regular HTTP requests and responses.

> **Note:** UDP proxying through HTTP was standardized separately in [RFC 9298](https://www.rfc-editor.org/rfc/rfc9298) as part of the MASQUE framework, using an extended CONNECT mechanism. The `CONNECT` method described above establishes TCP tunnels only.



## HTTP Encapsulation-Based Tunneling

When no CONNECT-capable proxy is available, dedicated tunneling tools can embed non-HTTP traffic inside HTTP request and response bodies. Consider a network where a firewall blocks all Telnet traffic but allows HTTP:

<img src="../pics/http-tunnel-through-a-firewall.png" alt="HTTP tunnel through a firewall" width="650">

Tools like [httptunnel](https://github.com/larsbrinkhoff/httptunnel) create a bidirectional tunnel using two components:

- **htc** (HTTP tunnel client) — listens on a local port and forwards traffic to the tunnel server using HTTP `GET` and `POST` requests.
- **hts** (HTTP tunnel server) — receives the HTTP requests, extracts the tunneled data, and forwards it to the destination.

For example, to tunnel Telnet traffic through the firewall:

**On the tunnel server (S1):**

```bash
hts -F <telnet-server-ip>:23 80
```

This listens on port 80 (HTTP) and forwards extracted data to the Telnet server on port 23.

**On the tunnel client (A3):**

```bash
htc -F 1200 <S1-ip>:80
```

This listens on local port 1200 and tunnels traffic to S1 on port 80.

**Connect through the tunnel:**

```bash
telnet localhost 1200
```

The tunneled data is carried inside HTTP messages over a TCP connection to port 80. A firewall that permits HTTP traffic on this port may allow the connection to pass. However, application-aware firewalls and deep packet inspection systems may detect or block such tunneling. Plain HTTP does not encrypt the tunneled data.

<img src="../pics/captured-traffic-between-http-tunnel-client-and-http-tunnel.png" alt="Captured traffic between HTTP tunnel client and server" width="559">

The captured traffic above shows HTTP exchanges between the tunnel client and server. The tunneled data is transported inside HTTP message bodies, providing a logical bidirectional byte stream over standard HTTP.

> **Security note:** HTTP tunneling is a legitimate technique (HTTPS through proxies relies on it), but it can also be exploited to bypass security controls. Network administrators may deploy deep packet inspection, restrict the `CONNECT` method, or use application-aware firewalls to mitigate this risk.

## References

| **Specification** | **Description** |
| --- | --- |
| [RFC 9110, §3.7](https://www.rfc-editor.org/rfc/rfc9110#section-3.7) | HTTP intermediaries (proxies, gateways, tunnels) |
| [RFC 9110, §9.3.6](https://www.rfc-editor.org/rfc/rfc9110#section-9.3.6) | The CONNECT method |
| [RFC 9112, §6.3](https://www.rfc-editor.org/rfc/rfc9112#section-6.3) | HTTP/1.1 message body length and CONNECT |
| [RFC 9113, §8.5](https://www.rfc-editor.org/rfc/rfc9113#section-8.5) | CONNECT in HTTP/2 |
| [RFC 9114, §4.4](https://www.rfc-editor.org/rfc/rfc9114#section-4.4) | CONNECT in HTTP/3 |
| [RFC 9298](https://www.rfc-editor.org/rfc/rfc9298) | UDP proxying through HTTP (MASQUE) |

---

[← Previous: HTTP Caching](10-http-caching.md) | [Next: URL Redirection →](12-http-redirection.md)
