# Set Up Seerr for Media Requests

Deploy Seerr in the Debian media container and connect it to Jellyfin, Radarr, and Sonarr.

This guide implements the media service introduced in
[Chapter 2.11 — Local Services](../../2-Imaginary-Use-Case/2.11-Local-Services/index.md).

## What You'll Learn

- Build Seerr from a release tag and run it as a systemd service.
- Give community members access to Seerr from the local network.
- Connect Jellyfin libraries and set the default destination for requests.
- Verify a request from a phone through to playback.

## Prerequisites

- The Debian amd64 container from [Run Jellyfin on Proxmox](index.md).
- Radarr and Sonarr configured as described in [Automate Jellyfin imports and subtitles](Automation.md).
- An administrative account in Jellyfin and administrator access to the Debian container.
- A stable container address on your local network. The examples use `192.168.50.20` in `192.168.50.0/24`. Replace both values with your server address and client subnet.

## Used Versions

| Software | Version |
|---|---|
| Debian | 13 |
| Seerr | 3.5.2 |
| Node.js | 22.x |
| pnpm | 10.x, pinned by the Seerr release |

## Step-by-Step Implementation

### 1. Build Seerr

1. Open a root shell inside the Debian container and install the build tools.

    ```bash
    apt update
    apt install ca-certificates curl xz-utils python3 build-essential
    ```

2. Fetch the current Node.js 22 archive for amd64 and verify it against the published checksum.

    ```bash
    (
      set -e
      workdir=$(mktemp -d)
      trap 'rm -rf -- "$workdir"' EXIT
      cd "$workdir"
      node_url=https://nodejs.org/dist/latest-v22.x
      curl -fsSLO "$node_url/SHASUMS256.txt"
      archive=$(awk '$2 ~ /-linux-x64\.tar\.xz$/ {print $2; exit}' SHASUMS256.txt)
      test -n "$archive"
      curl -fsSLO "$node_url/$archive"
      awk -v filename="$archive" '$2 == filename' SHASUMS256.txt | sha256sum -c -
      install -d -m 0755 /opt/seerr-node
      tar -xJf "$archive" --strip-components=1 -C /opt/seerr-node
    )
    ```

3. Create the service user and data directories.

    ```bash
    useradd --system --user-group --create-home --home-dir /var/lib/seerr \
      --shell /usr/sbin/nologin seerr
    install -d -o seerr -g seerr -m 0750 /opt/seerr /var/lib/seerr/config
    ```

4. Download the release and install its pinned pnpm version.

    ```bash
    (
      set -e
      archive=$(mktemp)
      trap 'rm -f -- "$archive"' EXIT
      curl -fsSL https://codeload.github.com/seerr-team/seerr/tar.gz/refs/tags/v3.5.2 \
        -o "$archive"
      tar -xzf "$archive" --no-same-owner --strip-components=1 -C /opt/seerr
      chown -R seerr:seerr /opt/seerr
      cd /opt/seerr
      export PATH="/opt/seerr-node/bin:$PATH"
      pnpm_version=$(node -p 'require("./package.json").packageManager.split("+")[0]')
      npm install --global --prefix /opt/seerr-node "$pnpm_version"
    )
    ```

5. Build under the service account. Allow several minutes on a small server.

    ```bash
    (
      set -e
      cd /opt/seerr
      export PATH="/opt/seerr-node/bin:$PATH"
      runuser -u seerr -- env PATH="$PATH" CYPRESS_INSTALL_BINARY=0 \
        nice -n 10 pnpm install --frozen-lockfile
      runuser -u seerr -- env PATH="$PATH" NODE_OPTIONS=--max-old-space-size=1750 \
        NEXT_TELEMETRY_DISABLED=1 nice -n 10 pnpm build
    )
    ```

### 2. Start Seerr on the loopback interface

1. Save the following unit in `/etc/systemd/system/seerr.service`.

    ```ini
    [Unit]
    Description=Seerr
    After=network-online.target jellyfin.service radarr.service sonarr.service
    Wants=network-online.target

    [Service]
    User=seerr
    Group=seerr
    WorkingDirectory=/opt/seerr
    Environment=NODE_ENV=production
    Environment=NEXT_TELEMETRY_DISABLED=1
    Environment=CONFIG_DIRECTORY=/var/lib/seerr/config
    Environment=HOST=127.0.0.1
    Environment=PORT=15055
    ExecStart=/opt/seerr-node/bin/node dist/index.js
    Restart=on-failure
    RestartSec=4s
    UMask=0077
    NoNewPrivileges=true
    PrivateTmp=true
    ProtectHome=true

    [Install]
    WantedBy=multi-user.target
    ```

2. Start the service and check its status endpoint.

    ```bash
    systemctl daemon-reload
    systemctl enable --now seerr
    curl -fsS --retry 10 --retry-connrefused http://127.0.0.1:15055/api/v1/status
    ```

### 3. Open the request page to the local network

1. Install Nginx if you have yet to install it.

    ```bash
    apt install nginx
    ```

2. Save the following configuration in `/etc/nginx/conf.d/seerr.conf`. Update the subnet in the `allow` directive.

    ```nginx
    server {
        listen 5055;
        server_name _;
        allow 192.168.50.0/24;
        deny all;

        location / {
            proxy_pass http://127.0.0.1:15055;
            proxy_http_version 1.1;
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
    ```

3. Check the configuration and reload Nginx.

    ```bash
    nginx -t && systemctl enable --now nginx && systemctl reload nginx
    ```

4. Open `http://192.168.50.20:5055` from a computer connected to the allowed subnet.

!!! info "Local access"
    This example uses HTTP on a trusted local network. For other networks, use HTTPS with a certificate your clients trust or restrict access to your VPN. Use a dedicated hostname when deploying the HTTPS reverse proxy.

### 4. Connect Jellyfin and the import services

1. Select **Jellyfin** in the Seerr setup wizard and sign in with a Jellyfin administrator account. For the Jellyfin server, use `127.0.0.1` and port `8096` over HTTP. Leave the URL base empty.
2. Click **Sync Libraries**, select the movie and TV libraries, and start a manual library scan from the setup wizard or **Settings → Jellyfin**.
3. If Seerr offers an external Jellyfin URL, enter the client-facing address such as `http://192.168.50.20:8096`. Seerr uses that address in links to Jellyfin.
4. In Radarr and Sonarr, open **Settings → General → Security** to retrieve the respective API keys.
5. In Seerr, open **Settings → Services** or the services step of the setup wizard. Add Radarr for movies and Sonarr for shows using the following settings.

    | Setting | Radarr | Sonarr |
    |---|---|---|
    | Hostname | `127.0.0.1` | `127.0.0.1` |
    | Port | `7878` | `8989` |
    | Use SSL | Off | Off |
    | API key | Radarr API key | Sonarr API key |
    | Quality profile | `HD-1080p` | `HD-1080p` |
    | Root folder | `/data/biblioteca/peliculas` | `/data/biblioteca/series` |
    | Default server | On | On |
    | 4K server | Off | Off |
    | Minimum availability | Released | — |
    | Season folders | — | On |

6. Use **Test** to populate profiles and folders for each server. Select the matching values from the table, enable automatic search, and save both connections.
7. Complete the setup wizard. In **Users**, give eligible Jellyfin accounts permission to request titles. Leave automatic approval off for regular users if a library administrator should review requests first.

### 5. Test a request from a phone

1. Connect a phone to the local network and open the Seerr address. Sign in with a Jellyfin account that has permission to request titles.
2. Find a title you have permission to download and select **Request**. Approve the request in Seerr if the account requires approval.
3. Check that a movie appears in Radarr or a series appears in Sonarr. If it stays there without downloading, check that Prowlarr has synced an indexer that covers the right category.
4. After import, open the Jellyfin app on the TV and play the title. If an English track is available, select it in the player.

### 6. Back up and update Seerr

1. Stop Seerr or take a consistent filesystem snapshot before backing up `/var/lib/seerr/config`. Include both the settings and the SQLite database. Store the backup securely because the settings contain integration credentials.
2. Start Seerr after the backup if you stopped it. For updates, build a newer release into a separate directory first, then switch the service to that build. Retain the backup from before the update in case you need to revert a database migration.
3. After the update, confirm that you can sign in, that both libraries appear, and that **Settings → Services → Test** succeeds for both services.

    ```bash
    systemctl status seerr --no-pager
    journalctl -u seerr -n 50 --no-pager
    ```

## References

- [Seerr build from source](https://docs.seerr.dev/getting-started/buildfromsource/)
- [Seerr media server settings](https://docs.seerr.dev/using-seerr/settings/mediaserver/)
- [Seerr Radarr and Sonarr settings](https://docs.seerr.dev/using-seerr/settings/services/)
- [Seerr reverse proxy configuration](https://docs.seerr.dev/extending-seerr/reverse-proxy/)
- [Seerr backups](https://docs.seerr.dev/using-seerr/backups/)

## Revision History

| Date | Version | Changes | Author | Contributors |
|---|---|---|---|---|
| 2026-11-28 | 1.0 | Initial Seerr setup guide | Jaume Motje | — |
