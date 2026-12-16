---
title: Music
icon: material/music
---

# Music

Find albums and songs in Clyde and play them in **Plexamp** or a **Jellyfin music app** (Finamp and others). Clyde has no player of its own: it links the music into a Plex and/or Jellyfin music library, and those apps play it. Added in 1.0.11.

!!! note "Off by default"
    Music is switched off until you turn it on in **Settings → Music**. It needs the [built-in mount](../integrations/builtin-mount.md) or [cli_mount](../integrations/cli_mount.md), with usenet or a debrid service.

---

## Setup

1. Create a music folder that Clyde **and** your media server see at the same path (like your film and show folders). Albums are linked there as `Artist/Album (Year)`.
2. In Plex or Jellyfin, create a music library (or pick an existing one).
3. Open **Settings → Music**, switch on **Enable Music**, set the **Music Folder**, pick the **Plex Music Library** and/or **Jellyfin / Emby Music Library** and click **Save Settings**. Saving checks the folder and adds it to the library if it isn't in it yet.
4. Reload the page. A **Music** menu appears with **Discover**, **Library** and **Import**.

| Setting | Default | Description |
|---|---|---|
| **Enable Music** | Off | Shows the Music menu and runs imports and Seerr music requests. Off: your albums stay |
| **Music Folder** | | Where albums are linked. Must exist inside the Clyde container |
| **Plex Music Library** / **Jellyfin / Emby Music Library** | | The library the music folder is added to |
| **Quality** | FLAC | FLAC, Hi-Res or MP3 |
| **Other Quality As Fallback** | On | Use another quality when there is no working release in the one above |
| **Accept Other Versions** | Off | A song's length tells versions apart. On: a file up to a quarter off (an older recording, a radio edit, a remix) is kept and marked "another version", so you can replace it later with Search releases |
| **Source** | Usenet | Searched first; the other one only when the first has nothing that works |
| **Also Search Knaben** | Off | Knaben's search of public trackers, next to Jackett/Prowlarr. Only cached results stream |

---

## Using it

- **Discover:** top albums, new releases, genres, popular songs and top singles, artist pages, and search as you type (the Songs tab searches songs). Add an album or a single song.
- **Library:** cards or a list, sorted by date added, artist, album, year, songs, quality or status. Filter by **In library**, **Not finished**, **Sleeping**, **Blacklisted** or **Failed**, select several rows to retry or remove them, and use **Search releases** on any album or song to see what Clyde would try and pick one yourself.
- **Import:** Spotify Liked Songs and playlists. Export them with [Exportify](https://exportify.app) (a separate, open source site; Clyde never sees your Spotify login), upload the `.csv` or `.zip` and press **Start**. Each list becomes a playlist in Plex or Jellyfin that fills as the songs come in.
- **Queue page:** a Music box shows what is being searched, downloading or sleeping.
- **Notifications:** collected music goes through the same notification targets as films and shows.
- **Logs:** music writes to the main log; every line is tagged `[Music]`.

---

## Where music comes from

Clyde tries these in order and stops at the first that works:

1. **Usenet** through the mount, streamed like films and shows. Compressed RAR/7z/ZIP posts and FLAC disc images with a cue sheet work too.
2. **Torrents your debrid service has cached** (Real-Debrid, TorBox, AllDebrid, Premiumize or Debrid-Link), streamed. For a single song Clyde also looks inside the artist's discographies and that year's chart packs, and takes only the song's file.
3. **Local downloads**, only if you switch them on (below): **Soulseek**, then **qBittorrent**.

### Same rules as films and shows

- An album or song that isn't found goes to **Sleeping** and is searched again using **Settings → Queues & Upgrades** (Sleep Duration, Wake Limit). After the Wake Limit it is **Blacklisted**. It comes back after Blacklist Duration only when automatic unblacklisting is on (**Debug**). **Try again**, an import's **Retry** or a new request starts it over.
- Releases on Clyde's **Not Wanted** lists are skipped, and releases that fail for good are added to them.

---

## Local downloads (optional)

For music nobody has cached. Off by default. Downloaded files stay on your disk and are linked into the library like streamed ones.

!!! warning "Use a VPN"
    Soulseek and public torrents show your IP address to other people. Run both behind a VPN. The example compose file below routes all of their traffic through [gluetun](https://github.com/qdm12/gluetun), with no network at all when the VPN is down.

- **Soulseek** (through [slskd](https://github.com/slskd/slskd)) is tried first. People share their own music folders, so it is the best place for single songs, remixes and old versions. Each file's length is known before it downloads, so the right version is picked. If a user hasn't started sending within 20 minutes, or a download stalls for 30, the next user is tried (up to 5 per song). What it downloads is shared back, as Soulseek users expect.
- **qBittorrent** comes next, for **albums only** by default: public torrents rarely have single songs. Only the files you need are downloaded, even out of a big pack. It seeds to ratio 1.0 or 7 days by default; then the torrent leaves qBittorrent and the files stay.

| Setting | Default | Description |
|---|---|---|
| **Download Music No One Has Cached** | Off | Switches local downloads on |
| **Use Local Downloads** | Last | Last: only when nothing streams. First: everything is downloaded, with no search for a cached copy |
| **Also Search Soulseek** | Off | Needs slskd |
| **slskd Address** / **slskd API Key** | | e.g. `http://127.0.0.1:5030` and a `readwrite` API key from `slskd.yml` |
| **slskd Download Folder** | | slskd's downloads folder, as Clyde (and your media server) see it |
| **Use qBittorrent For** | Albums only | Albums only, Albums and songs, or Off. A torrent you pick in Search releases is downloaded either way |
| **qBittorrent Address** / **Username** / **Password** | | e.g. `http://127.0.0.1:8090` |
| **qBittorrent Category** | `clyde-music` | Clyde only looks at torrents in this category |
| **Download Folder** | | As Clyde sees it. Each torrent gets its own folder in here. Your media server must see it at the same path |
| **Download Folder in qBittorrent** | | Only when qBittorrent's container sees the folder under another path |
| **Seed Until Ratio** | 1 | -1: no ratio limit. 0: don't seed |
| **Seed For At Most (Days)** | 7 | -1: no time limit. 0: don't seed |
| **VPN Check** / **VPN Check API Key** | | Optional: gluetun's control server (`http://127.0.0.1:8009`). Set, nothing is sent to qBittorrent unless gluetun says the VPN is up |

Removing an album deletes its downloaded files, but never a file another album or song in the library still uses, and never anything outside the download folders.

### Example compose: gluetun + qBittorrent + slskd

This file is also in the Clyde repo as [`docker-compose.music-downloads.yml`](https://github.com/godver3/clyde/blob/dev/docker-compose.music-downloads.yml). It is set up for PIA; for another provider change the gluetun lines (see the [gluetun wiki](https://github.com/qdm12/gluetun-wiki)). Put your VPN login in a `.env` file next to it, replace `/path/to/music-downloads` with your folder, and run `docker compose up -d`.

??? example "docker-compose.music-downloads.yml"

    ```yaml
    # Example: music downloads for Clyde (Settings -> Music -> Local downloads), with qBittorrent behind a VPN.
    # Put your VPN login in a .env next to this file (PIA_USER, PIA_PASSWORD, PIA_REGION, GLUETUN_API_KEY), or
    # change the gluetun lines for your provider (https://github.com/qdm12/gluetun-wiki).
    # In Clyde: qBittorrent address http://127.0.0.1:8090, download folder /path/to/music-downloads (Clyde and your
    # media server must see it at that path), VPN check http://127.0.0.1:8009 with GLUETUN_API_KEY.
    # qBittorrent uses gluetun's network: when the VPN is down it has no network at all (gluetun's kill switch).
    # Clyde reaches qBittorrent's Web UI on 127.0.0.1:8090 and checks the VPN on 127.0.0.1:8009.
    services:
      gluetun:
        image: qmcgaw/gluetun:latest
        container_name: music-gluetun
        cap_add:
          - NET_ADMIN
        devices:
          - /dev/net/tun:/dev/net/tun
        environment:
          - VPN_SERVICE_PROVIDER=private internet access
          - VPN_TYPE=openvpn
          - OPENVPN_USER=${PIA_USER}
          - OPENVPN_PASSWORD=${PIA_PASSWORD}
          - SERVER_REGIONS=${PIA_REGION}
          # PIA port forwarding: peers can connect in, so seeding works. gluetun hands the port to qBittorrent.
          - VPN_PORT_FORWARDING=on
          - VPN_PORT_FORWARDING_UP_COMMAND=/bin/sh -c 'wget -q -O- --retry-connrefused --post-data "json={\"listen_port\":{{PORTS}},\"current_network_interface\":\"{{VPN_INTERFACE}}\",\"random_port\":false,\"upnp\":false}" http://127.0.0.1:8090/api/v2/app/setPreferences'
          # Control server, for Clyde's "is the VPN up" check (API key below).
          - HTTP_CONTROL_SERVER_ADDRESS=:8000
          - 'HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE={"auth":"apikey","apikey":"${GLUETUN_API_KEY}"}'
          - TZ=Etc/UTC
        ports:
          - 127.0.0.1:8090:8090   # qBittorrent Web UI (only from this machine)
          - 127.0.0.1:8009:8000   # gluetun control server
          - 127.0.0.1:5030:5030   # slskd (Soulseek) web UI and API
        volumes:
          - ./gluetun:/gluetun
        restart: unless-stopped
    
      qbittorrent:
        image: lscr.io/linuxserver/qbittorrent:latest
        container_name: music-qbittorrent
        network_mode: service:gluetun
        depends_on:
          - gluetun
        environment:
          - PUID=1000
          - PGID=1000
          - TZ=Etc/UTC
          - WEBUI_PORT=8090
        volumes:
          - ./qbittorrent:/config
          # Same path inside as on the host: Clyde and Plex see the files at this path too.
          - /path/to/music-downloads:/path/to/music-downloads
        restart: unless-stopped
    
      # Optional: Soulseek (Settings -> Music -> Also search Soulseek). Configure ./slskd/slskd.yml: web.authentication
      # (an api_keys entry with role readwrite for Clyde), soulseek.username/password (a new name makes a new account),
      # directories.downloads, and shares.directories (share back what it downloads).
      slskd:
        image: slskd/slskd:latest
        container_name: music-slskd
        network_mode: service:gluetun   # Soulseek through the VPN too
        depends_on:
          - gluetun
        user: 1000:1000
        environment:
          - SLSKD_REMOTE_CONFIGURATION=false
        volumes:
          - ./slskd:/app
          - /path/to/music-downloads:/path/to/music-downloads
        restart: unless-stopped
    ```

After it starts:

1. Check the VPN: `docker exec music-gluetun wget -qO- https://ipinfo.io/ip` should show the VPN's address, not yours (qBittorrent and slskd share gluetun's network).
2. In qBittorrent's Web UI (`http://127.0.0.1:8090`), set a password and turn on **Bypass authentication for clients on localhost**, so gluetun can hand over the forwarded port.
3. For Soulseek, edit `./slskd/slskd.yml`: a web login, an `api_keys` entry with role `readwrite` for Clyde, a Soulseek username and password (a new name makes a new account), `directories.downloads`, and `shares.directories`.
4. Fill in **Settings → Music → Local downloads** and use **Test connection**.

---

## Requests from SeerrNG

[SeerrNG](../integrations/seerr.md) can request albums. It only takes music requests with a Lidarr server set up, and Clyde can be that server:

1. In **Settings → Music → Album requests from SeerrNG**, create an API key.
2. In SeerrNG, **Settings → Services**, add a Lidarr server with Clyde's host name and port, URL base `/lidarr` and that key. Test it, pick the only profile and folder, and make it the default.
3. Optional: on your Seerr content source, switch on **Music requests** so Clyde also picks up album requests on its own runs.

---

## Troubleshooting

- **No Music menu:** switch on **Enable Music**, save, and reload the page. Music also needs a mount (built-in or cli_mount).
- **"The folder must be a full path that exists inside the Clyde container":** the music folder (or download folder) has to be mounted into Clyde's container at that path.
- **Songs Sleeping for a long time:** they weren't found anywhere yet. Try **Search releases** to pick one by hand, or switch on local downloads.
- **Soulseek downloads say "waiting for the user":** the other user has you in their upload queue. After 20 minutes Clyde tries the next user.
