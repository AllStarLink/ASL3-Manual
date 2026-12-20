# node-setup

## NAME
`node-setup` - Text-based menu for setting up AllStarLink nodes

## SYNOPSIS
Usage:

```
/usr/bin/node-setup [ --debug ] [ --sub-menu ]
```

Optional arguments:

`--debug`: log actions to `/tmp/node-setup.log`

`--sub-menu`: run as a "sub menu", normally invoked by [`asl-menu`](asl-menu.md)

## DESCRIPTION
`node-setup` is the text-based (whiptail) menu for setting up the AllStarLink nodes on a server. It is normally run from the <mark>Node Settings</mark> item of [`asl-menu`](asl-menu.md), but can be run on its own as `root`:

```
sudo node-setup
```

See [CLI Menu](../user-guide/menu.md#node-settings) for a walk through the menus.

The Node Setup Main Menu offers:

`AllStar Node Setup Menu`: select a node, or add or remove one, and set it up

`Restart Asterisk`: restart Asterisk so that changes take effect; marked "Needed" after a change

`Update Asterisk AMI password`: change the `secret` in `manager.conf`

`Update Asterisk IAX port`: change the IAX2 port in `iax.conf`

`Backup and Restore Menu`: run [`asl-backup-menu`](asl-backup-menu.md)

`Main Menu Instructions`: information about the menu

The AllStar Node Setup Menu for a node sets:

* the node number, node password and callsign
* the radio interface (for example SimpleUSB or USBRadio) and duplex type
* whether node status is posted to `stats.allstarlink.org`
* the node access list: limit connections to specific nodes (or calls), or block connections from them
* the interface tuning CLI ([`simpleusb-tune-menu`](simpleusb-tune-menu.md) or [`radio-tune-menu`](radio-tune-menu.md))
* customizations: optional settings from `/etc/asterisk/custom`, such as settings for a particular interface (for example SHARI or AIOC), a GPIO pin asserted when keyed, hotspot wait times or audio archiving. Customizations are available for nodes set up from the menu's templates

## FILES
`/etc/asterisk/custom/`: available customizations

`/etc/asterisk/`: the configuration files that are changed, mainly `rpt.conf`, `rpt_http_registrations.conf`, `iax.conf`, `manager.conf` and the radio interface's `.conf` file

`/tmp/node-setup.log`: log written with `--debug`

## SEE ALSO
[`asl-menu`](asl-menu.md), [`asl-backup-menu`](asl-backup-menu.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-menu/issues

## COPYRIGHT
Copyright (C) AllStarLink and contributors under the terms of the AGPL v3.
