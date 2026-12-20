# asl-tts-voice

## NAME
`asl-tts-voice` - Find, install and remove piper voices for `asl3-tts`

## SYNOPSIS
Usage:

```
/usr/bin/asl-tts-voice list [ --remote [ --lang <lang> ] [ --quality <quality> ] [ --refresh ] ]
/usr/bin/asl-tts-voice install <voice>... [ --name <name> ] [ --force ] [ --no-test ]
/usr/bin/asl-tts-voice info <voice> [ --speakers ]
/usr/bin/asl-tts-voice remove <voice>...
```

Commands (one of):

`list`: list installed voices, or the piper voice catalog with `--remote`

`install`: install voices by catalog name, URL or file

`info`: show a voice's language, sample rate and speakers

`remove`: remove installed voices

### `list` Options
`-r`, `--remote`: list the piper voice catalog instead of the installed voices

`-l <lang>`, `--lang <lang>`: filter the catalog by language, e.g. `en` or `en_GB`

`-q <quality>`, `--quality <quality>`: filter the catalog by quality: `x_low`, `low`, `medium` or `high`

`--refresh`: download the catalog again

### `install` Options
`<voice>`: catalog name (`en_US-lessac-medium`), piperhub.org model page URL, `.onnx` URL, or local `.onnx` file

`--name <name>`: install the voice under this name

`-f`, `--force`: reinstall the voice if it is already installed

`--no-test`: skip the test synthesis

### `info` Options
`<voice>`: `male`, `female`, `custom`, or an installed voice name

`-s`, `--speakers`: list every speaker's id and name

## DESCRIPTION
`asl-tts-voice` manages the piper voices used by [`asl-tts`](asl-tts.md), [`asl-tts-soundpack`](asl-tts-soundpack.md) and [`asl-tts-nodenames`](asl-tts-nodenames.md). Voices are installed in `/var/lib/piper-tts` as a pair of files: `<voice>.onnx` and `<voice>.onnx.json`.

`list` shows the `male`, `female` and `custom` choices (see [`asl-tts`](asl-tts.md)) with what each one uses, then the installed voices; the default is marked `*`. With `--remote` it lists the official piper voice catalog instead, which can be filtered by language (`--lang en` or `--lang en_GB`) and quality (`--quality low`). The catalog is cached for a day; `--refresh` downloads it again.

`install` accepts any of:

* a catalog name, such as `en_US-lessac-medium`. The download is checked against the catalog's MD5 sums.
* a piperhub.org model page, such as `https://piperhub.org/model/siwis-french-fr-medium/`. The page's `.onnx` download link is used, so community voices listed there work too.
* the URL of a `.onnx` or `.onnx.json` file, such as a voice on Hugging Face. The other file of the pair is fetched from the same place.
* a local `.onnx` file with its `.onnx.json` beside it.

`--name` installs the voice under another name, which is useful for community voices with names like "16Speakers". After installing, a short test sentence is spoken (silently) to check the voice works with piper; a voice that fails is removed.

!!! note "Piper+ Voices"
    Voices marked "Piper+" on piperhub.org need a different engine and will fail the install test.

If `python3-onnx` is installed, `install` also adds a phoneme timing output to the voice. `asl3-tts` uses it to say short text, such as single words, clearly: piper voices garble a word said on its own, so it is said at the end of a sentence and cut out. Without `python3-onnx` the voice still works, but single words may come out stretched or garbled; install `python3-onnx` and reinstall the voice with `--force` to fix that.

The same step replaces the voice's random noise with fixed noise, so it says the same text the same way every time. Without it, each run sounds slightly different.

`info` shows a voice's language, quality, sample rate, default settings and number of speakers (`<voice>` may also be `male`, `female` or `custom`); `--speakers` lists every speaker's id and name for use with the `-s` option of the other tools.

`remove` deletes installed voices.

!!! warning "Packaged Voices"
    Do not remove `en_US-norman-medium` or `en_US-kristin-medium`; they belong to the `asl3-tts` and `asl3-tts-voice-kristin` packages (remove the latter with `apt`).

## FILES
`/etc/asl3-tts/asl3-tts.conf`: `voice_dir`, `catalog_url`, `download_base` and `cache_dir` in `[voice]`

`/var/cache/asl3-tts/voices.json`: cached voice catalog

## EXAMPLE

```
asl-tts-voice list --remote --lang en --quality medium
sudo asl-tts-voice install en_US-ryan-medium
sudo asl-tts-voice install https://piperhub.org/model/16speakers-english-en-medium/ --name en_US-16speakers-medium
asl-tts-voice info en_US-16speakers-medium --speakers
```

## SEE ALSO
[`asl-tts`](asl-tts.md), [`asl-tts-soundpack`](asl-tts-soundpack.md), [`asl-tts-nodenames`](asl-tts-nodenames.md)

## BUGS
Report bugs to https://github.com/AllStarLink/asl3-tts/issues

## COPYRIGHT
Copyright (C) 2026 Jason McCormick and AllStarLink under the terms of the MIT License.
