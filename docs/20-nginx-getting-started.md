# Nginx

**Nginx** (pronounced "engine x," stylized as NGINX or nginx) is a high-performance, open-source web server created by Igor Sysoev and publicly released in 2004. It is released under the 2-clause BSD license and is one of the most widely used web servers today.

> Nginx can also function as a reverse proxy, load balancer, and mail proxy. This guide focuses on Nginx as a **web server** to put the HTTP concepts from the earlier chapters into practice. Load balancing and other roles are outside the scope of this guide.

Nginx runs on a wide range of operating systems, including Windows, Linux, macOS, BSD, Solaris, AIX, and HP-UX.

## Installing Nginx

There are several ways to install Nginx on Ubuntu, depending on your requirements and how you want to manage updates.

- Install Nginx from Source (Custom Build)
- Install Nginx from the Official Nginx Repository
- Install Nginx from Ubuntu's Default Repository (APT)
- Install Nginx using Snap
- Install Nginx using Docker

We will install Nginx using Docker.

## Installing Nginx on Docker

Make sure that Docker Engine is installed on your operating system. Docker is available on many platforms, including Windows, macOS, and Linux. See the [official Docker installation guide](https://docs.docker.com/engine/install/) for details.

> **Version used in this project:** All examples and configurations in this guide use Nginx **1.30.8**, the current stable release at the time of writing. Pinning a specific version ensures consistent, reproducible behavior across environments.

Use the `docker pull` command to download the Nginx image:

    docker pull nginx:1.30.8

Other pull variants are also available:

- Pull the latest mainline version (not pinned — may change over time):

      $ docker pull nginx

- Pull a minimal Alpine-based version:

      $ docker pull nginx:1.30.8-alpine

    The `alpine` variants use Alpine Linux — a minimal Linux distribution popular for smaller Docker images.

Use the `docker run` command to start an Nginx container:

    docker run --name my-nginx -d -p 8080:80 nginx:1.30.8

Note that the `-p 8080:80` flag forwards port 8080 on the host to port 80 inside the container.

Use the `docker ps` command to check if the `my-nginx` container is running:

    docker ps

Access the Nginx web server by visiting http://localhost:8080.

<img src="../pics/nginx_start.jpg" alt="segment" width="600">

### Default Startup Command (`daemon off`)

To check the default startup command (`CMD`) of the Nginx Docker image, use:

    docker inspect nginx:1.30.8 | grep -A 5 '"Cmd"'

            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],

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

Note the `include /etc/nginx/conf.d/*.conf` directive — it loads additional configuration files from the `conf.d` directory. These files are used for site-specific configurations such as individual domains, reverse proxy setups, and more.

To verify which configurations are active, run:

    nginx -T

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

The **root directory** is the location on the server's filesystem where Nginx looks for files to serve when handling requests for static content. It is defined using the `root` directive inside a `server` or `location` block in the Nginx configuration file.

The default root directory varies by system but is commonly:

- Debian/Ubuntu: `/var/www/html`
- CentOS/RHEL: `/usr/share/nginx/html`

## Nginx Container with Volume Mounts

A key limitation of the `my-nginx` container described above is that any changes made within the container will be lost if the container is removed. To address this, we can use a Docker volume to store website data externally on the host system.

On the host machine, create a directory to store website files:

    cd ~
    mkdir nginx_dir
    cd nginx_dir/

Inside this directory, create the following files:

    nginx_dir/
    │── index.html
    │── nginx.conf

The `index.html` file serves as the main page of the Nginx web server:

    nano index.html

```html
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

The `nginx.conf` file contains the Nginx site configuration:

```nginx
# nginx.conf

server {
listen       80;
server_name  localhost;

root   /usr/share/nginx/html;
index  index.html;
}
```

Start the `my-nginx` container and mount the newly created directory as a volume:

    docker run --name my-nginx \
        -v $(pwd):/usr/share/nginx/html \
        -v $(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf \
        -d -p 8080:80 \
        nginx:1.30.8

Access the Nginx web server by visiting http://localhost:8080.

<img src="../pics/nginx_custom.jpg" alt="segment" width="700">

Because the website files live on the host (not inside the container), you can now edit `index.html` or `nginx.conf` with any text editor and the changes persist even if the container is stopped or removed.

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

> **Tip:** After editing `nginx.conf` on the host, run `docker exec my-nginx nginx -s reload` to apply the changes without downtime. After editing `index.html`, simply refresh the browser — Nginx reads the file from disk on each request, so no reload is needed.

**Removing the container:**

| Task | Command |
| --- | --- |
| Remove the container | `docker rm -f my-nginx` |

> **What happens to my files?** Your files in `~/nginx_dir/` are safe — they live on the host, not inside the container. You can recreate the container with the same `docker run` command above and everything will work exactly as before.

---

[← Previous: HTTP Entity Headers](19-http-entity-headers.md) | [Next: Nginx HTTP/1.1 Connections →](21-nginx-http1-connections.md)

