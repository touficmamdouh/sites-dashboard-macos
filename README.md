# sites-dashboard (macOS)

Local development dashboard for managing websites and services on macOS:
a Typer/Rich CLI plus a Textual TUI (`sites dashboard`) to list, enable/disable,
create, back up, restore, snapshot, export and update local sites, and to
start/stop/restart the services behind them.

This repository is the **macOS port**. Paths and service management are
detected at runtime (MacPorts prefix, launchd services), nothing is hardcoded
to one machine.

## Requirements

- macOS (Apple Silicon or Intel)
- [MacPorts](https://www.macports.org) with `nginx`, `php83`, a versioned
  MariaDB server port (e.g. `mariadb-11.8-server`), Mailpit **with the UI
  variant**, and `mkcert` (optional, for local HTTPS on `.test` domains):

  ```sh
  sudo port install nginx php83 mariadb-11.8-server mailpit +ui mkcert
  ```

  > Without `+ui`, Mailpit serves no UI assets (`/dist/app.js` → 404) and
  > http://127.0.0.1:8025 stays blank.

- Python 3.11+

## How to run (reference setup: MacPorts, prefix `/opt/local`)

### 1. Copy the app and create its venv

```sh
cp -R sites-dashboard-macos ~/.local/share/sites-dashboard
cd ~/.local/share/sites-dashboard
python3 -m venv venv
venv/bin/pip install typer rich textual
```

### 2. Put `sites` / `newsite` on your PATH

```sh
mkdir -p ~/.local/bin
cat > ~/.local/bin/sites <<'EOF'
#!/bin/sh
exec "$HOME/.local/share/sites-dashboard/venv/bin/python" "$HOME/.local/share/sites-dashboard/bin/sites" "$@"
EOF
sed 's|/sites"|/newsite"|' ~/.local/bin/sites > ~/.local/bin/newsite
chmod +x ~/.local/bin/sites ~/.local/bin/newsite
mkdir -p ~/www ~/.config/sites-dashboard/logs
```

Make sure `~/.local/bin` is on your `PATH` (e.g. in `~/.zprofile`).

### 3. Generate the nginx config and start nginx

```sh
APP="$HOME/.local/share/sites-dashboard"
sed "s|__SITES_DASHBOARD_DIR__|$APP|g" "$APP/etc/nginx/nginx.conf.in" > "$APP/etc/nginx/nginx.conf"
sed "s|__SITES_DASHBOARD_DIR__|$APP|g" "$APP/etc/nginx/servers/sites-dashboard.conf.in" > "$APP/etc/nginx/servers/sites-dashboard.conf"
mkdir -p "$APP/etc/nginx/sites-available" "$APP/etc/nginx/sites-enabled"
```

Render `packaging/macos/com.sites-dashboard.nginx.plist.in` (substitute
`${owner}`, `${group}`, `${nginx}`=`/opt/local/sbin/nginx`, `${config}`=
`$APP/etc/nginx/nginx.conf`, `${stdout}`/`${stderr}`=log paths under
`~/.config/sites-dashboard/logs/`), install it as
`/Library/LaunchDaemons/com.sites-dashboard.nginx.plist`, then:

```sh
sudo launchctl bootstrap system /Library/LaunchDaemons/com.sites-dashboard.nginx.plist
```

### 4. PHP-FPM pool + services

Point PHP-FPM at loopback port 9001 with a pool file
`/opt/local/etc/php83/php-fpm.d/sites-dashboard.conf`:

```ini
[sites_dashboard]
user = YOURUSER
group = staff
listen = 127.0.0.1:9001
pm = ondemand
pm.max_children = 5
pm.process_idle_timeout = 10s
listen.allowed_clients = 127.0.0.1
```

Load the MacPorts services (MariaDB needs its data directory initialized
first, per the MacPorts MariaDB docs):

```sh
sudo port load mariadb-11.8-server
sudo port load php83-fpm
```

### 5. Mailpit as a user LaunchAgent

Create `~/Library/LaunchAgents/com.sites-dashboard.mailpit.plist` running
`/opt/local/bin/mailpit --smtp 127.0.0.1:1025 --listen 127.0.0.1:8025`
(`KeepAlive` + `RunAtLoad`), then load it:

```sh
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.sites-dashboard.mailpit.plist
```

### 6. Use it

```sh
sites dashboard            # interactive TUI (the dashboard)
sites list                 # sites + service status
sites check                # HTTP-check all enabled sites
sites services             # nginx, mailpit, mariadb, php-fpm status
sites create example.test  # new site (add --wp for WordPress)
sites backup example.test  # backup to ~/backups/example.test/<timestamp>/
mkcert -install            # once, so browsers trust local HTTPS certs
```

Ports used: nginx `80`/`443`, Mailpit UI `8025` + SMTP `1025`,
PHP-FPM `127.0.0.1:9001`, MariaDB on its unix socket. Defaults:
sites root `~/www`, backups `~/backups` (override with `SITES_WEBROOT` /
`SITES_BACKUP`).

## Layout

| Path | What |
| --- | --- |
| `bin/sites` | CLI (`list`, `check`, `services`, `create`, `backup`, `restore`, `update-wordpress`, `ssl`, `export`, `fix-permissions`, `dashboard`, …) |
| `bin/newsite` | Site creation helper (nginx vhost, hosts entries, database, optional WordPress) |
| `bin/sites_config.py` / `bin/sites_platform.py` | Runtime detection and per-platform service management (launchd/MacPorts here) |
| `etc/nginx/*.in` | nginx config templates — replace `__SITES_DASHBOARD_DIR__` with the real app directory when installing |
| `packaging/macos/` | launchd plist template for the nginx daemon |
| `uninstall.sh` | Removes a recorded installation (`--delete-data` also removes sites/backups) |

Generated per-site vhosts live in `etc/nginx/sites-available/` at runtime and
are intentionally not part of this repository.
