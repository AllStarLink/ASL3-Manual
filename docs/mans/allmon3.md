# allmon3

## NAME
`allmon3` - Monitor and communicate with AllStarLink Asterisk nodes

## SYNOPSIS
Usage:

```
/usr/bin/allmon3 [-h] [--nodes NODE[,NODE,...]] [--config CONFIG] [--webconfig WEBCONFIG] [--menuconfig MENUCONFIG] [--debug] [--debugmodule MODULE] [--version]
```

Optional arguments:

`-h`, `--help`: show help message and exit

`--nodes NODE[,NODE,...]`: only start the node(s) listed

`--config CONFIG`: path to the INI configuration for Allmon3 nodes. Default is `/etc/allmon3/allmon3.ini`

`--webconfig WEBCONFIG`: path to the INI configuration for web services. Default is `/etc/allmon3/web.ini`

`--menuconfig MENUCONFIG`: path to the INI configuration for menus. Default is `/etc/allmon3/menu.ini`

`--debug`: enable debug-level logging output

`--debugmodule MODULE`: enable debug-level logging only for the module specified

`--version`: print the version of the software

## DESCRIPTION
`allmon3` is the server process of [Allmon3](../allmon3/index.md). It polls the AMI port of each Asterisk node running `app_rpt` listed in `allmon3.ini`, and provides websockets for node status and voter status. It also provides a command websocket to execute commands on the AMI port, and serves the Allmon3 web interface's API.

`allmon3` is normally run by `systemd` as `allmon3.service`:

```
sudo systemctl restart allmon3
```

Each node gets a status websocket and a command websocket, and each voter its own websocket, on ports numbered in order from `WS_PORT_START` in `web.ini` (default `16700`). The port of each websocket is logged when `allmon3` starts:

```
sudo journalctl -u allmon3 | grep "starting"
```

Sending `SIGUSR1` to `allmon3` reloads the node, web, menu and security configuration.

See [Allmon3 Configuration](../allmon3/config.md) for the settings in the configuration files.

## FILES
`/etc/allmon3/allmon3.ini`: node configuration

`/etc/allmon3/web.ini`: web services configuration

`/etc/allmon3/menu.ini`: menu configuration

`/etc/allmon3/users`: user database, managed with [`allmon3-passwd`](allmon3-passwd.md)

## SEE ALSO
[`allmon3-passwd`](allmon3-passwd.md), [`allmon3-cmd-client`](allmon3-cmd-client.md), [`allmon3-status-client`](allmon3-status-client.md), [`allmon3-voter-client`](allmon3-voter-client.md)

## BUGS
Report bugs to https://github.com/AllStarLink/Allmon3/issues

## COPYRIGHT
Copyright (C) 2023 Jason McCormick and AllStarLink under the terms of the AGPL v3.
