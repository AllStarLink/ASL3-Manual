# asl-node-auth-check

## NAME
`asl-node-auth-check` - Check for `Asterisk/app_rpt` registration issues

## SYNOPSIS
Usage:

```
/usr/bin/asl-node-auth-check [-h] [--json] [--node <node>]
```

Optional arguments:

`-h`, `--help`: show a short help message and exit

`--json`: print the results as one JSON document on standard output and nothing else. See [JSON Output](#json-output)

`--node <node>`: check only node `<node>`. The configuration checks still cover every node. If `<node>` has no registration, the run is aborted

## DESCRIPTION
`asl-node-auth-check` checks for problems that stop a node from registering with AllStarLink, or from accepting connections from other nodes.

The check reads the node and registration configuration, asks several AllStarLink servers which public IP address they see, and then checks the registration, statistics and inbound reachability of each node. Each result is reported as `ok`, `info`, `warning` or `error`.

It must run as `root` or as the `asterisk` user:

```
sudo asl-node-auth-check
```

The same check is run by the **Diagnostics** page of the [ASL Web UI](../web-ui/diagnostics.md).

## EXIT STATUS
`0`: no errors were found. Warnings alone exit `0`

`1`: one or more errors were found

`2`: the run was aborted because it could not continue, for example when no nodes or registrations are configured, or registrations and node configuration do not match

`3`: not running as `root` or `asterisk`

## JSON OUTPUT
The document has schema version 1. Its top-level fields are:

`schema`: the schema version, `1`. Fields may be added within a version; their meaning does not change

`tool_version`: the ASL3 version of this tool

`started`, `finished`: ISO 8601 UTC timestamps

`result`: the worst level found (`ok`, `warning` or `error`; `info` findings alone give `ok`), or `aborted` if the run could not continue

`counts`: the number of findings at each level: `error`, `warning`, `ok` and `info`

`sections`: a list of sections in run order. Each has an `id` (`run`, `config`, `public_ip` or `node`), a `node` (the node number for `node` sections, otherwise `null`), `complete` (`false` when the section stopped early) and a list of `findings`

Each finding has:

`id`: a stable identifier such as `node.registration_state`. An id never changes meaning; new checks get new ids

`level`: one of `ok`, `info`, `warning` or `error`, as in the text output

`message`: the same text the text output prints

`data`: the values behind the message, such as addresses, ports, timestamps (ISO 8601 UTC) and round-trip times. An empty object when there are none

An aborted run still prints a complete document, with the finding that stopped it, and leaves out the sections that did not run.

## BUGS
Report bugs to https://github.com/AllStarLink/ASL3/issues

## COPYRIGHT
Copyright (C) 2026 Jason McCormick and AllStarLink under the terms of the AGPL v3.
