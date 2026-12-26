+++
title = "How to Deploy a Next.js App to a VPS with Nginx and PM2"
date = 2026-12-26
lastmod = 2026-12-26
draft = false
slug = "deploy-nextjs-app-to-vps"
description = "A simple step-by-step guide to deploying a Next.js app on your own VPS using Node.js, PM2, and Nginx, served from your server's IP address."
tags = ["nextjs", "vps", "nginx", "devops", "tutorial"]
featured = false
author = "Vishal Bhoriwal"
+++

Vercel is the easiest way to deploy a Next.js app, but it isn't the only way. A **VPS (Virtual Private Server)** gives you a fixed monthly price and full control over your server.

In this guide, you'll deploy a Next.js app to a fresh Ubuntu VPS using:

* **Node.js** to run the app
* **PM2** to keep it running and restart it after a reboot
* **Nginx** to serve it on port 80

We'll use the server's **IP address**, so you don't need a domain. At the end, there's a short section on adding a domain and HTTPS later.

```
Browser ──► Nginx (port 80) ──► Next.js (localhost:3000, managed by PM2)
```

---

## Prerequisites

* A VPS running **Ubuntu 22.04 or 24.04** (Linode, DigitalOcean, Hetzner, or any other provider)
* SSH access to the server as `root` (only for the first step)
* A Next.js app in a GitHub repository

Throughout this guide, replace `YOUR_SERVER_IP` with your VPS's public IP address, and `myapp` with your app's name.

---

## Step 1: Create a Non-Root User

Running everything as `root` is risky, so we'll create a regular user with `sudo` access. Connect to your server as root:

```bash
ssh root@YOUR_SERVER_IP
```

Create the user and give it `sudo` access:

```bash
adduser deploy
usermod -aG sudo deploy
```

`adduser` asks you to set a password and a few optional details. You can press Enter to skip the details.

Copy your SSH key to the new user so you can log in without a password:

```bash
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy
```

Now open a **new terminal** on your computer and log in as the new user:

```bash
ssh deploy@YOUR_SERVER_IP
sudo whoami
```

The second command asks for the password you just set and should print `root`. If it does, you can close the root session. From now on, run every command as `deploy`.

---

## Step 2: Install Everything on the Server

Update the system and install Nginx and git:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx git curl
```

Install Node.js 22 (recent versions of Next.js need Node 20.9 or newer):

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

Install **PM2**, a process manager that keeps your app running in the background:

```bash
sudo npm install -g pm2
```

Check that everything is installed:

```bash
node -v
nginx -v
pm2 -v
```

---

## Step 3: Set Up the Firewall

You need to open the web ports in two places: the firewall on the server (UFW), and your provider's cloud firewall.

### Server firewall (UFW)

Nginx added a few UFW profiles when you installed it. Allow SSH and web traffic, then turn the firewall on:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

`OpenSSH` keeps port 22 open so you don't lock yourself out. `Nginx Full` opens ports 80 (HTTP) and 443 (HTTPS). Always allow SSH **before** running `ufw enable`.

Type `y` when UFW warns that enabling it may disrupt SSH connections. Your current session stays connected. Then check the rules:

```bash
sudo ufw status
```

You should see `OpenSSH` and `Nginx Full` listed as `ALLOW`.

> If UFW says it can't find the `Nginx Full` profile, Nginx isn't installed yet. Finish Step 2 first, or open the ports directly with `sudo ufw allow 80/tcp` and `sudo ufw allow 443/tcp`.

### Cloud firewall

Open `http://YOUR_SERVER_IP` in your browser. You should see the default Nginx welcome page.

If the page doesn't load, but SSH works, your provider is probably blocking the ports with a **cloud firewall**. Linode, DigitalOcean, AWS, and Hetzner all have one in their dashboards, separate from UFW. Add inbound rules to allow:

| Protocol | Port |
| :--- | :--- |
| TCP | 80 |
| TCP | 443 |

Keep port 22 open so you can still connect over SSH. Port 443 isn't needed until you add HTTPS, but it's easiest to open it now.

---

## Step 4: Clone and Build the App

On the server, clone your repository:

```bash
sudo mkdir -p /var/www
sudo chown deploy:deploy /var/www
cd /var/www
git clone https://github.com/your-username/myapp.git
cd myapp
```

Install dependencies and build:

```bash
npm ci
npm run build
```

If your app uses environment variables, create a `.env.production` file in the project folder **before** building. Next.js loads it automatically.

> A small VPS (1 GB of RAM) can run out of memory during the build and kill it. If that happens, add swap space and build again:
>
> ```bash
> sudo fallocate -l 2G /swapfile
> sudo chmod 600 /swapfile
> sudo mkswap /swapfile
> sudo swapon /swapfile
> echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
> ```

---

## Step 5: Run the App with PM2

Start the app:

```bash
pm2 start npm --name myapp -- start
pm2 status
```

This runs `npm start` (which is `next start`) in the background on port 3000. Check that it responds:

```bash
curl -I http://127.0.0.1:3000
```

You should see `HTTP/1.1 200 OK`.

Make PM2 start your app again after a reboot:

```bash
pm2 startup
```

PM2 prints a command that starts with `sudo env PATH=...`. Copy that command, run it, then save the process list:

```bash
pm2 save
```

---

## Step 6: Point Nginx at Your App

Open the default Nginx site:

```bash
sudo vim /etc/nginx/sites-available/default
```

Delete everything in the file (in vim, press `Esc`, then type `:%d` and press Enter), then press `i` and paste:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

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

Press `Esc`, then type `:wq` to save and quit.

Test the config and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Open `http://YOUR_SERVER_IP` in your browser. Your Next.js app is live.

---

## Redeploying After Changes

When you push new code, run these commands on the server:

```bash
cd /var/www/myapp
git pull
npm ci
npm run build
pm2 restart myapp
```

---

## Adding a Domain and HTTPS Later

Everything above works on a bare IP. Plain `http://` isn't encrypted, so add a domain and HTTPS before handling logins or other sensitive data. The examples use `example.com`, so replace it with your domain.

**1. Point the domain to your server.** In your DNS provider, create two `A` records (`@` and `www`) with the value `YOUR_SERVER_IP`. Wait a few minutes for DNS to update.

**2. Set the domain in Nginx.** Open `/etc/nginx/sites-available/default` and change the `server_name` line:

```nginx
server_name example.com www.example.com;
```

Then run `sudo nginx -t && sudo systemctl reload nginx`.

**3. Get a free HTTPS certificate:**

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot updates your Nginx config, redirects HTTP to HTTPS, and renews the certificate automatically. Make sure port 443 is open in both UFW and your provider's firewall (Step 3).

Visit `https://example.com` to check.

---

## Troubleshooting

| Problem | What to check |
| :--- | :--- |
| **Page doesn't load, but SSH works** | Open ports 80 and 443 in your provider's cloud firewall, and check `sudo ufw status` (Step 3). |
| **502 Bad Gateway** | The app isn't running. Run `pm2 status` and `pm2 logs myapp`. |
| **Nginx won't reload** | Run `sudo nginx -t`. It shows the file and line with the error. |
| **Build gets killed** | The server ran out of memory. Add swap (Step 4). |
| **Env variables not working** | Put them in `.env.production` and rebuild. `NEXT_PUBLIC_*` values are fixed at build time. |

---

## Conclusion

You now have a Next.js app running on your own server:

* **PM2** keeps it running and restarts it after a reboot
* **Nginx** serves it on port 80
* A few commands redeploy it

From here, you can add a domain and HTTPS, connect a database, or move to a non-root user and automated deployments as your project grows.

Happy deploying!
