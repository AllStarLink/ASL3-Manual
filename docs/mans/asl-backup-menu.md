# asl-backup-menu

## NAME
`asl-backup-menu` - Backup AllStarLink node configuration

## SYNOPSIS
Usage: 
```
        /usr/bin/asl-backup-menu --help
        /usr/bin/asl-backup-menu [ --debug ] [ --sub-menu ] [ menu ]
        /usr/bin/asl-backup-menu [ --debug ] backup [ --post-exec <command> ] [ --no-prompt ] [ --local-only ]
        /usr/bin/asl-backup-menu [ --debug ] backup-local
        /usr/bin/asl-backup-menu [ --debug ] ( restore-local | restore-asl | restore-factory )
        /usr/bin/asl-backup-menu [ --debug ] remove
```

Required arguments:

None.

Optional arguments:

`--help`: show usage

`--debug`: log actions to `/tmp/asl-backup-menu.log`

`--sub-menu`: run as a "sub menu", normally invoked by `asl-menu`

`menu`: open the interactive menu (the default when no command is given)

`backup`: create a local backup to `/var/asl-backups` and prompt to backup to `backup.allstarlink.org` (via menu)

`backup-local`: create an immediate local backup to `/var/asl-backups` (no menu)

`restore-local`: restore all config files from a previously created local backup archive

`restore-asl`: restore all config files from a previously created `backup.allstarlink.org` archive

`restore-factory`: restore all config files in `/etc/asterisk` to defaults

`remove`: delete locally stored backup archives

`--post-exec <command>`: with `backup`, run `<command>` after a local backup has completed

`--no-prompt`: turn off all menu interactions and prompts

`--local-only`: with `backup`, do not save the backup archive to `backup.allstarlink.org`
   
## DESCRIPTION
asl-backup-menu - Backup AllStarLink node configuration

The `asl-backup-menu` utility is normally invoked via [`asl-menu`](../user-guide/menu.md). However, it can be invoked from the Linux CLI with `sudo asl-backup-menu` by itself, or with any of the supported command line options.

The "Create" option will create a backup archive of your configuration. The archive will be stored locally in the `/var/asl-backups` directory in `.tgz` format. After the backup is created you will have the option to upload to archive to an AllStarLink backup server. The `/var/asl-backups` directory will be created automatically, if it doesn't already exist.

!!! warning "Maximum Archive Size"
    The maximum backup archive size permitted to be uploaded to `backup.allstarlink.org` is 2Mb. 

!!! note "Post-Processing"
    If `asl-backup-menu` is run with the `--post-exec <command>` argument, `<command>` is run after a local backup has been completed. The path of the backup archive is passed to the command as its first argument. The command should `exit 0` on success, and exit non-zero if any errors were encountered.

    For example, to make a backup without any prompts, keep it only on the node, and then copy it elsewhere with your own script:

    ```
    sudo asl-backup-menu backup --no-prompt --local-only --post-exec /usr/local/bin/copy-backup
    ```

The "Restore" options will allow you to restore an AllStarLink configuration from a previously saved backup. The backup archive will be from either local storage or from the AllStarLink backup server. You also have the option to restore the ASL3 "default" configuration.

!!! note "Restore Updates"
    After a backup is restored, `asl-backup-menu` runs `dpkg-reconfigure asl3-asterisk-config` so that the restored files are updated for the installed ASL3 version, as a package upgrade would update them. A backup made on an older version of ASL3 then keeps working (for example, `dahdi/pseudo` channels become `Local/pseudo`).

!!! note "Asterisk During a Restore"
    If Asterisk is running, `asl-backup-menu` stops it before restoring a backup and starts it again afterwards. Asterisk keeps `/var/lib/asterisk/astdb.sqlite3` (the node access lists) open while it runs, and would otherwise go on using the old database.

!!! note "Restore Factory"
    The `restore-factory` option (and it's related menu item) will re-install the `asl3-asterisk-config` package, overwriting all the `.conf` files in `/etc/asterisk` with their default versions. `asl-backup-menu` will *try* and keep the `secret` in `/etc/asterisk/manager.conf` when it re-installs the config files. **Asterisk must be restarted after this process to re-initialize with the new defaults.**

The "Delete" option will allow you to remove any of your locally stored backups.

The "Edit" option will allow you to view and/or update the file (and directory) path names that will be included in a backup archive. This information is stored in `/var/asl-backups/asl-backup-files`. The default `asl-backup-files` will be created the first time `asl-backup-menu` is run.

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-menu/issues

## COPYRIGHT
Copyright (C) 2025 Allan Nathanson and AllStarLink under the terms of the AGPL v3.