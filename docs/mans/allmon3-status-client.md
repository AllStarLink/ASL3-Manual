# allmon3-status-client

## NAME
`allmon3-status-client` - Monitor the output of an Allmon3 status websocket

## SYNOPSIS
Usage:

```
/usr/bin/allmon3-status-client [-h] [--node <node>] <host> <port>
```

Positional arguments:

`<host>`: FQDN or IP address of the Allmon3 server

`<port>`: port of the node's Allmon3 status websocket

Optional arguments:

`-h`, `--help`: show help message and exit

`--node <node>`: print only messages for `<node>`

## DESCRIPTION
`allmon3-status-client` is a test tool. It listens to the status websocket of a node in a running [`allmon3`](allmon3.md) and prints all the status messages it broadcasts, or only those for `<node>` if `--node` is given. Exit with `Ctrl-C`.

The ports are logged when `allmon3` starts (see [`allmon3`](allmon3.md)).

## EXAMPLE

```
allmon3-status-client localhost 16700
```

## SEE ALSO
[`allmon3`](allmon3.md), [`allmon3-cmd-client`](allmon3-cmd-client.md), [`allmon3-voter-client`](allmon3-voter-client.md)

## BUGS
Report bugs to https://github.com/AllStarLink/Allmon3/issues

## COPYRIGHT
Copyright (C) 2023 Jason McCormick and AllStarLink under the terms of the AGPL v3.
