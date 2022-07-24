# UNRAID Deployment Instructions

## Configure NGINX Proxy

1. Create new proxy host.
   - Domains names: `sounds.3pseat.lol`
   - Scheme: `HTTPS`
   - Forward Hostname: `Local IP of UNRAID Server`
   - Forward Port: `5000`
1. Create SSL for the proxy host.
   - SSL Certificate: `sounds.3pseat.lol`
   - Force SSL

## Configure Docker on UNRAID

1. Connect to UNRAID terminal and login to Docker.
   This step is needed because the DockerHub repository is private currently.
   ```
   $ docker login
   ```
1. Via the UNRAID Web UI, make a new Docker configuration.
   - Name: `3pseatBot`
   - Repository: `docker.io/gpauloski/3pseatbot.lol`
   - Network Type: `bridge`
   - Create container path mounts:
     - `/mnt/user/appdata/3pseatBot/data:/data`
     - `/mnt/user/appdata/Nginx-Proxy-Manager-Official/letsencrypt/:/etc/letsencrypt`
   - Open port `5000:5000`
1. Connect to UNRAID terminal and create `data/config.json` file with bot tokens, IDs, etc.
   - Redirect url is `https://sounds.3pseat.lol/callback`.
     Note this must also be added as a redirect URL in the Discord page for the bot application.
   - Add path to letsencrypt certs created earlier.
1. Start docker image and set to autostart.