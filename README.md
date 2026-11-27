# ssh-tool-catalog

The shared server catalog for teams using the [ssh-tool](https://github.com/fpenezic/ssh-tool) desktop app: one place for the team's folders, connections, port forwards and runbooks, kept in sync with everyone's ssh-tool, with access per folder and identity provider group. It never stores a secret: where a connection needs a password or key, it has a placeholder each person fills in once from their own password manager or key.

This repository carries the releases only (packages, binaries, container image, checksums and signatures). The source is not public.

Free for up to 10 active users; a licence raises that.

> Status: release candidates for the first release. The apt / dnf repository and the `releases/latest` download links below start working with the first stable release, `v0.1.0`; until then, take the files from the newest pre-release on the [releases page](https://github.com/fpenezic/ssh-tool-catalog-releases/releases).

## What it does

- **One shared list, always current**: folders, connections, forwards with bookmarks, placeholders for credentials, networks and jump hosts, documentation in Markdown. ssh-tool stays attached and sees changes within moments.
- **Access that follows your groups**: read, edit or manage per folder for your identity provider's groups (Microsoft Entra ID, Okta, Keycloak, any OpenID Connect), and a single connection shared on its own when someone needs just that server. Readers suggest edits, editors decide.
- **Every change kept**: history for every record, restore any version, roll a whole folder back to a moment.
- **Run by admins in a browser**: single sign-on set up and tested from the web UI, users and seats, backups, system health, catalog checks, an audit log, API tokens for scripts and webhooks to chat or your own systems.

## Install

Linux, amd64 or arm64. Tested on Debian 12 and 13, Ubuntu 24.04, Rocky Linux 9 and 10, and with Docker. Pick one of the ways below; the catalog then listens on `127.0.0.1:8080` (packages) or behind Caddy (Docker), and wants a TLS reverse proxy in front for real use.

### Debian, Ubuntu (apt)

The catalog is in the same signed repository as the ssh-tool app, so `apt upgrade` keeps it current.

```bash
curl -fsSL https://repo.sshtool.app/ssh-tool.asc | sudo gpg --dearmor -o /usr/share/keyrings/ssh-tool.gpg
echo 'deb [signed-by=/usr/share/keyrings/ssh-tool.gpg] https://repo.sshtool.app/deb stable main' \
  | sudo tee /etc/apt/sources.list.d/ssh-tool.list
sudo apt update && sudo apt install ssh-tool-catalog
```

### Fedora, RHEL, Rocky, Alma (dnf)

```bash
sudo tee /etc/yum.repos.d/ssh-tool.repo <<'EOF'
[ssh-tool]
name=ssh-tool
baseurl=https://repo.sshtool.app/rpm
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://repo.sshtool.app/ssh-tool.asc
EOF
sudo dnf install ssh-tool-catalog
```

The catalog is one static binary: it needs no desktop libraries, so unlike the app it installs on RHEL and its rebuilds too.

### After installing the package

```bash
sudoedit /etc/ssh-tool-catalog/catalog.env     # BASE_URL: the public https address; OIDC_* now or single sign-on later in the web UI
sudo systemctl enable --now ssh-tool-catalog
sudo cat /etc/ssh-tool-catalog/secrets/admin_password   # the local admin's first password
```

- The package creates `catalog.env` and the secrets (`secret_key`, `admin_password`) on first install and never overwrites them. Removing the package keeps configuration and data (`/var/lib/ssh-tool-catalog`).
- The service runs as a dynamic user in a hardened systemd sandbox and listens on `127.0.0.1:8080`. Put a TLS reverse proxy in front (Caddy, nginx, a load balancer) and set `TRUSTED_PROXIES` to its address. With Caddy, for example:

  ```
  catalog.example.com {
  	reverse_proxy 127.0.0.1:8080
  }
  ```

- Open the public address, sign in as `admin`, set the admin's own password and two-step sign-in under Administration, Admin account, then set up single sign-on under Administration, Sign-in.

### Docker Compose

Every release carries a compose setup for one host: the catalog image of that version and Caddy in front of it for TLS.

```bash
mkdir ssh-tool-catalog && cd ssh-tool-catalog
for f in compose.yaml Caddyfile env.example; do
  curl -fsSLO "https://github.com/fpenezic/ssh-tool-catalog-releases/releases/latest/download/$f"
done
cp env.example .env              # set CATALOG_HOST (must resolve here, ports 80/443 reachable for the certificate)
mkdir -p secrets && chmod 700 secrets
: > secrets/oidc_client_secret   # or the client secret from your identity provider
head -c 32 /dev/urandom | base64 > secrets/catalog_secret_key
head -c 18 /dev/urandom | base64 > secrets/admin_password
sudo chown 65532:65532 secrets/* && chmod 600 secrets/*   # the catalog runs as uid 65532 and must read them
docker compose up -d
```

Sign in at `https://<CATALOG_HOST>` as `admin` with the password in `secrets/admin_password`. To upgrade, take the newer release's `compose.yaml` and run `docker compose up -d` again.

The image alone: `ghcr.io/fpenezic/ssh-tool-catalog:<version>` (also `:<major>.<minor>` and `:latest` for releases), multi-arch, distroless, running as a non-root user.

### By hand

Download the `.deb`, `.rpm` or `tar.gz` (binary, systemd unit, example configuration) for your architecture from the [releases](https://github.com/fpenezic/ssh-tool-catalog-releases/releases) and install it with `apt install ./<file>`, `dnf install ./<file>`, or unpack it.

## Upgrades and backups

Upgrade with `apt upgrade` / `dnf upgrade`, or a newer `compose.yaml`. The catalog backs itself up every day and right before it migrates its database to a newer version, so an upgrade can always be undone from a backup. Configuration and secrets are never touched by an upgrade.

## Verifying a download

Each release has `SHA256SUMS` for every file:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

## Versions

Releases are `v0.Y.Z` until the first stable `v1.0.0`. Release candidates (`v0.Y.Z-rc.N`) are marked as pre-releases here, get only their own image tag and are never offered by the apt / dnf repository.
