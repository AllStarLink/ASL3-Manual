# asl-telemetry

## NAME
`asl-telemetry` - Send anonymous AllStarLink usage data to the AllStarLink project

## SYNOPSIS
Usage:

```
/usr/bin/asl-telemetry [-h] [-d] [-c <config>] [-u <url>]
```

Optional arguments:

`-h`: show usage

`-d`: display the data that would be sent, and exit without sending it

`-c <config>`: use an alternate config file. Default is `/etc/asl-telemetry`

`-u <url>`: send to a different URL (for development only)

## DESCRIPTION
`asl-telemetry` sends anonymous usage data from AllStarLink v3+ servers to the AllStarLink project. It only gathers and sends data about servers with nodes that are configured to register with allstarlink.org. Private nodes and servers that do not register are ignored, as are servers where Asterisk is not running.

The following data is sent:

* a random unique ID (UUID version 4), stored in `/etc/asl-telemetry`
* Asterisk and `app_rpt` version information
* the list of nodes on the server
* the registration type of each node (HTTP or IAX2)
* the channel type of each node
* Asterisk uptime and reload time
* OS platform information
* the architecture type
* the list of installed packages related to ASL3 (`allmon3*`, `asl*`)

To see exactly what is sent from your server:

```
sudo asl-telemetry -d
```

`asl-telemetry` must run as `root`. It is normally run once a day (and two minutes after boot) by `asl-telemetry.timer`. To stop sending usage data, disable the timer:

```
sudo systemctl disable --now asl-telemetry.timer
```

## FILES
`/etc/asl-telemetry`: holds the server's random unique ID (`ASL_UUID=`)

## BUGS
Report bugs to https://github.com/AllStarLink/ASL3/issues

## COPYRIGHT
Copyright (C) 2024 Jason McCormick and AllStarLink under the terms of the AGPL v3.
