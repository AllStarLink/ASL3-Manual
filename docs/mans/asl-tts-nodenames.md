# asl-tts-nodenames

## NAME
`asl-tts-nodenames` - Make spoken callsign files for `app_rpt` node announcements

## SYNOPSIS
Usage:

```
/usr/bin/asl-tts-nodenames [ -n <node>[=<text>] ]... [ -f <file> ]... [ --local ] [ --all ] [ options ]
```

### Choosing Nodes
`-n <node>`, `--node <node>`: one node, callsign from the node database; may be given more than once

`-n <node>=<text>`: one node with the given callsign or words, e.g. `-n 1999=N0CALL` or `-n 1999="Main Street repeater"`

`-f <file>`, `--file <file>`: nodes from a file of `node|callsign|description|location` or `node callsign` lines; may be given more than once

`--local`: the nodes defined in [`rpt.conf`](../config/rpt_conf.md)

`--all`: every node in the database (see the warning below)

`--nodedb <url|file>`: use another node database. Default is `https://allmondb.allstarlink.org/`

`--rpt-conf <file>`: the `rpt.conf` to read for `--local`

`--refresh`: download the node database again

Options may be combined; `-n` and `-f` entries win over the database.

### Output Options
`-T <template>`, `--template <template>`: the words to say. Default is `{callsign}`. See [What Is Said](#what-is-said)

`--style letters|phonetic`: how to spell callsigns

`-v <voice>`, `--voice <voice>`: voice, as for [`asl-tts`](asl-tts.md)

`-s <speaker>`, `--speaker <speaker>`: speaker id or name, as for [`asl-tts`](asl-tts.md)

`-l <speed>`, `--length-scale <speed>`: length scale, as for [`asl-tts`](asl-tts.md)

`-F <formats>`, `--formats <formats>`: comma list of formats. Default is `ulaw`

`-o <dir>`, `--output-dir <dir>`: output directory. Default is `/var/lib/asterisk/sounds/custom/nodenames`

### Actions
`--force`: rebuild every file

`--prune`: delete files for nodes not selected this time

`--dry-run`: show what would be said

## DESCRIPTION
When `app_rpt` announces a node, for example "node 2 0 0 0 connected", it first looks for a sound file named after the node number in its nodenames directory, and plays that instead of "node" and the digits. `asl-tts-nodenames` makes those files with a piper voice, so connections are announced by callsign: "W B 6 N I L connected".

Callsigns are looked up in the AllStarLink node database ([https://allmondb.allstarlink.org/](https://allmondb.allstarlink.org/), cached for a day), or given on the command line or in a file. Callsigns are spelled out letter by letter, or with the phonetic alphabet with `--style phonetic`.

Files go to `/var/lib/asterisk/sounds/custom/nodenames`. Point `app_rpt` at that directory in the node's stanza in `/etc/asterisk/rpt.conf` and reload:

```
nodenames = /var/lib/asterisk/sounds/custom/nodenames
```

Running the same command again only makes files whose words or voice settings changed, so it can run from `cron` to follow callsign changes in the node database. `--prune` also removes files this tool made for nodes that were not selected this time.

!!! warning "All Nodes"
    `--all` makes a file for every node in the database. That is over 40,000 files and several hundred megabytes; it takes about an hour on a PC and several hours on a Raspberry Pi.

## WHAT IS SAID
`-T <template>` sets the words; the default is `{callsign}`. Fields:

* `{callsign}`: the callsign, spelled out
* `{callsign_raw}`: the callsign as written
* `{node}`: the node number, digit by digit
* `{node_raw}`: the node number as written
* `{description}`, `{location}`: from the node database

For example: `-T "node {node}, {callsign}"` or `-T "{callsign}, {location}"`. Text that is not a callsign (such as "Main Street repeater") is said as written.

## FILES
`/etc/asl3-tts/asl3-tts.conf`: defaults in `[nodenames]`

`<dir>/.asl3-tts-nodenames.json`: record of the words in each file

## EXAMPLE

```
sudo asl-tts-nodenames --local -n 2000 -n 27339
sudo asl-tts-nodenames -n 1999=N0CALL --style phonetic -T "{callsign}, {description}"
sudo asl-tts-nodenames -f my-friends.txt --prune
```

## SEE ALSO
[`asl-tts`](asl-tts.md), [`asl-tts-voice`](asl-tts-voice.md), [`asl-tts-soundpack`](asl-tts-soundpack.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-tts/issues

## COPYRIGHT
Copyright (C) 2026 Jason McCormick and AllStarLink under the terms of the MIT License.
