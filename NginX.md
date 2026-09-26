# How to Configure Nginx for CtrlNest

This guide describes how to configure **Nginx as a reverse proxy for CtrlNest**, while allowing Nginx to serve static files directly instead of passing them through Mojolicious.

The resulting setup is:

```text
Browser
   │
   ▼
 Nginx :80
   │
   ├── /img/     → CtrlNest/public/img/
   ├── /css/     → CtrlNest/public/css/
   ├── /js/      → CtrlNest/public/js/
   ├── /fonts/   → CtrlNest/public/fonts/
   │
   └── everything else
            │
            ▼
     Mojolicious :3000
```

> **Note:** HTTPS/HTTP2 is not covered here. This setup currently uses HTTP and a server IP address. HTTPS can be added later when a domain is configured.

---

## 1. Install Nginx

Update the package list and install Nginx:

```bash
sudo apt update
sudo apt install nginx
```

Check that Nginx is running:

```bash
sudo systemctl status nginx
```

From your own computer, open:

```text
http://YOUR_SERVER_IP
```

You should initially see the default Nginx welcome page.

---

## 2. Create the CtrlNest Nginx configuration

Create a new configuration file:

```bash
sudo nano /etc/nginx/sites-available/ctrl_nest
```

Use the following configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name YOUR_SERVER_IP;

    # Static files
    location /img/ {
        alias /home/ubuntu/ctrl_nest/public/img/;
    }

    location /css/ {
        alias /home/ubuntu/ctrl_nest/public/css/;
    }

    location /js/ {
        alias /home/ubuntu/ctrl_nest/public/js/;
    }

    location /fonts/ {
        alias /home/ubuntu/ctrl_nest/public/fonts/;
    }

    # Everything else is handled by Mojolicious
    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Replace:

```text
YOUR_SERVER_IP
```

with the public IP address of the server.

---

## 3. Enable the CtrlNest site

Create a symbolic link to the configuration:

```bash
sudo ln -s /etc/nginx/sites-available/ctrl_nest \
    /etc/nginx/sites-enabled/ctrl_nest
```

Remove the default Nginx site:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

Test the Nginx configuration:

```bash
sudo nginx -t
```

A successful test should show:

```text
syntax is ok
test is successful
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

CtrlNest should now be accessible at:

```text
http://YOUR_SERVER_IP
```

---

## 4. Allow Nginx to access the CtrlNest `public` directory

Nginx normally runs as the `www-data` user.

If the CtrlNest project is located inside `/home/ubuntu`, Nginx needs permission to **traverse** the `/home/ubuntu` directory before it can reach the application's `public` directory.

Grant traverse permission:

```bash
sudo chmod o+x /home/ubuntu
```

This does **not** give other users permission to read or list the contents of `/home/ubuntu`.

For example:

```text
drwxr-x--x /home/ubuntu
```

The important part is the final `x`.

For directories:

* `r` = list contents
* `w` = create/delete files
* `x` = traverse/access the directory

The `x` permission is therefore enough for Nginx to reach:

```text
/home/ubuntu/ctrl_nest/public/
```

provided the directories below it are already accessible.

---

## 5. Verify that Nginx serves static files

Make sure Mojolicious is running and test a static file:

```bash
curl -I http://YOUR_SERVER_IP/img/logo.png
```

You should receive:

```text
HTTP/1.1 200 OK
Server: nginx/...
Content-Type: image/png
```

To verify that the static request does not depend on Mojolicious, stop the Mojolicious application and repeat the request:

```bash
curl -I http://YOUR_SERVER_IP/img/logo.png
```

The static file should still return `200 OK`.

A normal application request, however:

```bash
curl -I http://YOUR_SERVER_IP/
```

should fail with `502 Bad Gateway` while Mojolicious is stopped.

This confirms that:

```text
/img/logo.png → Nginx → filesystem
```

while:

```text
/ → Nginx → Mojolicious
```

---

## 6. Adding additional static directories

If another directory needs to be served directly by Nginx, add another `location` block.

For example:

```nginx
location /downloads/ {
    alias /home/ubuntu/ctrl_nest/public/downloads/;
}
```

Remember to include the trailing `/` on both the `location` and `alias` paths.

After modifying the configuration:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## Future configuration

When a domain is configured, HTTPS should be added to Nginx. Nginx can then handle:

* TLS/HTTPS
* HTTP/2
* Static files
* Reverse proxying to Mojolicious
* Browser caching for static assets

Mojolicious can remain responsible for the application itself while Nginx handles the web-server responsibilities.
