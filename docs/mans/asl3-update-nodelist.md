# asl3-update-nodelist

## NAME
`asl3-update-nodelist` - Create (or update) the AllStarLink node connection database

## SYNOPSIS
Usage:

```
/usr/bin/asl3-update-nodelist
```

## DESCRIPTION
`asl3-update-nodelist` downloads the AllStarLink node database file to `/var/lib/asterisk/rpt_extnodes` from `https://snodes.allstarlink.org/diffnodes.php`, compressed, and only when it has changed since the last download.

The command reads `node_lookup_method` from `/etc/asterisk/rpt.conf` directly (not from `#include` or `#tryinclude` files) and adjusts its behavior:

`dns`: exits without downloading. `app_rpt` does not consult `rpt_extnodes`

`file`: downloads on every run

`both`: DNS is tried first by `app_rpt`, and `rpt_extnodes` is used only as failover. When DNS is healthy and `rpt_extnodes` was modified within the last 24 hours, the command exits without downloading. The throttle is bypassed when the file is missing, older than 24 hours, or DNS probing fails

See [Node Resolution](../adv-topics/noderesolution.md) for more on `node_lookup_method`.

The command is normally run every three minutes by `asl3-update-nodelist.timer` from `systemd`, which the package installs but does not enable:

```
sudo systemctl enable --now asl3-update-nodelist.timer
```

!!! warning "Run as the asterisk User"
    `asl3-update-nodelist` can be run by hand, but only as the `asterisk` user (`sudo -u asterisk asl3-update-nodelist`), or else problems will occur.

## ENVIRONMENT
`BOTH_UPDATE_INTERVAL`: seconds between throttled updates in `both` mode (default `86400`). DNS health is checked with an SOA query for `dns_node_domain` (or `nodes.allstarlink.org` if unset)

This variable may be set in the service unit environment. Use `sudo systemctl edit asl3-update-nodelist.service` to add override lines such as:

```ini
[Service]
Environment=BOTH_UPDATE_INTERVAL=43200
```

Do not edit `/usr/bin/asl3-update-nodelist` to change this value.

## FILES
`/var/lib/asterisk/rpt_extnodes`: the node connection database

## SEE ALSO
[`asl3-update-astdb`](asl3-update-astdb.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-update-nodelist/issues

## COPYRIGHT
Copyright (C) 2017 - 2025 AllStarLink under the terms of the GPL v3.
