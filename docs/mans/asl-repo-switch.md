# asl-repo-switch

## NAME
`asl-repo-switch` - Change the AllStarLink package repository channels

## SYNOPSIS
Usage:

```
/usr/bin/asl-repo-switch
/usr/bin/asl-repo-switch -l ( main | beta | devel )
/usr/bin/asl-repo-switch -r
/usr/bin/asl-repo-switch -h
```

Optional arguments:

`-l <level>`: use the `main` channel only, `main` and `beta`, or `main`, `beta` and `devel`

`-r`: reset `/etc/apt/sources.list.d/allstarlink.list` to the stock file (the `main` channel only)

`-h`: show usage

With no arguments, print the release and channels that are enabled.

## DESCRIPTION
The AllStarLink package repository has three channels (components):

`main`: production releases

`beta`: packages being tested before release

`devel`: development packages

!!! warning "devel Channel"
    Do not use `devel` unless a developer has asked you to.

`asl-repo-switch` sets which channels `apt` uses, by rewriting `/etc/apt/sources.list.d/allstarlink.list`. It must be run as `root`. Run `sudo apt update` afterwards to refresh the package lists.

The `-l` and `-r` options cannot be used together.

See [Beta Testing](../user-guide/betatest.md) for more on the beta channel.

## EXAMPLE
To install the beta packages once and then go back to the main channel:

```
sudo asl-repo-switch -l beta
sudo apt update
sudo apt upgrade -y
sudo asl-repo-switch -l main
```

## FILES
`/etc/apt/sources.list.d/allstarlink.list`: the `apt` source for the AllStarLink repository

`/etc/apt/keyrings/allstarlink.gpg`: the repository's signing key

## BUGS
Report bugs to https://github.com/AllStarLink/asl-apt-repos/issues

## COPYRIGHT
Copyright (C) AllStarLink under the terms of the AGPL v3.
