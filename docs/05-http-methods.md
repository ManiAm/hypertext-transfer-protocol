# HTTP Methods

The [previous chapter](04-http-messages.md) described the structure of HTTP messages. Every HTTP request specifies a **method** — a case-sensitive token that indicates the intended operation on the target resource. HTTP methods are sometimes informally called **HTTP verbs** in web development, though the specification does not use that term.

> **Note:** The term "verbs" in this context is unrelated to the "verbs" used in [RDMA (Remote Direct Memory Access)](https://github.com/ManiAm/RDMA-Primer/blob/master/docs/01_README_RDMA.md#core-mechanisms-behind-rdma-performance) networking. RDMA verbs are low-level operations for direct memory access between machines, while HTTP verbs are simply another name for HTTP methods.

## Overview

The following table lists the HTTP methods covered in this chapter. The core methods are defined in RFC 9110. **Extension methods** are defined in separate RFCs and extend HTTP's capabilities beyond the original specification:

|                    | **Method** | **Description** | **Request Body** | **Response Body** |
| ------------------ | ---------- | --- | --- | --- |
| **Retrieval**      | `GET`      | Retrieve a representation of a resource | Discouraged | Allowed |
|                    | `HEAD`     | Retrieve metadata without response content | Discouraged | Prohibited |
|                    | `QUERY`    | Perform a safe, idempotent query with request content | Expected | Allowed |
| **Modification**   | `POST`     | Submit data for resource-specific processing | Expected | Allowed |
|                    | `PUT`      | Create or replace the state of a resource | Expected | Allowed |
|                    | `PATCH`    | Apply modifications to a resource | Expected | Allowed |
|                    | `DELETE`   | Remove the resource's current URI association | Discouraged | Allowed |
| **Infrastructure** | `OPTIONS`  | Discover communication options for a resource | Optional | Allowed |
|                    | `TRACE`    | Perform a diagnostic loop-back test | Prohibited | Allowed |
|                    | `CONNECT`  | Establish a tunnel to the destination server | Prohibited | Tunnel data only |

> **Note:** *Discouraged* means the request body has no generally defined semantics for that method. *Expected* means the method normally requires a body. *Prohibited* means the specification forbids a body. Response bodies also depend on the status code — for example, `204 No Content` and `304 Not Modified` responses never carry a body.

> **Note:** Other extension methods exist for specialized purposes, including WebDAV methods such as `COPY`, `MOVE`, and `LOCK` (RFC 4918) for remote file management. These are outside the scope of this series.



## Retrieval Methods

### GET

The `GET` method requests that the server return a representation of the specified resource. It is the most common request type and accounts for the majority of HTTP traffic. When you enter a URL in a browser or click a hyperlink, the browser typically sends a `GET` request. If the server can locate the resource, it returns a representation in the response body. If not, it returns an error status code (such as `404 Not Found`).

<img src="../pics/example-get.png" alt="segment" width="600">

Two variations are defined by specific request headers:

- **Conditional GET** — includes headers such as `If-Modified-Since` or `If-None-Match`. If the cached representation is still valid, the server can return `304 Not Modified` without transferring content again.

- **Partial GET** — includes the `Range` header, requesting only a portion of a representation. If the server honors the request, it returns `206 Partial Content`. The server may also ignore the `Range` header and return the complete representation.

These headers are covered in [HTTP Request Headers](17-http-request-headers.md).

### HEAD

The `HEAD` method has the same semantics as `GET`, except that the server must not send response content. The server should return the same headers that an equivalent `GET` request would produce, but it may omit headers whose values are determined only during content generation. This allows clients to retrieve metadata — such as `Content-Type`, `Content-Length`, `ETag`, and `Last-Modified` — without downloading the representation itself.

<img src="../pics/example-head.png" alt="segment" width="650">

Common uses include:

- Checking whether a resource exists (without downloading it).
- Retrieving metadata such as the resource's size or last-modified date.
- Validating cached copies of a resource.

## Modification Methods

### POST

The `POST` method sends data to the server for processing. The data is carried in the request body — think of it as filling out a form and clicking "Submit." What the server does with that data depends on the resource:

| **Request** | **What happens** |
| --- | --- |
| `POST /users` | Create a new user |
| `POST /login` | Log in with a username and password |
| `POST /search` | Run a search query |
| `POST /orders/42/cancel` | Cancel order #42 |

> In a `POST`, the URL identifies the resource that will *process* the data, not the resource being created.

For example, `POST /users` tells the server "process this new user data." The server then creates the user and assigns it a URL like `/users/42`. The client does not choose that URL — the server does.

The diagram shows the client sending a `POST /users` request with a JSON body containing a name and email. The server creates the user, responds with `201 Created`, and returns the new URL (`/users/42`) in the `Location` header.

<img src="../pics/example-post.png" alt="POST /users: client sends user data, server creates the resource and assigns /users/42" width="650">

### PUT

The `PUT` method creates or replaces a resource at a specific URL. The client sends the complete resource in the request body and tells the server exactly *where* to store it:

- If a resource already exists at that URL → it is replaced entirely.
- If nothing exists at that URL → the server may create it.

The diagram shows the client sending a `PUT /users/42` request with the full user data. The server either creates the resource at `/users/42` if it doesn't exist, or replaces it entirely if it does.

<img src="../pics/example-put.png" alt="PUT /users/42: client specifies the exact URL and sends the full resource" width="650">

> With `PUT`, the client chooses the URL. With `POST`, the server chooses it.

```text
PUT  /users/42   → "Store this user data at /users/42"
POST /users      → "Create a new user; you decide the URL"
```

> `PUT` is idempotent — sending the same `PUT` request multiple times always produces the same resource state. The server's response may differ (e.g., `201 Created` the first time, `204 No Content` after that), but the end result is the same.

### DELETE

The `DELETE` method asks the server to remove a resource. For example, `DELETE /users/42` tells the server to delete user #42. After deletion, a `GET /users/42` request would typically return `404 Not Found` or `410 Gone`.

What happens behind the scenes depends on the server — the data may be permanently erased, moved to an archive, or simply flagged as deleted. The client only knows the resource is no longer accessible at that URL.

> `DELETE` is idempotent — deleting the same resource twice has the same end result (the resource is gone). The server's response may change (`204 No Content` the first time, `404 Not Found` after that), but the resource state stays the same.

## Infrastructure Methods

### OPTIONS

The `OPTIONS` method asks the server "what can I do with this resource?" The server responds with the `Allow` header listing the permitted methods:

```http
OPTIONS /users HTTP/1.1
Host: example.com
```

```http
HTTP/1.1 204 No Content
Allow: GET, HEAD, POST, OPTIONS
```

In this example, the server tells the client that `/users` supports `GET`, `HEAD`, `POST`, and `OPTIONS` — but not `PUT` or `DELETE`. If the request target is an asterisk (`*`) instead of a specific path, the query applies to the server as a whole.

`OPTIONS` is also used automatically by browsers for **CORS preflight requests** (Cross-Origin Resource Sharing). When a web page on one domain (e.g., `app.example.com`) tries to call an API on a different domain (e.g., `api.example.com`), the browser first sends an `OPTIONS` request to check whether the cross-origin request is allowed before sending the actual request.

### TRACE

The `TRACE` method is a diagnostic tool. The client sends a request, and the server echoes it back exactly as it received it. This lets the client see whether any intermediate servers (such as proxies) modified the request along the way — for example, by adding or changing headers. Think of it like sending a letter and asking the recipient to photocopy it and send it back, so you can check if anyone opened and altered it in transit.

> **Note:** `TRACE` can expose sensitive request information if improperly implemented. Because of security concerns, including historical **cross-site tracing** (XST) attacks, `TRACE` is often disabled in production environments.

### CONNECT

The `CONNECT` method asks a proxy server to open a direct tunnel to a destination server. This is primarily used when a client behind an HTTP proxy needs to establish a secure (HTTPS) connection. The process works in two steps:

1. The client sends `CONNECT example.com:443` to the proxy.

2. The proxy opens a TCP connection to `example.com:443` and from that point simply relays data back and forth — it does not inspect or modify the traffic.

> `CONNECT` is covered in more detail in [HTTP Tunneling](11-http-tunneling.md).

## Extension Methods

The core HTTP methods above are all defined in RFC 9110. HTTP is designed to be extensible — additional methods can be standardized in separate RFCs and registered in the [IANA HTTP Method Registry](https://www.iana.org/assignments/http-parameters/http-parameters.xhtml). These are called **extension methods**. They use the same message format and travel over the same connections as core methods.

### PATCH

The `PATCH` method (defined in RFC 5789, 2010) updates *part* of a resource without replacing the whole thing. With `PUT`, you send the entire resource — even the fields that haven't changed. With `PATCH`, you send only what needs to change:

```text
PUT  /users/42  → {"name": "Alice", "email": "alice@new.com"}   (full replacement)
PATCH /users/42 → {"email": "alice@new.com"}                    (only the email changes)
```

The request body in a `PATCH` is called a **patch document**. Its format depends on the media type. Two common formats are:

- **JSON Merge Patch** (RFC 7396) — send a partial JSON object with only the fields to update. This is the simpler and more intuitive format.
- **JSON Patch** (RFC 6902) — send a list of explicit operations (`add`, `remove`, `replace`, etc.). This is more powerful but more verbose.

`PATCH` is not inherently idempotent, although individual operations can be designed to be. `PATCH` is widely deployed and supported by all major HTTP libraries and frameworks.

### QUERY

The `QUERY` method (defined in RFC 10008, June 2026) provides a standardized way to perform read-only queries that carry input in the request body, rather than encoding everything in the URL. Before `QUERY`, there were only two ways to send search criteria to a server:

- **`GET` with a query string** — simple queries like `GET /products?category=electronics&limit=10` work well, but URLs have length limits. As queries grow more complex (nested filters, multiple conditions, large payloads), they become impractical to encode in a URL.

- **`POST` with a body** — handles complex queries easily, but `POST` is not safe or idempotent. This means caches won't store the response, and clients cannot freely retry after a network failure.

`QUERY` solves both problems: it carries search criteria in the request body (like `POST`) but is **safe and idempotent** (like `GET`). This means responses can be cached, clients can safely retry failed requests, and intermediaries know the request does not change anything on the server.

The diagram shows a client querying for electronics products. The server returns the matching items in the response body — just like a `GET`, but with a structured request body instead of a query string.

<img src="../pics/example-query.png" alt="QUERY method: client sends a JSON query, server returns matching products" width="650">

> As a recently standardized method, `QUERY` is not yet widely deployed.


## Safe and Idempotent Methods

The HTTP standard defines two properties that classify methods based on their impact on the server: **safety** and **idempotency**.

### Safe Methods

A method is **safe** if it only reads data and does not ask the server to change anything. Think of it as "just looking". Because safe methods don't change resources, automated tools like web crawlers and link checkers can use them freely.

> Safe methods include `GET`, `HEAD`, `OPTIONS`, `TRACE`, and `QUERY`.

> The server may still produce incidental side effects — such as writing to a log file or updating a visit counter — but these are not part of what the client requested.

### Idempotent Methods

A method is **idempotent** if sending the same request once or multiple times produces the same end result on the server. The response may differ, but the resource state stays the same.

For example, `DELETE /users/42`:
- **First time** → user is deleted, server responds `204 No Content`
- **Second time** → user is already gone, server responds `404 Not Found`
- **Resource state is identical** after both requests — the user is gone either way.

This property is important for reliability: if a network failure occurs and the client doesn't know whether the server received the request, it can safely retry an idempotent method (see [Connection Termination](03-http-connections.md#connection-termination)).

> All safe methods are automatically idempotent (reading doesn't change anything). `PUT` and `DELETE` are also idempotent.

`POST`, `PATCH`, and `CONNECT` are **not** safe or idempotent. For example, sending `POST /users` twice might create two users.

The following table summarizes the safety and idempotency of each method:

| **Method** | **Safe** | **Idempotent** |
| --- | --- | --- |
| `GET` | Yes | Yes |
| `HEAD` | Yes | Yes |
| `QUERY` | Yes | Yes |
| `POST` | No | No |
| `PUT` | No | Yes |
| `PATCH` | No | No |
| `DELETE` | No | Yes |
| `OPTIONS` | Yes | Yes |
| `TRACE` | Yes | Yes |
| `CONNECT` | No | No |

> **Note:** These properties describe the *intended* behavior defined by the HTTP specification. A poorly implemented server could make a `GET` request modify data, but that would violate the protocol's design. Clients and intermediaries rely on these properties — for example, browsers warn users before resubmitting a `POST` request:

<img src="../pics/page-refresh-and-post.png" alt="Browser warning when resubmitting a POST request" width="445">

---

[← Previous: HTTP Messages](04-http-messages.md) | [Next: HTTP Status Codes →](06-http-status-codes.md)
