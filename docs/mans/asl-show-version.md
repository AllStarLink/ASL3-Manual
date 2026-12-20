# asl-show-version

## NAME
`asl-show-version` - Report the versions of AllStarLink software

## SYNOPSIS
Usage:

```
/usr/bin/asl-show-version [ --asl | --whiptail ]
```

Optional arguments:

`--asl`: print only the AllStarLink (`app_rpt`) version, with no newline

`--whiptail`: show the full report in a whiptail message box

## DESCRIPTION
`asl-show-version` reports the version of the operating system, kernel, Asterisk and AllStarLink (`app_rpt`), and the installed AllStarLink Debian packages and their versions. Include its output in bug reports and support requests.

It must be run as `root`, or as a user that can write to Asterisk's control socket (`/var/run/asterisk/asterisk.ctl`), because it asks the running Asterisk for the `app_rpt` version.

## EXAMPLE

```
sudo asl-show-version
```

## SEE ALSO
[`asl-menu`](asl-menu.md), [`asl-check-install`](asl-check-install.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-menu/issues

## COPYRIGHT
Copyright (C) 2024 AllStarLink Inc. under the terms of the GPL v3.
