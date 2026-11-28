# Run Jellyfin on Proxmox

Deploy a local media library in an unprivileged Debian container and stream it to a TV or browser on your network.

This guide implements the media service introduced in [Chapter 2.11 — Local Services](../../2-Imaginary-Use-Case/2.11-Local-Services/index.md#run-a-media-library-on-the-local-network).

## What You'll Learn

- Create a Proxmox container with separate system and media volumes.
- Install Jellyfin and set up movie and series libraries.
- Verify playback, subtitle selection, and automatic library updates.
- Grant movie deletion to selected accounts and back up the library.

## Prerequisites

- A [Proxmox VE host](../Proxmox/index.md) with a LAN bridge, a Debian template store, and storage that supports container volumes.
- Administrative access to Proxmox, a DHCP server on the client LAN, and internet access during software installation.
- A video you are allowed to share with the community. Use a video with a known subtitle track for the playback test.

## Used Versions

| Component | Reference deployment |
| --- | --- |
| Proxmox VE | 9.0 |
| Debian | 13 (Trixie) |
| Jellyfin | 12.4 |

## Step-by-Step Implementation

### 1. Check capacity and create the container

1. On the Proxmox host, check available storage and choose a free container ID. In this example, the ID is `120`, the LAN bridge is `vmbr0`, the template store is `local`, and the volume store is `local-lvm`.

    ```bash
    pvesm status
    pct list
    qm list
    ```

2. Download the Debian 13 template and create an unprivileged container with a 16 GiB system disk and a 100 GiB volume at `/data`. Adjust both sizes to the free space available on your host.

    ```bash
    pveam update
    template=$(pveam available --section system |
      awk '$2 ~ /^debian-13-standard_.*_amd64\.tar\.zst$/ { print $2; exit }')
    test -n "$template" &&
      pveam download local "$template" &&
      pct create 120 "local:vztmpl/$template" \
        --hostname media --unprivileged 1 --onboot 1 \
        --cores 2 --memory 3072 --swap 512 \
        --net0 name=eth0,bridge=vmbr0,ip=dhcp,type=veth \
        --rootfs local-lvm:16 \
        --mp0 local-lvm:100,mp=/data,backup=0
    ```

3. Start the container, check its assigned address and confirm that `/data` is a mount point.

    ```bash
    pct start 120
    pct exec 120 -- ip -4 -brief address show dev eth0
    pct exec 120 -- findmnt --mountpoint /data
    ```

4. Reserve the address for the container on your DHCP server. Use that address for the web and TV clients below.

!!! info "Storage layout"
    A separate mount point lets you manage and back up recordings independently from applications. Both volumes can use the same physical SSD, so make a separate copy of media you need to keep. When using a thin pool, monitor free space on the Proxmox host as well as inside the container.

    ```mermaid
    flowchart LR
        subgraph Host["Proxmox host"]
            subgraph CT["Unprivileged Debian container"]
                J["Jellyfin"]
                S["System volume: apps and configuration"]
                M["Media volume at /data"]
                J --- S
                J -->|Reads library| M
            end
        end
        TV["TV or browser on the LAN"] -->|Port 8096| J
    ```

!!! tip "Provisioning through the Proxmox API"
    To automate creation, send the same container settings to `POST /nodes/{node}/lxc`. The `ssh-public-keys` field installs a public key inside the new container. Scope the token to the chosen container ID, the target storage and the LAN bridge. The container needs configuration and allocation privileges on its ID, template access on the source store, `Datastore.AllocateSpace` on the target store and `SDN.Use` on the bridge. Check task completion before connecting by SSH. See the [Proxmox API Viewer](https://pve.proxmox.com/pve-docs/api-viewer/).

### 2. Install Jellyfin and prepare the library

1. Open a root shell inside the container using `pct enter 120` on the host or its Proxmox console. If you provisioned an SSH key, you can connect directly to the container.
2. Add the official Jellyfin package repository and install the server.

    ```bash
    apt-get update
    apt-get install -y ca-certificates curl gpg
    install -d -m 0755 /etc/apt/keyrings
    curl -fsSL https://repo.jellyfin.org/jellyfin_team.gpg.key |
      gpg --dearmor -o /etc/apt/keyrings/jellyfin.gpg
    cat > /etc/apt/sources.list.d/jellyfin.sources <<'APT'
    Types: deb
    URIs: https://repo.jellyfin.org/debian
    Suites: trixie
    Components: main
    Architectures: amd64
    Signed-By: /etc/apt/keyrings/jellyfin.gpg
    APT
    apt-get update
    apt-get install -y jellyfin
    systemctl enable --now jellyfin
    ```

3. Confirm the data volume is mounted and create the library and download directories.

    ```bash
    mountpoint -q /data &&
      groupadd -f mediaserv &&
      install -d -o root -g mediaserv -m 2770 /data/descargas &&
      install -d -o root -g mediaserv -m 2775 \
        /data/biblioteca /data/biblioteca/peliculas /data/biblioteca/series
    ```

4. Open `http://192.168.50.20:8096` in a browser using your container's address. Complete the setup wizard, create an administrator, and leave remote access and automatic port mapping disabled for a LAN-only installation.
5. In **Dashboard → Libraries**, create the following libraries and enable **Real time monitoring** in each library's settings.

    | Library type | Folder |
    | --- | --- |
    | Movies | `/data/biblioteca/peliculas` |
    | Shows | `/data/biblioteca/series` |

### 3. Test playback on your network

1. Copy a test video to the library in a per-title folder. For example, use `/data/biblioteca/peliculas/Local Test (2026)/Local Test (2026).mp4`. If it has an external English subtitle, name it `Local Test (2026).en.srt` alongside the video.
2. Check that the Jellyfin account can read the video. Replace the path if you used another filename.

    ```bash
    runuser -u jellyfin -- test -r '/data/biblioteca/peliculas/Local Test (2026)/Local Test (2026).mp4'
    ```

3. Run **Dashboard → Libraries → Scan All Libraries** after adding the first file. If a new download fails to appear, check that Radarr or Sonarr imported it into the library and look for the directory watcher in the Jellyfin service journal.

    ```bash
    journalctl -u jellyfin --no-pager -g 'Watching directory'
    ```

4. Install a [Jellyfin TV client](https://jellyfin.org/downloads/clients/) or open the web client on a device on the same LAN. Enter the container address and port `8096`, sign in with a playback account, and play the test video. Choose **English** from the subtitles menu.
5. For automated imports and subtitles, follow [Automate Media Imports](Automation.md). For a shared request form, follow [Set Up Seerr](Seerr.md).

!!! info "The first scan of an empty library"
    In the reference deployment, Jellyfin skipped the empty Shows library at startup. A scan after the first import indexed the file and started the directory watcher. Future imports can then appear without a manual scan.

!!! tip "Intel Quick Sync"
    The reference deployment used direct playback for its test. If you need hardware transcoding, identify the render device on the host, pass it through to the container, and verify that the `jellyfin` user can use it before selecting Intel Quick Sync in the playback settings. Follow the [Jellyfin Intel GPU guide](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/intel/) and test with a stream that actually transcodes.

### 4. Enable movie deletion for selected users

1. If a librarian needs to remove files from the Jellyfin interface, grant the service account write access to movie directories and set the default that new movie directories will inherit.

    ```bash
    apt-get install -y acl
    find /data/biblioteca/peliculas -type d \
      -exec setfacl -m u:jellyfin:rwx,d:u:jellyfin:rwx -- {} +
    ```

2. In **Dashboard → Users**, give the intended account **Allow Media Deletion From** the Movies library.
3. Test with a disposable copy. If Jellyfin reports a write error, run `getfacl` on the title directory and check whether the named user has effective write and execute permissions. Check the parent directory too.

!!! warning "Deletion removes the stored file"
    Unmonitor a title in Radarr before deleting it if you do not want it fetched again. If qBittorrent retains a hard link in Downloads, the file data continues to occupy disk space until that link is removed.

### 5. Back up the installation

1. Schedule a container backup to storage on a separate device using [Proxmox Backup Server](../Proxmox-Backup-Server/index.md) or another backup target. The root volume includes Jellyfin configuration and its database.
2. Back up `/data/biblioteca` separately if you use the example's `backup=0` option. To include the entire Proxmox-managed `/data` volume in container backups, enable **Backup** for that mount point and budget for the library and downloads together.
3. Test restoring the configuration and one representative video to a separate location.

## References

- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf)
- [Jellyfin Debian installation](https://jellyfin.org/docs/general/installation/advanced/manual/)
- [Jellyfin libraries and media management](https://jellyfin.org/docs/general/server/libraries/)
- [Jellyfin user permissions](https://jellyfin.org/docs/general/server/users/adding-managing-users/)
- [Jellyfin directory watcher troubleshooting](https://jellyfin.org/docs/general/administration/troubleshooting/)

## Revision History

| Date | Version | Changes | Author | Contributors |
| --- | --- | --- | --- | --- |
| 2026-11-28 | 1.0 | Initial Proxmox deployment, playback and maintenance guide | Jaume Motje | — |
