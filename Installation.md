# Installation

MeshVault ships as a container image at `ghcr.io/007darkmatter5/meshvault:latest`, built for
both `linux/amd64` and `linux/arm64`.

## Unraid

Add the template from Community Applications, or point Unraid at
`templates/meshvault.xml` in the repository.

| Setting | Default | What it is |
| --- | --- | --- |
| **WebUI Port** | `8080` | Where you reach MeshVault |
| **App Data** | `/mnt/user/appdata/meshvault` → `/data` | Database, thumbnails, previews, sign-in keys |
| **Model Library** | `/mnt/user/models` → `/models` | Your models, mounted **read-only** |
| **Library Name** | `Models` | What the library is called in the app |
| **Library Path** | `/models` | Where it is inside the container |

Two things worth getting right at install time:

**Put `/data` on cache or an SSD.** It holds a SQLite database, and SQLite over a network
share is unreliable. This is the one setting that will bite you later if you get it wrong.

**Leave the library mounted read-only.** MeshVault never writes into your model folders, so
`ro` costs nothing and means a bug cannot cost you anything either.

## Docker Compose

```yaml
services:
  meshvault:
    image: ghcr.io/007darkmatter5/meshvault:latest
    container_name: meshvault
    ports:
      - "8080:8080"
    volumes:
      - ./data:/data
      - /path/to/your/models:/models:ro
    environment:
      - MeshVault__Libraries__0__Name=Models
      - MeshVault__Libraries__0__Path=/models
      - TZ=Etc/UTC
    restart: unless-stopped
```

## The first account

Open MeshVault and it will ask you to claim it.

The first account you create becomes the **administrator**, and creating it **closes
registration** so nobody else can sign themselves up. After that, accounts are made from
**Settings → Accounts**.

Passwords must be at least 10 characters. There are no rules about digits or symbols —
a longer passphrase you can actually type beats `Pa55word!` every time.

Email is genuinely optional. There is no email confirmation to get stuck in.

## Behind a reverse proxy

Forwarded headers are honoured, so SWAG, Nginx Proxy Manager, Traefik and Cloudflare
Tunnel all work. Terminate TLS at the proxy and forward to port 8080.

**Your proxy must pass WebSockets.** The whole interface runs over one. Without it every
page loads and looks completely normal, and every button silently does nothing. See
[Troubleshooting](Troubleshooting) if that sounds familiar.
