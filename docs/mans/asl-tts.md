# asl-tts

## NAME
`asl-tts` - ASL text to speech for `Asterisk/app_rpt`

## SYNOPSIS
Usage:

```
/usr/bin/asl-tts -n <node> ( -t "<text>" | -i <file> ) [ -v <voice> ] [ -s <speaker> ] [ -l <speed> ] [ -c ] [ -p ]
/usr/bin/asl-tts -f <file> ( -t "<text>" | -i <file> ) [ -F <format> ] [ -v <voice> ] [ -s <speaker> ] [ -l <speed> ]
```

Required arguments:

`-n <node>`: the node to play on (required unless `-f` is given)

`-t "<text>"`: the text to speak

`-i <file>`: read the text from `<file>`, or from standard input if `<file>` is `-` (instead of `-t`)

Optional arguments:

`-h`, `--help`: show help

`-v <voice>`: `male`, `female`, `custom`, or an installed voice name such as `en_US-norman-medium`. Default is set in the config file (`male`). The older form `en_US-norman-medium.onnx` also works

`-s <speaker>`: speaker id or name, for voices with more than one speaker (see `asl-tts-voice info <voice> --speakers`). Overrides the speaker of `male`, `female` or `custom`

`-l <speed>`: length scale. Below `1.0` speaks faster, above `1.0` slower

`-f <file>`: write the speech to `<file>` instead of playing it. Do not give an extension; the format's extension is added

`-F <format>`: format for `-f`: `ul` (default), `ulaw`, `gsm`, `wav`, `sln16`, `alaw`

`-c`: wait until the speech has played, then delete the file. Not suited to long text or cron jobs; clean up separately instead

`-p`: use `rpt playback` (this node and all linked nodes) rather than `rpt localplay` (this node only)

## DESCRIPTION
`asl-tts` uses the [piper](https://github.com/OHF-Voice/piper1-gpl) text to speech engine to turn text into sound that `Asterisk/app_rpt` can play, so a node can say anything without a recorded sound file for every word. Piper runs on the node itself; no cloud service is used.

By default, `asl-tts` makes `app_rpt` speak the text at once on `<node>`. To make a sound file for later use, such as an ID or a cron job announcement, use `-f <file>`. Do not give an extension; the format's extension (`.ul` by default) is added.

Making speech takes a second or two for short text, and longer for long text, mostly to load the voice.

Files for speaking are written to `/tmp/asl-tts-${USER}/` (as `root`, `/tmp/asl-tts-root`; as `asterisk`, `/tmp/asl-tts-asterisk`). They are not deleted unless `-c` is given, because `asl-tts` cannot know when Asterisk has played them. Use a `systemd` timer or `cron` job to delete old files if this becomes a problem.

Speaking requires permission to run `asterisk -rx`, so run it as `root` or as the `asterisk` user. Making files with `-f` does not.

See [Text to Speech](../adv-topics/tts.md) for more information.

## VOICES
The `asl3-tts` package includes one voice, `en_US-norman-medium`, a US English male voice. `asl-tts` offers three choices:

* `male`: `en_US-norman-medium` (the default)
* `female`: `en_US-kristin-medium`, a US English female voice, from the `asl3-tts-voice-kristin` package (`sudo apt install asl3-tts-voice-kristin`)
* `custom`: the voice, speaker and speed set in the config file

```
sudo asl-tts -n 1999 -t "Good evening"            # male
sudo apt install asl3-tts-voice-kristin
sudo asl-tts -n 1999 -v female -t "Good evening"
```

The default choice and the custom voice's settings are in `/etc/asl3-tts/asl3-tts.conf`; `asl-tts-voice list` shows them.

Hundreds more voices, in dozens of languages, are in the piper voice catalog and on [https://piperhub.org/](https://piperhub.org/). Install them with [`asl-tts-voice`](asl-tts-voice.md) and use them by name:

```
asl-tts-voice list --remote --lang en
sudo asl-tts-voice install en_US-libritts_r-medium
sudo asl-tts -n 1999 -v en_US-libritts_r-medium -s 100 -t "Good evening"
```

Voices are kept in `/var/lib/piper-tts`.

!!! note "Voice Quality"
    Everything is converted to 8 kHz for the radio, so "low" voices (16 kHz) carry all the sound the node can send. "medium" voices are larger models that some listeners find more natural; they take about twice as long to speak. "x_low" voices are the fastest on slow systems.

## FILES
`/etc/asl3-tts/asl3-tts.conf`: default voice, speaker, speed and other settings

`/var/lib/piper-tts`: installed voices

## EXAMPLE
`sudo asl-tts -n 1999 -t "Good morning"` speaks "Good morning" on node 1999.

Longer messages can be built with shell commands. For example, to speak the system's public IP address:

```bash
IPADDR=$(wget -q -O - checkip.dyndns.com | grep -Po "[\d\.]+")
sudo asl-tts -n 1999 -t "The IP address is ${IPADDR}"
```

To make a voice ID for the `idrecording` setting in [`rpt.conf`](../config/rpt_conf.md):

```bash
sudo asl-tts -f /etc/asterisk/local/node-id -F ulaw -t "This is N, 0, C, A, L, L"
```

## SEE ALSO
[`asl-tts-voice`](asl-tts-voice.md), [`asl-tts-soundpack`](asl-tts-soundpack.md), [`asl-tts-nodenames`](asl-tts-nodenames.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-tts/issues

## COPYRIGHT
Copyright (C) 2024-2026 Jason McCormick and AllStarLink under the terms of the MIT License.
