# Automate Jellyfin imports and subtitles

Connect qBittorrent, Prowlarr, Radarr, Sonarr, and Bazarr to the media volume in your Jellyfin container.

This guide implements the media service introduced in
[Chapter 2 — Local Services](../../2-Imaginary-Use-Case/2.11-Local-Services/index.md).

## What You'll Learn

- Give each service access to the folders it needs.
- Connect a download client and sync indexers to Radarr and Sonarr.
- Verify that downloads import without storing a second copy.
- Find English subtitles and check the available tracks in Jellyfin.

## Prerequisites

- A working [Jellyfin container](index.md), with its media volume mounted at `/data`.
- Administrative shell access to the Debian container and a trusted way to open the administration panels.
- A torrent source you are authorized to use and a title that source can distribute for the first test.

## Used Versions

| Software | Version in the reference deployment |
|---|---|
| Debian | 13 |
| qBittorrent | 5.1.0 |
| Radarr | 7.0.3 |
| Sonarr | 4.0.20 |
| Prowlarr | 3.1.0 |
| Bazarr | 1.6.2 |

## Step-by-Step Implementation

### 1. Install the services

1. In the Debian container, install the downloader and the tools Bazarr uses to probe the media files.

    ```bash
    sudo apt update
    sudo apt install qbittorrent-nox ffmpeg
    ```

2. Follow the native Linux installation and systemd instructions for each service. Use the account shown below when setting up the corresponding service.

    | Service | Installation | Service account | Web port |
    |---|---|---|---:|
    | Radarr | [Radarr for Linux](https://wiki.servarr.com/radarr/installation/linux) | `radarr` | 7878 |
    | Sonarr | [Sonarr for Linux](https://wiki.servarr.com/sonarr/installation/linux) | `sonarr` | 8989 |
    | Prowlarr | [Prowlarr for Linux](https://wiki.servarr.com/prowlarr/installation/linux) | `prowlarr` | 9696 |
    | Bazarr | [Bazarr for Linux](https://wiki.bazarr.media/Getting-Started/Installation/Linux/linux/) and [Bazarr systemd setup](https://wiki.bazarr.media/Getting-Started/Autostart/Linux/linux/) | `bazarr` | 6767 |
    | qBittorrent | Debian's `qbittorrent-nox@.service` unit | `qbittorrent` | 8080 |

3. Create a service account for qBittorrent if your installation did not create one.

    ```bash
    if ! id qbittorrent >/dev/null 2>&1; then
        sudo useradd --system --user-group --create-home \
            --home-dir /var/lib/qbittorrent \
            --shell /usr/sbin/nologin qbittorrent
    fi
    ```

4. In the Radarr, Sonarr, Prowlarr, and Bazarr administration panels, set an administrator password and bind each interface to loopback where supported. Use SSH forwarding to reach these panels from your workstation. The example assumes you can SSH to `media.example` as `operator`. Substitute your container address and SSH account.

    ```bash
    ssh -N -L 8080:127.0.0.1:8080 -L 7878:127.0.0.1:7878 \
        -L 8989:127.0.0.1:8989 -L 9696:127.0.0.1:9696 \
        -L 6767:127.0.0.1:6767 operator@media.example
    ```

    Open `http://127.0.0.1` with the port in the table. Where you already have an authenticated reverse proxy for the administration LAN, use its address instead.

5. On a fresh install, run `sudo -Hu qbittorrent qbittorrent-nox` inside the container. Accept the first-run notice and use the temporary login shown in the terminal to open the Web UI through the tunnel. Under **Tools → Options → Web UI**, set a persistent password and use `127.0.0.1` as the listening IP. Return to the terminal and press **Ctrl+C** before enabling the service in the next step.

### 2. Share the media volume

1. Create the shared group and add the services that write or import files. Keep each service on its own account.

    ```bash
    sudo groupadd -f mediaserv
    for service_user in qbittorrent radarr sonarr bazarr; do
        sudo usermod -aG mediaserv "$service_user"
    done
    ```

2. Create these directories on the existing `/data` mount. If you followed the upstream installations with a different data group, use the same group consistently across all services and directories.

    ```bash
    mountpoint -q /data || exit 1
    sudo install -d -o root -g mediaserv -m 2770 \
        /data/descargas /data/descargas/incompletas \
        /data/descargas/radarr /data/descargas/sonarr
    sudo install -d -o root -g mediaserv -m 2775 \
        /data/biblioteca /data/biblioteca/peliculas /data/biblioteca/series
    ```

3. Use `sudo systemctl edit <unit>` to add this override for the Radarr, Sonarr, Bazarr, and qBittorrent units. This makes new files group-writable and makes the service depend on the data mount. Use `qbittorrent-nox@qbittorrent.service` for the Debian package unit.

    ```ini
    [Unit]
    RequiresMountsFor=/data

    [Service]
    UMask=0002
    ```

4. Enable and start qBittorrent, then restart the import and subtitle services so they pick up the group and mount settings.

    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable --now qbittorrent-nox@qbittorrent.service
    sudo systemctl restart radarr.service sonarr.service bazarr.service
    ```

!!! info "One mount for downloads and the library"
    Put both directories on one filesystem and expose them through one mount to Radarr and Sonarr. A completed torrent can then keep its download path for seeding while the library path points to the same file. Mounting the two paths separately can make the importer fall back to copying.

### 3. Connect qBittorrent to Radarr and Sonarr

1. Open the qBittorrent Web UI at `http://127.0.0.1:8080` through your SSH tunnel and sign in.
2. Under **Tools → Options → Downloads**, set the default save path to `/data/descargas` and the incomplete path to `/data/descargas/incompletas`.
3. Add categories named `radarr` and `sonarr` in qBittorrent and set their save paths to `/data/descargas/radarr` and `/data/descargas/sonarr`. Use **Automatic Torrent Management** if you want qBittorrent to apply the category's save path automatically.
4. In each application, open **Settings → Download Clients**, add qBittorrent, and enter these values.

    | Field | Radarr | Sonarr |
    |---|---|---|
    | Host | `127.0.0.1` | `127.0.0.1` |
    | Port | `8080` | `8080` |
    | Category | `radarr` | `sonarr` |
    | Credentials | qBittorrent Web UI login | qBittorrent Web UI login |

5. Click **Test** and **Save** in both applications. Keep **Completed Download Handling** enabled and leave **Use Hardlinks instead of Copy** enabled in **Settings → Media Management**.
6. In **Settings → Media Management → Root Folders**, add `/data/biblioteca/peliculas` in Radarr and `/data/biblioteca/series` in Sonarr. Enable file renaming there if you want the importers to standardize filenames.

### 4. Sync your indexers

1. In Prowlarr, open **Settings → Apps**, add Radarr with server URL `http://127.0.0.1:7878`, and add Sonarr with server URL `http://127.0.0.1:8989`. Enter `http://127.0.0.1:9696` for the Prowlarr URL, the destination application's API key from **Settings → General**, and **Full Sync**. Test and save each integration.
2. In **Indexers → Add Indexer**, select a Torrent indexer for a source you use. Enter the settings required by that source. Click **Test** and **Save**.
3. Open **Settings → Indexers** in Radarr and Sonarr and confirm the source appears in the application that matches its categories. Check movie categories for Radarr and TV categories for Sonarr.

### 5. Set up English subtitles in Bazarr

1. Under **Settings → Sonarr** and **Settings → Radarr**, enable each integration and use `127.0.0.1`, the same port as above, and the respective application's API key. Test and save. Both services see the same media paths in this setup.
2. Under **Settings → Languages**, enable **English** and create an English language profile. Set that profile as the default for both movies and series. Apply it to any existing titles if they should also receive English subtitles.
3. Under **Settings → Providers**, enable providers that support English and supply any provider credentials in the panel.
4. Under **Settings → Subtitles**, save external subtitles alongside the video and enable **Treat Embedded Subtitles as Downloaded**. Keep language codes in sidecar filenames so an external English track appears as `Title.en.srt`.
5. In Jellyfin, set English as your preferred subtitle language under your user preferences. Select **English** in the playback subtitle menu when you want to check a particular track.

### 6. Run a download and check the import

1. Add and monitor a test title in Radarr or Sonarr, choose a quality profile, and start an **Interactive Search**. Select a result you can use.
2. In qBittorrent, check that the job has the expected category and reaches 100 percent. In Radarr or Sonarr, check **Activity → History** for the import and confirm that the file appears under the library root.
3. While a completed torrent is still seeding, compare the two paths inside the container. Replace the examples with the same downloaded and imported file.

    ```bash
    stat -c '%d:%i %h %n' \
        '/data/descargas/radarr/download.mkv' \
        '/data/biblioteca/peliculas/Film (2024)/Film (2024).mkv'
    ```

    Matching device and inode numbers with a link count of at least two confirm that both paths share one file.

4. Open the title in Jellyfin, start playback, and look for an English track in the subtitle menu. An embedded English track can satisfy the Bazarr profile without a separate file. If you want one place for viewers to request movies and series, follow [Set Up Seerr](Seerr.md).

!!! info "Browser access for administrators"
    The reference deployment kept the application backends on loopback and used Nginx to expose password-protected Radarr, Sonarr, Prowlarr, and Bazarr panels on the administration LAN. qBittorrent's interface stayed on loopback. You can use the SSH forwards above for all five panels. If you deploy a reverse proxy, restrict access to the intended client network and enable authentication before opening the ports.

### 7. Diagnose a stalled step

1. If search yields no results, test the indexer in Prowlarr and confirm it synced to the right application. Check monitoring and the title's quality profile in Radarr or Sonarr.
2. If qBittorrent has finished but the file is missing from Jellyfin, check the import status in **Activity** first. For permissions errors, verify the service group and that the importer can read the download and write to the library directory. For copies in place of hardlinks, compare the devices with `stat` and check that both directories share the `/data` mount.
3. If the import succeeded but Jellyfin has not picked it up, run a library scan and check the [Jellyfin library monitoring notes](index.md). A recently enabled library that began empty may need its first scan before the watcher starts.
4. If subtitles are missing, check that the title has the English profile and that the provider recognizes this release. Verify that Bazarr can write in the media directory. Check the Jellyfin track menu for embedded subtitles before looking for a sidecar file.

## References

- [Debian qBittorrent package](https://packages.debian.org/trixie/qbittorrent-nox)
- [qBittorrent headless setup](https://github.com/qbittorrent/wiki/blob/master/Running-qBittorrent-without-X-server-%28WebUI-only%29.md)
- [Servarr file layout and hardlinks](https://wiki.servarr.com/docker-guide)
- [Prowlarr quick start](https://wiki.servarr.com/prowlarr/quick-start-guide)
- [Bazarr setup and language profiles](https://wiki.bazarr.media/Getting-Started/Setup-Guide/)
- [Bazarr embedded subtitle settings](https://wiki.bazarr.media/Additional-Configuration/Settings/Subtitles/)

## Revision History

| Date | Version | Changes | Author | Contributors |
|------|---------|---------|--------|--------------|
| 2026-11-28 | 1.0 | Documented imports, indexers, and English subtitles | Community Network Handbook contributors |  |
