# Maux Music Server

Headless self-hosted lossless audio streaming server powered by Node.js and SQLite.

## Installation (Debian / Ubuntu / Linux Mint `amd64`)

The `.deb` package bundles its own verified Node.js runtime, creates the dedicated `maux` system user, and installs the `maux.service` systemd unit automatically. No separate Node.js install is required. `ffmpeg` is optional and recommended for audio transcoding and cover resizing.

Download `maux-server_<version>_amd64.deb` and `SHA256SUMS.txt` from the [Releases](../../releases) page, verify the checksum, and install:

```bash
sha256sum -c SHA256SUMS.txt
sudo apt update
sudo apt install -y ffmpeg
sudo apt install ./maux-server_<version>_amd64.deb
```

Complete first-time setup to create your admin account, print recovery codes, and add your music folder:

```bash
sudo maux setup
```

Verify the service is running:

```bash
maux status
maux doctor
```

### Upgrading

Install the newer `.deb` directly over the existing package. Your database (`/var/lib/maux/data/maux.db`), configuration (`/etc/maux/maux.env`), playlist covers, and plugins (`/var/lib/maux/plugins`) are preserved across upgrades:

```bash
sudo apt install ./maux-server_<new-version>_amd64.deb
sudo systemctl status maux
```

### File Layout (`.deb` / `systemd`)

| Path | Purpose | Permissions |
|---|---|---|
| `/usr/lib/maux-server/` | Read-only application code and bundled Node.js runtime | `root:root` |
| `/var/lib/maux/` | Runtime data (`MAUX_DATA_DIR`), SQLite database, caches, playlist covers | `maux:maux` (`700`) |
| `/var/lib/maux/plugins/` | Canonical plugins directory | `maux:maux` (`750`) |
| `/etc/maux/maux.env` | Server environment config (`PORT`, `HOST`, `MAUX_DATA_DIR`) | `root:maux` (`640`) |

---

## Managing Music Libraries

Maux Music Server supports one or more local or NAS-mounted music folders. Each indexed root writes a `.maux-library-root` sentinel so temporary mount drops never purge your catalog or playlists.

```bash
sudo maux library add /mnt/music --label "Main Library"
sudo maux library list
sudo maux library scan
sudo maux library remove <root-id>
```

---

## Plugins

Maux Music Server loads plugins from `/var/lib/maux/plugins/<plugin-name>` (or `<MAUX_DATA_DIR>/plugins/<plugin-name>` when `MAUX_DATA_DIR` is overridden).

### Installing a Plugin

```bash
sudo mkdir -p /var/lib/maux/plugins/<plugin-name>
sudo cp -r /path/to/plugin/* /var/lib/maux/plugins/<plugin-name>/
sudo chown -R maux:maux /var/lib/maux/plugins/<plugin-name>
sudo systemctl restart maux
```

Each plugin must provide an `index.js` entry point exporting a default initialization function:

```javascript
export default async function(app, context) {
    // Register routes or hooks
}
```

---

## Client & Server Version Compatibility

Maux Music Server advertises `server_version`, `api_version`, `min_client_version`, `recommended_client_version`, and `capabilities` on `/.well-known/maux-server`, `/api/v1/health`, and `/api/v1/server-info`.

- Clients older than `min_client_version` receive `HTTP 426 Upgrade Required` (`CLIENT_UPGRADE_REQUIRED`) on `/api/v1/*` routes and display an update prompt.
- Clients missing newer server capabilities show a non-blocking update banner and gracefully disable unsupported controls.

---

## Useful CLI Commands

```bash
maux --help                            # Show all commands and flags
maux --version                         # Print installed server version
sudo maux setup                        # Interactive first-time setup
maux status                            # Show installed vs. running version and service health
maux doctor                            # Run diagnostics on permissions, DB, and endpoints
sudo maux backup --output backup.mauxbak
sudo maux restore backup.mauxbak
sudo maux admin reset --user <username>
sudo maux identity reset --force
sudo maux config set <key> <value>
```

---

## External Services & Attribution

Maux Music Server runs standalone against your local music library. When metadata enrichment, lyrics lookup, or optional third-party sign-in are used, the server may contact the following external services:

| Service | Purpose | Notes & Attribution |
|---|---|---|
| MusicBrainz & Cover Art Archive | Artist/release identification, genres, and album artwork | Core metadata from MusicBrainz; rate-limited to 1 req/sec |
| Wikidata, Wikipedia & Wikimedia Commons | Artist biographies and locally cached artist portraits | Wikipedia biographies are licensed under CC BY-SA 4.0; source URLs are exposed via `attribution` on `/api/v1/artists/:id` |
| LRCLIB | Optional synced and plain lyrics lookup | Queried on demand when local `.lrc` / embedded lyrics are absent |
| Apple / Google OIDC (Optional) | Optional Sign-In identity verification | Disabled unless configured by the server administrator |

---

## License & Trademarks

Maux Music Server is licensed under the Business Source License 1.1 (changing to Apache License 2.0 on the Change Date). See [LICENSE](LICENSE) for full terms. Binary `.deb` packages bundle the Node.js runtime under its MIT license (installed to `/usr/share/doc/maux-server/NODE_LICENSE`).

Maux Music Server is an independent project and is not affiliated with, endorsed by, or sponsored by Apple, Google, MusicBrainz, the Wikimedia Foundation, LRCLIB, ListenBrainz, or any other third-party service or trademark holder mentioned in this repository.
