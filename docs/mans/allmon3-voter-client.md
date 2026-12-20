# allmon3-voter-client

## NAME
`allmon3-voter-client` - Monitor the output of an Allmon3 voter websocket

## SYNOPSIS
Usage:

```
/usr/bin/allmon3-voter-client [-h] <host> <port>
```

Positional arguments:

`<host>`: FQDN or IP address of the Allmon3 server

`<port>`: port of the voter's Allmon3 websocket

Optional arguments:

`-h`, `--help`: show help message and exit

## DESCRIPTION
`allmon3-voter-client` is a test tool. It listens to the websocket of a voter in a running [`allmon3`](allmon3.md) and prints all the voter status messages it broadcasts. Exit with `Ctrl-C`.

Voters are listed with `voters=` in `allmon3.ini`. The ports are logged when `allmon3` starts (see [`allmon3`](allmon3.md)).

## SEE ALSO
[`allmon3`](allmon3.md), [`allmon3-cmd-client`](allmon3-cmd-client.md), [`allmon3-status-client`](allmon3-status-client.md)

## BUGS
Report bugs to https://github.com/AllStarLink/Allmon3/issues

## COPYRIGHT
Copyright (C) 2023 Jason McCormick and AllStarLink under the terms of the AGPL v3.
