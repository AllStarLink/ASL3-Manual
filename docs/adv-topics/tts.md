# ASL Text-to-Speech
The `asl3-tts` package gives an ASL3 node text to speech. It uses the [piper](https://github.com/OHF-Voice/piper1-gpl) neural TTS engine, which runs on the node itself with no cloud service, and has free voices in dozens of languages.

`asl3-tts` provides four commands:

| Command | What it does |
|-|-|
| [`asl-tts`](../mans/asl-tts.md) | Speak text on a node now, or save it as a sound file |
| [`asl-tts-voice`](../mans/asl-tts-voice.md) | List, install, inspect and remove voices |
| [`asl-tts-soundpack`](../mans/asl-tts-soundpack.md) | Build a whole Asterisk voice pack, so the node's telemetry speaks in a piper voice |
| [`asl-tts-nodenames`](../mans/asl-tts-nodenames.md) | Make node name files, so connected nodes are announced by callsign |

Settings for all four are in `/etc/asl3-tts/asl3-tts.conf`.

## Installing
If the `asl-tts` command doesn't exist on your system, install the `asl3-tts` package:

```
sudo apt install asl3-tts
```

`asl3-tts` 3.0 runs on Debian 12 (Bookworm) and Debian 13 (Trixie), on amd64 and arm64 (including the Raspberry Pi).

## Speaking on a Node
By default, `asl-tts` makes `app_rpt` speak the text at once on the node given with `-n`. To say "Good morning" on node 63001:

```
sudo asl-tts -n 63001 -t "Good morning"
```

Speaking needs permission to run `asterisk -rx`, so run `asl-tts` as `root` (with `sudo`) or as the `asterisk` user (`sudo -u asterisk asl-tts ...`).

The TTS engine creates the audio and then plays it on the node. The playback follows normal `app_rpt` rules and will be played as soon as its turn arrives. The command will not preempt or "talk over" other traffic on the node. By default the text is played on the local node only (`rpt localplay`); add `-p` to play it on the node and all the nodes linked to it (`rpt playback`).

!!! note "asl-tts has a time delay"
    Making speech takes a second or two for short text, and longer for long text, mostly to load the voice. `asl-tts` is not suited to time-critical announcements. To speak the time or date, use [`asl-say`](../mans/asl-say.md), which uses the node's existing sound files.

Keep in mind the differences between quoting in a shell command. In general, `"` and `'` work the same, but double quotes allow variable substitution and single quotes do not. This can be useful if you want to create text based on a system condition. For example, to speak the system's public IP address:

```
IPADDR=$(wget -q -O - checkip.dyndns.com | grep -Po "[\d\.]+")
sudo asl-tts -n 63001 -t "The node public IP is ${IPADDR}"
```

The text or variable must not contain the same quote type used in the command unless it is escaped with a backslash, for example `"Nested \" mark"`. For long text, or text with awkward quoting, put the text in a file and use `-i`:

```
sudo asl-tts -n 63001 -i /etc/asterisk/local/net-preamble.txt
```

`-i -` reads the text from standard input, so the output of another command can be spoken directly:

```
/path/to/weather-script | sudo asl-tts -n 63001 -i -
```

!!! warning "Temporary File Cleanups"
    Files for speaking are written to `/tmp/asl-tts-<user>/` (for example `/tmp/asl-tts-root` or `/tmp/asl-tts-asterisk`) and are not deleted automatically, because `asl-tts` cannot know when Asterisk will play them. Add `-c` to wait until the speech has played and then delete the file; this is not suited to long text or cron jobs. Otherwise, if space becomes a problem, use a `systemd` timer or a `cron` job to delete old files in `/tmp/asl-tts-*`.

## Creating a Sound File for Later
To make a sound file for other uses, such as an ID or a `cron` job announcement, use `-f FILE`. `-n` is not needed. Do not give an extension; the format's extension (`.ul` by default) is added. Use `-F` to choose another format: `ul`, `ulaw`, `gsm`, `wav`, `sln16` or `alaw`.

For example:

```
sudo asl-tts -f /etc/asterisk/local/netstartsin5 -t "The club net will begin in five minutes!"
```

This creates `/etc/asterisk/local/netstartsin5.ul`, which can be played later with:

```
sudo asterisk -rx "rpt playback 63001 /etc/asterisk/local/netstartsin5"
```

To make a voice ID for the `idrecording` setting in [`rpt.conf`](../config/rpt_conf.md):

```
sudo asl-tts -f /etc/asterisk/local/node-id -F ulaw -t "This is N, 0, C, A, L, L"
```

## Voices
The `asl3-tts` package includes one voice, `en_US-norman-medium`, a US English male voice. The `-v` option of every command offers three choices:

| Choice | What it uses |
|-|-|
| `male` (default) | `en_US-norman-medium`, included in the package |
| `female` | `en_US-kristin-medium`, from the `asl3-tts-voice-kristin` package |
| `custom` | the voice, speaker and speed set in `/etc/asl3-tts/asl3-tts.conf` |

To use the female voice, install its package:

```
sudo apt install asl3-tts-voice-kristin
sudo asl-tts -n 63001 -v female -t "Good morning"
```

Both packaged voices were trained on public domain LibriVox recordings and are public domain themselves. The default choice, and the voice, speaker and speed used by `custom`, are set in `/etc/asl3-tts/asl3-tts.conf`. `asl-tts-voice list` shows what each choice uses.

### Adding Voices
Hundreds more voices, in dozens of languages, are in the piper voice catalog and on [piperhub.org](https://piperhub.org/). Use [`asl-tts-voice`](../mans/asl-tts-voice.md) to find and install them:

```
asl-tts-voice list --remote --lang en
sudo asl-tts-voice install en_US-libritts_r-medium
sudo asl-tts-voice install https://piperhub.org/model/siwis-french-fr-medium/
```

Then use the voice by name. Voices with more than one speaker take a speaker id or name with `-s` (`asl-tts-voice info <voice> --speakers` lists them), and `-l` changes the speed (below `1.0` is faster, above `1.0` slower):

```
sudo asl-tts -n 63001 -v en_US-libritts_r-medium -s 100 -t "Good morning"
```

Voices are kept in `/var/lib/piper-tts`. Remove them with `sudo asl-tts-voice remove <voice>`.

!!! note "Voice Quality"
    Everything is converted to 8 kHz for the radio, so "low" voices (16 kHz) carry all the sound the node can send. "medium" voices are larger models that some listeners find more natural; they take about twice as long to speak. "x_low" voices are the fastest on slow systems.

## Telemetry in a Piper Voice
[`asl-tts-soundpack`](../mans/asl-tts-soundpack.md) speaks every prompt Asterisk and `app_rpt` use (numbers, letters, the phonetic alphabet, times, dates, telemetry such as "connected" and "the time is", and Asterisk's voicemail and conference prompts) in a piper voice, and saves them as a new Asterisk sound language.

To build a pack in the male voice:

```
sudo asl-tts-soundpack build -v male
```

This builds about 620 prompts into `/usr/share/asterisk/sounds/en_male`, and takes about 9 minutes on a Raspberry Pi 4. Use `-S asl` to build only the numbers, letters, time words and `app_rpt` telemetry (about 230 prompts, about 2 minutes on a Pi 4).

Then set the language in the `[options]` section of `/etc/asterisk/asterisk.conf` and restart Asterisk:

```
[options]
defaultlanguage = en_male
```

Prompts that are not in the pack are still played, in the stock voice. Running `build` again only makes prompts that are missing or changed, so an interrupted build can be resumed. To change the wording of any prompt, or to say a word differently, see [`asl-tts-soundpack`](../mans/asl-tts-soundpack.md).

## Announcing Nodes by Callsign
When `app_rpt` announces a node, for example "node 2 0 0 0 connected", it first looks for a sound file named after the node number in its node names directory. [`asl-tts-nodenames`](../mans/asl-tts-nodenames.md) makes those files, so connections are announced by callsign: "W B 6 N I L connected".

To make files for your own nodes and two others, looking up their callsigns in the AllStarLink node database:

```
sudo asl-tts-nodenames --local -n 2000 -n 27339
```

Then point `app_rpt` at the files in the node's stanza in [`rpt.conf`](../config/rpt_conf.md) and reload:

```
nodenames = /var/lib/asterisk/sounds/custom/nodenames
```

Callsigns can be spelled phonetically with `--style phonetic`, and the words can be changed with a template, for example `-T "{callsign}, {location}"`. Running the same command again only remakes files that changed, so it can be run from `cron` to follow callsign changes.

## Upgrading from asl3-tts 2.x
`asl3-tts` 3.0 is a rewrite. Existing `asl-tts -n ... -t ...` and `-f` commands keep working, with these changes:

* The default voice is now `en_US-norman-medium`. The old `en_US-amy-low` voice is no longer included. Scripts that use `-v en_US-amy-low.onnx` must first reinstall it with `sudo asl-tts-voice install en_US-amy-low`.
* Voices are named without `.onnx`, e.g. `-v en_GB-alan-low`. The older form `-v en_GB-alan-low.onnx` still works.
* Voices added by hand to `/var/lib/piper-tts` still work, but single words may come out stretched or garbled. To fix that, install `python3-onnx` (`sudo apt install python3-onnx`) and reinstall the voice with `sudo asl-tts-voice install <voice> --force`.
* `-n` is no longer needed with `-f`.
* The `piper` command (`/usr/bin/piper`) is no longer installed.

## Reporting Bugs
Report bugs to [https://github.com/AllStarLink/asl3-tts/issues](https://github.com/AllStarLink/asl3-tts/issues)
