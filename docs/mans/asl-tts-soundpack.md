# asl-tts-soundpack

## NAME
`asl-tts-soundpack` - Build an Asterisk voice pack from a piper voice

## SYNOPSIS
Usage:

```
/usr/bin/asl-tts-soundpack build [ -v <voice> ] [ -L <lang> ] [ -S <set> ] [ -m <manifest> ]... [ options ]
/usr/bin/asl-tts-soundpack list [ -d <dir> ]
/usr/bin/asl-tts-soundpack remove <lang>... [ -d <dir> ]
/usr/bin/asl-tts-soundpack sets [ <lang> ]
```

Commands (one of):

`build`: build or update a voice pack

`list`: list voice packs

`remove`: remove voice packs

`sets`: list the sound sets for a language (default `en`)

### `build` Options
`-v <voice>`, `--voice <voice>`: `male`, `female`, `custom`, or an installed voice name. Default is set in the config file (`male`)

`-L <lang>`, `--lang <lang>`: Asterisk language name for the pack

`-S <set>`, `--set <set>`: sound set: `full`, `asl`, `rpt` or `none`. Default is set in the config file (`full`)

`-m <file>`, `--manifest <file>`: extra manifest; may be given more than once

`--manifest-lang <lang>`: which language's manifests and sets to use. Default is the voice's language, e.g. `en`

`-s <speaker>`, `--speaker <speaker>`: speaker id or name for multi-speaker voices

`-l <speed>`, `--length-scale <speed>`: length scale; below `1.0` is faster

`-F <formats>`, `--formats <formats>`: comma list of formats: `ulaw` (default), `gsm`, `wav`, `sln16`, `alaw`

`-d <dir>`, `--sounds-dir <dir>`: Asterisk sounds directory. Default is `/usr/share/asterisk/sounds`

`--only <glob>`: build only prompts matching `<glob>`, e.g. `'rpt/*'`; may be given more than once

`--trim`, `--no-trim`: trim (the default), or keep, the silence piper puts before and after speech

`--force`: rebuild every prompt

`-n`, `--dry-run`: show what would be built

### `list` and `remove` Options
`-d <dir>`, `--sounds-dir <dir>`: Asterisk sounds directory. Default is `/usr/share/asterisk/sounds`

## DESCRIPTION
`asl-tts-soundpack` speaks every prompt Asterisk and `app_rpt` use (numbers, letters, the phonetic alphabet, times, dates, `app_rpt` telemetry such as "connected", "the time is" and "node", and Asterisk's own voicemail, conference and other prompts) in a piper voice, and saves them as a new Asterisk sound language. Set that language as Asterisk's default and the node's telemetry speaks in the new voice.

The pack is written to `/usr/share/asterisk/sounds/<lang>`. `<lang>` defaults to the voice's language and choice, e.g. `en_male` or `en_female`; for any other voice it is the language and voice name, e.g. `en_norman` for `en_US-norman-medium`, with the speaker added if one is given. Asterisk looks for a sound in `en_male` first, then in `en`, so prompts that are not in the pack are still played, in the stock voice.

To use the pack for all telemetry, set it in `/etc/asterisk/asterisk.conf` and restart Asterisk:

```
[options]
defaultlanguage = en_male
```

To use it only for some callers, set `language=en_male` on their channel (for example in [`iax.conf`](../config/iax_conf.md)) instead.

Running `build` again only makes prompts that are missing or whose wording or voice settings changed, so an interrupted build can be resumed, and editing a manifest rebuilds only what changed. Use `--force` to rebuild everything.

`asl-tts-soundpack` never writes into a directory it did not create, so the stock `en` sounds cannot be overwritten.

## SOUND SETS AND MANIFESTS
A manifest lists sound files and their words, one per line, in the same format as Asterisk's `core-sounds-en.txt`:

```
digits/1: one
rpt/thetimeis: the time is
```

Lines starting with `;` or `#` are comments. Text in [brackets], (parentheses) or &lt;angle brackets&gt; is a note, not speech, and is removed; entries with no words left, such as Asterisk's silence files and beeps, are skipped so the stock file is played.

If a voice says a word badly, give its sounds as espeak-ng phonemes in double brackets. A leading comma adds a short pause before the word:

```
phonetic/r_p: [[ɹˈəʊmiːˌəʊ]]
phonetic/d_p: [[, dˈɛltʌ]]
```

The package's English manifests are in `/usr/share/asl3-tts/manifests/en`. `asl-tts-soundpack sets` lists the named sets:

* `full` (default): every spoken Asterisk core prompt (voicemail, IVR, conference), from Asterisk's `core-sounds-en.txt`, plus everything in `asl` (about 620 prompts; about 9 minutes on a Raspberry Pi 4). Beeps and tones are not speech and keep their stock sounds.
* `asl`: numbers, letters, phonetics, time and date words, and `app_rpt` telemetry (about 230 prompts; about 2 minutes on a Pi 4)
* `rpt`: only the `app_rpt` telemetry words
* `none`: only the manifests given with `-m`

Use `-m <file>` to add your own prompts or change the wording of any prompt; later entries replace earlier ones. For a language with no packaged manifests, give `-S none -m <file>` with your translations.

## FILES
`/etc/asl3-tts/asl3-tts.conf`: defaults in `[soundpack]`; extra `sox` effects for every prompt can be set with `effects=`

`/usr/share/asl3-tts/manifests/`: packaged manifests and `sets.conf` for each language

`<lang>/.asl3-tts-soundpack.json`: record of how the pack was built

## EXAMPLE

```
sudo asl-tts-voice install en_US-lessac-medium
sudo asl-tts-soundpack build -v en_US-lessac-medium -L en_lessac
sudo asl-tts-soundpack build -v en_US-lessac-medium -L en_lessac -m my-prompts.txt
asl-tts-soundpack list
```

## SEE ALSO
[`asl-tts`](asl-tts.md), [`asl-tts-voice`](asl-tts-voice.md), [`asl-tts-nodenames`](asl-tts-nodenames.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-tts/issues

## COPYRIGHT
Copyright (C) 2026 Jason McCormick and AllStarLink under the terms of the MIT License.
