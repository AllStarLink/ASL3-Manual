# allmon3-cmd-client

## NAME
`allmon3-cmd-client` - Send a command to a node through an Allmon3 command websocket

## SYNOPSIS
Usage:

```
/usr/bin/allmon3-cmd-client [-h] <host> <port> <passwd> "<cmd>"
```

Positional arguments:

`<host>`: FQDN or IP address of the Allmon3 server

`<port>`: port of the node's Allmon3 command websocket

`<passwd>`: the AMI (manager) password of the node, as set by `pass=` in `allmon3.ini`

`<cmd>`: command to execute, enclosed in double quotes

Optional arguments:

`-h`, `--help`: show help message and exit

## DESCRIPTION
`allmon3-cmd-client` is a test tool. It sends one command through the command websocket of a node in a running [`allmon3`](allmon3.md) and prints the reply, to check that the websocket is working. Exit with `Ctrl-C`.

Only commands starting with `core show`, `iax2`, `rpt`, `voter`, `database`, `susb` or `radio` are accepted; any other command is refused with an error.

The command websocket of each node uses the port after its status websocket. The ports are logged when `allmon3` starts (see [`allmon3`](allmon3.md)).

## EXAMPLE

```
allmon3-cmd-client localhost 16701 password "rpt stats 1999"
```

## SEE ALSO
[`allmon3`](allmon3.md), [`allmon3-status-client`](allmon3-status-client.md), [`allmon3-voter-client`](allmon3-voter-client.md)

## BUGS
Report bugs to https://github.com/AllStarLink/Allmon3/issues

## COPYRIGHT
Copyright (C) 2023 Jason McCormick and AllStarLink under the terms of the AGPL v3.
