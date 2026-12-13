# Nginx Getting Started

**Nginx** (pronounced "engine x," stylized as NGINX or nginx) is a high-performance, open-source web server created by Igor Sysoev and publicly released in 2004. It is released under the 2-clause BSD license and is one of the most widely used web servers today.

> Nginx can also function as a reverse proxy, load balancer, and mail proxy. This guide focuses on Nginx as a **web server** to put the HTTP concepts from the earlier chapters into practice. Load balancing and other roles are outside the scope of this guide.

Nginx runs on a wide range of operating systems, including Windows, Linux, macOS, BSD, Solaris, AIX, and HP-UX.

## Installing Nginx with Docker

Make sure that Docker Engine is installed on your operating system. Docker is available on many platforms, including Windows, macOS, and Linux. See the [official Docker installation guide](https://docs.docker.com/engine/install/) for details.

> **Version used in this project:** All examples and configurations in this guide use Nginx **1.30.8**, the current stable release at the time of writing. Pinning a specific version ensures consistent, reproducible behavior across environments.

Use the `docker pull` command to download the Nginx image:

```bash
docker pull nginx:1.30.8
```

Other pull variants are also available:

- Pull the latest mainline version (not pinned — may change over time):

  ```bash
  docker pull nginx
  ```

- Pull a minimal Alpine-based version:

  ```bash
  docker pull nginx:1.30.8-alpine
  ```

    The `alpine` variants use Alpine Linux — a minimal Linux distribution popular for smaller Docker images.

Use the `docker run` command to start an Nginx container:

```bash
docker run --name my-nginx -d -p 8080:80 nginx:1.30.8
```

Note that the `-p 8080:80` flag forwards port 8080 on the host to port 80 inside the container.

Use the `docker ps` command to check if the `my-nginx` container is running:

```bash
docker ps
```

Access the Nginx web server by visiting http://localhost:8080.

<img src="../pics/nginx_start.jpg" alt="Nginx default welcome page" width="600">

### Default Startup Command (`daemon off`)

To check the default startup command (`CMD`) of the Nginx Docker image, use:

```bash
docker inspect nginx:1.30.8 | grep -A 5 '"Cmd"'
```

```text
        "Cmd": [
            "nginx",
            "-g",
            "daemon off;"
        ],
```

By default, Nginx runs as a background **daemon** — it starts up, forks a worker process, and then the original process exits. That behavior is fine on a regular server, but inside a Docker container the main process (PID 1) must stay running in the foreground. If it exits, Docker considers the container stopped. The `daemon off;` directive keeps Nginx in the foreground so the container stays alive.

## Nginx Configuration

### Main Configuration File (`nginx.conf`)

The main Nginx configuration file is located at `/etc/nginx/nginx.conf`.

It defines global settings, such as worker processes, logging, and default configurations.

```nginx
user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /run/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```

Note the `include /etc/nginx/conf.d/*.conf` directive — it loads additional configuration files from the `conf.d` directory. These files are used for site-specific configurations such as individual server blocks.

To verify which configurations are active, run:

```bash
nginx -T
```

This will output the entire configuration that Nginx is using, including all included files.

### Default Site Configuration (`default.conf`)

The default `/etc/nginx/conf.d/default.conf` looks like this (showing only the active directives):

```nginx
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}
```

The **root directory** is the location on the server's filesystem where Nginx looks for files to serve when handling requests for static content. It is defined using the `root` directive inside a `server` or `location` block.

In the official Nginx Docker image, the default root directory is `/usr/share/nginx/html`. On a native Debian/Ubuntu installation, it is typically `/var/www/html`.

## Nginx Container with Volume Mounts

A key limitation of the `my-nginx` container described above is that any changes made within the container will be lost if the container is removed. To address this, we can use a Docker volume to store website data externally on the host system.

On the host machine, create a directory to store website files:

```bash
cd ~
mkdir nginx_dir
cd nginx_dir/
```

Inside this directory, create the following files:

```text
nginx_dir/
│── index.html
│── default.conf
```

The `index.html` file serves as the main page of the Nginx web server:

```html
<!-- index.html -->

<!DOCTYPE html>
<html>
  <head>
  <title>Welcome!</title>
  </head>
  <body>
  <h1>Hello, World!</h1>
  <p>This is a simple Nginx web server.</p>
  </body>
</html>
```

The `default.conf` file contains the site configuration (this replaces the default server block inside the container):

```nginx
# default.conf

server {
    listen       80;
    server_name  localhost;

    root   /usr/share/nginx/html;
    index  index.html;
}
```

Start the `my-nginx` container and mount the newly created directory as a volume:

```bash
docker run --name my-nginx \
    -v $(pwd):/usr/share/nginx/html \
    -v $(pwd)/default.conf:/etc/nginx/conf.d/default.conf \
    -d -p 8080:80 \
    nginx:1.30.8
```

Access the Nginx web server by visiting http://localhost:8080.

<img src="../pics/nginx_custom.jpg" alt="Custom Nginx page served from volume mount" width="700">

Because the website files live on the host (not inside the container), you can now edit `index.html` or `default.conf` with any text editor and the changes persist even if the container is stopped or removed.

## Managing the Container

**Starting and stopping:**

| Task | Command |
| --- | --- |
| Stop the container | `docker stop my-nginx` |
| Start it again (files are still there) | `docker start my-nginx` |

**Applying configuration changes:**

| Task | Command |
| --- | --- |
| Reload Nginx config (no downtime) | `docker exec my-nginx nginx -s reload` |
| Restart the entire container | `docker restart my-nginx` |

> **Tip:** After editing `default.conf` on the host, run `docker exec my-nginx nginx -s reload` to apply the changes without downtime. After editing `index.html`, simply refresh the browser — Nginx reads the file from disk on each request, so no reload is needed.

**Removing the container:**

| Task | Command |
| --- | --- |
| Remove the container | `docker rm -f my-nginx` |

> **What happens to my files?** Your files in `~/nginx_dir/` are safe — they live on the host, not inside the container. You can recreate the container with the same `docker run` command above and everything will work exactly as before.

---

## Nginx Process Architecture

The `nginx.conf` shown above contains two directives — `worker_processes` and `worker_connections` — that control how Nginx handles traffic. To understand what they do, it helps to know how Nginx is structured internally.

### Master and Worker Processes

When Nginx starts, it creates two kinds of processes:

```text
                    ┌── Worker 1  (handles client connections)
Master process ─────┼── Worker 2  (handles client connections)
                    └── Worker 3  (handles client connections)
```

- **Master process** — The supervisor. It reads the configuration, opens the listening ports (such as port 80), and launches the workers. The master never handles client requests itself — it only manages the workers.

- **Worker processes** — The workhorses. Each worker accepts client connections, reads requests, serves files, and sends responses. Workers run independently of each other and each one can handle many connections at the same time.

Depending on the configuration, Nginx may also create auxiliary processes such as the **cache manager** and **cache loader** (used when disk-based caching is configured).

The master process is typically PID 1 in the official Nginx Docker container. When you need to control Nginx at runtime, you send commands to the master:

| Command | Signal | What happens |
| --- | --- | --- |
| `nginx -s reload` | SIGHUP | Start new workers with the updated configuration; old workers finish their current requests and exit gracefully. If the new configuration is invalid, Nginx keeps running with the old one. |
| `nginx -s stop` | SIGTERM | Shut down immediately |
| `nginx -s quit` | SIGQUIT | Finish serving current requests, then shut down |
| `nginx -s reopen` | SIGUSR1 | Reopen log files (useful after log rotation) |

#### How Many Workers?

The `worker_processes` directive controls the number of workers. Setting it to `auto` lets Nginx choose based on the number of detected CPUs:

```nginx
worker_processes  auto;
```

> **Note:** `auto` counts logical CPUs (hardware threads), not necessarily physical cores. A 4-core CPU with hyper-threading would create 8 workers. Container CPU limits can also affect the count.

By default, workers are **not** pinned to specific CPUs — the operating system decides where each worker runs. If you want to pin each worker to a CPU, add the `worker_cpu_affinity` directive:

```nginx
worker_processes  auto;
worker_cpu_affinity  auto;
```

#### How Do Workers Receive Connections?

The master process opens the listening sockets and the workers inherit them. Workers accept incoming connections directly — the master does not distribute traffic to them.

By default, all workers share the same listening sockets. The `reuseport` option creates a separate socket per worker, letting the operating system kernel balance incoming connections across them:

```nginx
server {
    listen 80 reuseport;
}
```

### Event-Driven Model

To understand why Nginx is fast, it helps to compare it with traditional web server designs.

**Traditional approach:** Some web server architectures dedicate a process or thread to each active connection. For example, Apache's `prefork` MPM (Multi-Processing Module) keeps a pool of processes, each handling one connection at a time. This is straightforward, but under high concurrency each process consumes memory and the CPU spends time switching between them.

> **Note:** Modern Apache (2.4+) typically defaults to the `event` MPM, which uses an event-driven model similar to Nginx. The `prefork` comparison above illustrates the traditional process-per-connection model that Nginx was designed to improve upon.

**Nginx approach:** Each worker runs a single-threaded **event loop**. Instead of dedicating itself to one connection, the worker juggles many connections at once.

<img src="../pics/nginx-event.png" alt="segment" width="600">

> **Analogy:** Think of a worker as a waiter in a restaurant. Instead of standing at one table waiting for the customer to decide, the waiter takes an order at table 1, checks if table 2's food is ready, seats a new customer at table 3, then comes back to table 1. One waiter can serve many tables by responding to whoever needs attention right now.

In technical terms, the event loop is a continuous cycle:

1. **Wait** for the operating system to signal that something is ready (e.g., "data arrived on a socket" or "a socket is ready to write")
2. **Process** each ready event — read the request, send the response, forward to a backend
3. **Move on** — if an operation cannot proceed immediately (e.g., the client hasn't sent all the data yet), the worker saves its place and handles other connections in the meantime

This is called **non-blocking I/O**. The worker asks the operating system (via mechanisms like `epoll` on Linux or `kqueue` on macOS/BSD) to notify it when any of its connections need attention. Between notifications, the worker handles other connections instead of sitting idle.

The result: a single worker can manage **thousands of concurrent connections** using very little memory — each connection is just a small data structure, not an entire process or thread. Multiple workers then run in parallel across CPUs, multiplying that capacity.

> **Note:** Network I/O is non-blocking, but certain operations — such as reading large files from disk — can still block the event loop. Nginx can use auxiliary [thread pools](https://nginx.org/en/docs/ngx_core_module.html#thread_pool) to offload such operations so the event loop stays responsive.

### `worker_connections`

The `worker_connections` directive sets the maximum number of simultaneous connections a single worker can hold open:

```nginx
events {
    worker_connections  1024;
}
```

> **Note:** The Nginx built-in default is 512. The value 1024 shown above comes from the packaged configuration in the official Docker image.

The theoretical maximum total connections is:

```text
max connections = worker_processes × worker_connections
```

For example, 4 workers × 1024 connections = 4,096 simultaneous connections.

In practice, the actual capacity may be lower due to operating system limits on open files (`worker_rlimit_nofile`), uneven distribution of connections among workers, and available system memory.

When Nginx acts as a reverse proxy, each actively proxied request uses **two** connection slots — one from the client to Nginx, and one from Nginx to the backend server. So the theoretical client capacity is roughly half:

```text
max clients (reverse proxy) ≈ worker_processes × worker_connections / 2
```

<img src="../pics/nginx-reverse.png" alt="Nginx reverse proxy connection slots" width="600">

> **Note:** Reverse proxying is outside the scope of this guide. For hands-on reverse proxy configuration, see [Web Infrastructure](https://github.com/ManiAm/web-infrastructure).

This is a simplified estimate. The actual number depends on the workload: when serving static files or cached responses, only the client-side connection is used. Keep-alive connections, HTTP/2 multiplexing, and connection reuse also affect the real capacity.

### Shared Memory Between Workers

Each worker process runs in its own memory space and maintains its own runtime state. For example, without shared configuration, each worker independently tracks its own connection counts and health-check results — they cannot see each other's data.

Some features need all workers to share a common view — for example, rate limiting needs a single counter that all workers update, not separate counters per worker. For this, Nginx provides **shared memory zones**: blocks of memory that all workers can read and write.

<img src="../pics/shared-memory.png" alt="segment" width="550">

Different Nginx modules use different directives to set up shared memory:

| Feature | Directive | What is shared |
| --- | --- | --- |
| Load balancing | `zone` | Backend server state (connections, health) |
| Request rate limiting | `limit_req_zone` | Request counts per client/key |
| Connection limiting | `limit_conn_zone` | Active connection counts per client/key |
| HTTP caching | `proxy_cache_path` (`keys_zone`) | Cache keys and metadata |
| TLS session caching | `ssl_session_cache` | TLS session data for resumption |

---

[← Previous: HTTP Entity Headers](19-http-entity-headers.md) | [Next: Nginx HTTP/1.1 Connections →](21-nginx-http1-connections.md)
