# asl-menu

## NAME
`asl-menu` - Text-based menu for configuring an AllStarLink node

## SYNOPSIS
Usage:

```
/usr/bin/asl-menu [ --debug ]
```

Optional arguments:

`--debug`: log actions to `/tmp/asl-menu.log`, and pass `--debug` on to [`node-setup`](node-setup.md) and [`asl-backup-menu`](asl-backup-menu.md)

## DESCRIPTION
`asl-menu` is the main text-based (whiptail) menu for configuring an AllStarLink node. It must be run as `root`:

```
sudo asl-menu
```

See [CLI Menu](../user-guide/menu.md) for a walk through the menus.

The main menu offers:

`Node Settings`: set up nodes with [`node-setup`](node-setup.md)

`Enter a bash shell as root`: start a `root` shell; type `exit` to return to the menu

`Enter the Asterisk CLI`: start `asterisk -r`; type `exit` to return to the menu

`Show System Version Numbers`: the output of [`asl-show-version`](asl-show-version.md)

`Diagnostics Menu`: ping a public DNS server, check the registration server, show the Asterisk version and AllStar registrations, start, stop or restart Asterisk, and check or restart the `asl3-update-nodelist` service

`Expert Configuration Menu`: edit `rpt.conf`, `rpt_http_registrations.conf`, `iax.conf`, `extensions.conf`, `modules.conf`, `manager.conf`, `echolink.conf`, `usbradio.conf`, `simpleusb.conf`, `voter.conf` or `savenode.conf`, and restart Asterisk. The editor is `sensible-editor`, or `$EDITOR`, or `nano`. Asterisk is marked as needing a restart after an Asterisk configuration file is changed

`Logout/Reboot/Shutdown`: shut down or reboot the server, restart Asterisk, or log out

`Enable/disable ASL Menu at login`: add `sudo /usr/bin/asl-menu` to, or remove it from, the `~/.bashrc` of the user who ran `sudo`, so the menu starts at login

`Backup and Restore Menu`: run [`asl-backup-menu`](asl-backup-menu.md)

`Information and help text`: information about the menu

## FILES
`/etc/asterisk/`: the configuration files that are set up and edited

`/tmp/asl-menu.log`: log written with `--debug`

## SEE ALSO
[`node-setup`](node-setup.md), [`asl-backup-menu`](asl-backup-menu.md), [`asl-show-version`](asl-show-version.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-menu/issues

## COPYRIGHT
Copyright (C) AllStarLink and contributors under the terms of the AGPL v3.
