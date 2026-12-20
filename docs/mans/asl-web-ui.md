# asl-web-ui

## NAME
`asl-web-ui` - Web management interface for AllStarLink nodes

## SYNOPSIS
Usage:

```
systemctl ( start | stop | restart | status ) asl-web-ui
```

## DESCRIPTION
`asl-web-ui` is a browser-based interface for managing an AllStarLink 3 node server: setting up nodes, Asterisk settings, backups, diagnostics, radio interface tuning, and (for experienced users) the raw configuration files. It does everything the `asl3-menu` tools ([`asl-menu`](../user-guide/menu.md), `node-setup`, [`asl-backup-menu`](asl-backup-menu.md)) do, works on the same files, and is built to tolerate files edited by hand or by those tools.

It is served by Apache or nginx at `/asl-web-ui/` and talks to the `asl-web-ui` service through the Unix socket `/run/asl-web-ui/web.sock`.

See [ASL Web UI](../web-ui/index.md) for how to install and use it.

## USERS
Log in with a Linux account on the server. The account must be a member of the `asl-web-ui` group:

```
sudo usermod -aG asl-web-ui USERNAME
```

Removing someone from the group takes effect on their next request. Logins go through PAM (service `asl-web-ui`, `/etc/pam.d/asl-web-ui`), so PAM modules such as one-time codes work as for SSH. The `root` account cannot log in.

Restarting or stopping Asterisk, rebooting, shutting down, restoring a backup, restoring the default configuration, removing a node, fixing file ownership and changing Allmon3's users ask for the password again if it was entered more than ten minutes earlier.

## PROCESSES
`asl-web-ui.service`: the web service, as user `asterisk`, sandboxed by `systemd`; it can write only `/etc/asterisk` and its state directory. Started on demand by `asl-web-ui.socket`

`asl-web-ui-auth@.service`: one `root` process per login (socket `asl-web-ui-auth.socket`, reachable only by `asterisk`): the PAM conversation and the group check

`asl-web-ui-priv@.service`: one `root` process per privileged request (socket `asl-web-ui-priv.socket`, reachable only by `asterisk`): backups, restores, the default configuration, Allmon3's settings and users, the SA818 radio module, HTTPS and Let's Encrypt certificates in Apache, ownership fixes in `/etc/asterisk`, the network interface list, the ASL3 appliance's fallback access point, and the 44Net Connect tunnel. Every request is authorized with polkit (`pkcheck`) for the calling process

Starting, stopping and restarting `asterisk`, `allmon3` and `asl3-update-nodelist`, rebooting and powering off use `systemctl`, allowed for the `asterisk` user by the polkit rule below.

## POLKIT
`/usr/share/polkit-1/actions/org.allstarlink.asl-web-ui.policy`: the privileged helper's actions, `org.allstarlink.asl-web-ui.*` (default: administrators only)

`/usr/share/polkit-1/rules.d/50-asl-web-ui.rules`: grants those actions, and the service and power actions above, to the `asterisk` user. To restrict them, add a rule with a lower number in `/etc/polkit-1/rules.d/` that returns `polkit.Result.NO`

## FILES
`/etc/asl-web-ui/asl-web-ui.ini`, `/etc/asl-web-ui/conf.d/*.ini`: settings for `asl-web-ui`: the main file, then each file in `conf.d` in name order (later files win). Other packages put their settings in `conf.d`. Restart the service after changing them

`/etc/apache2/conf-available/asl-web-ui.conf`: Apache configuration, enabled with `a2enconf asl-web-ui`

`/etc/asl-web-ui/nginx.conf`: nginx configuration. Add `include /etc/asl-web-ui/nginx.conf;` inside the `server { }` block of your site and reload nginx

`/etc/allmon3/`: Allmon3's settings, changed on the Allmon3 page through the privileged helper. Each change restarts `allmon3`

`/etc/apache2/sites-available/asl-web-ui-https.conf`: written by the HTTPS page for the names of the Let's Encrypt certificate (port 80 site with the optional redirect, port 443 site with the certificate). The certificate itself is managed by `certbot` in `/etc/letsencrypt`. Not used when `apache_vhosts` is `external`

`/etc/asl-web-ui/apache-tls.conf`: with `apache_vhosts = external` in the `[https]` section of the settings, another package (the ASL3 appliance) owns Apache's sites, and its port 443 site includes this file. The HTTPS page writes only this file: the Let's Encrypt certificate and certbot's `/etc/letsencrypt/options-ssl-apache.conf`, or the self-signed certificate if the Let's Encrypt one is gone. The other package's port 80 site must be the default one and provides the redirect to HTTPS. `/usr/libexec/asl-web-ui/asl-web-ui-https-sync`, run by the packages, moves the certificate between this file and `asl-web-ui-https.conf` when the setting changes

`/etc/sa818.conf`: the SA818 radio module's settings, shared with [`sa818-menu`](sa818-menu.md) (same format), and programmed into the module with [`sa818`](sa818.md)

`/usr/libexec/asl3/fallback-ap*`, `fallback-ap.timer`: the fallback access point of `asl3-appliance-pc` or `asl3-appliance-pi`. The Network page offers it only when these are installed, and enables or disables the timer. Its settings stay in `/etc/default/fallback-ap`

`/etc/NetworkManager/system-connections/44net-connect.nmconnection`: the 44Net Connect tunnel (on the ASL3 appliance only): a NetworkManager WireGuard connection on interface `wg44net` in the firewalld zone `44NetConnect`, written by the 44Net Connect page. It holds the tunnel's private key, so it is never included in backups or restored from them. In split-routing mode, `asl-web-ui-net44-routes.timer` keeps the routes to the AllStarLink servers up to date

`/var/asl-backups/`: backups, shared with [`asl-backup-menu`](asl-backup-menu.md) (same names and format). The include list is `/var/asl-backups/asl-backup-files`. The web interface can add paths in `/etc/asterisk` and `/var/lib/asterisk` to it, and those in the default list; add any other path by editing the file. Archives made by `asl-web-ui` are readable only by `root` and the `asterisk` group

`/var/lib/asl-web-ui/snapshots/`: a copy of every file before `asl-web-ui` changed it, with a manifest (the last 50 changes)

`/var/lib/asl-web-ui/audit.jsonl`: who changed what, when, which files, the snapshot, and the result

`/var/lib/asl-web-ui/connectivity.json`: the last node connectivity check ([`asl-node-auth-check`](asl-node-auth-check.md))

## SECURITY
Logins are refused over plain HTTP unless `allow_insecure_http` is set in `asl-web-ui.ini`. Configure HTTPS in the web server instead; consider HSTS and limiting access by address if the server is reachable from the internet. Sessions are kept in memory, so restarting the service logs everyone out. Failed logins are slowed down per address and per user and are logged to the journal.

Restoring a backup writes only the paths in the include list, refuses absolute paths, `..`, links leading elsewhere and special files, never takes file ownership from the archive, and saves the current configuration as a backup first. After the files are written, `dpkg-reconfigure asl3-asterisk-config` updates them for the installed ASL3 version, as a package upgrade would; if that fails, the restore stands and the job log says so.

## SEE ALSO
[`asl-menu`](../user-guide/menu.md), [`asl-backup-menu`](asl-backup-menu.md), [`asl-node-auth-check`](asl-node-auth-check.md), [`sa818-menu`](sa818-menu.md), `certbot`(1), `pkcheck`(1), `polkit`(8)

## BUGS
Report bugs to https://github.com/AllStarLink/asl-web-ui/issues

## COPYRIGHT
Copyright (C) 2026 AllStarLink, Inc. and contributors, under the terms of the GNU Affero General Public License, version 3.
