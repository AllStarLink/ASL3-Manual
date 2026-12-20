# asl3-update-astdb

## NAME
`asl3-update-astdb` - Create (or update) the AllStarLink node information database

## SYNOPSIS
Usage:

```
/usr/bin/asl3-update-astdb
```

## DESCRIPTION
`asl3-update-astdb` downloads the AllStarLink node information database file to `/var/lib/asterisk/astdb.txt`.

The database is used by some web applications to provide more information about connected nodes. It includes the callsign, frequency and location of each registered node. Use this command rather than a special version for every third-party application (e.g. Supermon, AllScan).

If `/etc/asterisk/privatenodes.txt` exists, its lines are added to the start of the database, so private nodes can be given a description too. The file uses the same format as `astdb.txt`.

When `/var/log/asterisk`, `/var/www/html/supermon` or `/var/www/html/allscan` exists, a link named `astdb.txt` pointing to `/var/lib/asterisk/astdb.txt` is made in it.

The command is normally run at boot and every six hours by `asl3-update-astdb.service` and `asl3-update-astdb.timer`. It can be run by hand, but only as `root`.

!!! note "Enabling the Timer"
    By default, both the service and the timer are disabled. If you install one of the web applications that uses `astdb.txt`, enable (and start) them:

    ```
    sudo systemctl enable asl3-update-astdb.service
    sudo systemctl enable --now asl3-update-astdb.timer
    ```

## FILES
`/var/lib/asterisk/astdb.txt`: the node information database

`/etc/asterisk/privatenodes.txt`: optional entries for private nodes

## SEE ALSO
[`asl3-update-nodelist`](asl3-update-nodelist.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-update-nodelist/issues

## COPYRIGHT
Copyright (C) 2016 - 2024 AllStarLink under the terms of the GPL v3.
