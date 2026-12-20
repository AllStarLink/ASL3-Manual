# CLI Commands and Tools

The following commands and tools are the primary AllStarLink ecosystem. Each entry contains a description of the command, link to the documentation, and what package provides the command or tool.

| Command | Description | Documentation | Package |
|-|-|-|-|
| asterisk | The main console for Asterisk and app_rpt | Normally invoked with `asterisk -r` | asl3-asterisk |
| `asl-menu` | The main text-based menu for configuring ASL | [Menu Use](menu.md) and [manpage](../mans/asl-menu.md) | asl3-menu |
| `asl3-update-nodelist` | Primary engine to update the `/var/lib/asterisk/rpt_extnodes` database like for the node dictionary. | [Node Resolution](../adv-topics/noderesolution.md) and [manpage](../mans/asl3-update-nodelist.md) | asl3-update-nodelist |
| `asl3-update-astdb` | Universal engine to provide `astdb.txt` to various applications that require the old node name database. Use this rather than a special version for every third-party app (e.g. Supermon, Node Remote, etc.) | [Node Resolution](../adv-topics/noderesolution.md) and [manpage](../mans/asl3-update-astdb.md) | asl3-update-nodelist |
| `allmon3` | The Allmon3 server process | [Allmon3](../allmon3/index.md) and [manpage](../mans/allmon3.md) | allmon3 |
| `allmon3-cmd-client` | Test tool to send a command through an Allmon3 command websocket | [manpage](../mans/allmon3-cmd-client.md) | allmon3 |
| `allmon3-passwd` | Manage the user database and passwords for Allmon3 | [Allmon3 User Management](../allmon3/usermgmt.md) and [manpage](../mans/allmon3-passwd.md) | allmon3 |
| `allmon3-status-client` | Test tool to monitor an Allmon3 status websocket | [manpage](../mans/allmon3-status-client.md) | allmon3 |
| `allmon3-voter-client` | Test tool to monitor an Allmon3 voter websocket | [manpage](../mans/allmon3-voter-client.md) | allmon3 |
| `asl-backup-menu` | Back up and restore the node configuration | [manpage](../mans/asl-backup-menu.md) | asl3-menu |
| `asl-check-install` | Display installation information and Asterisk errors for troubleshooting | [manpage](../mans/asl-check-install.md) | asl3 |
| `asl-find-sound` | Utility to help locate compatible sound devices | [manpage](../mans/asl-find-sound.md) | asl3 |
| `asl-node-auth-check` | Check for node registration and connectivity issues | [manpage](../mans/asl-node-auth-check.md) | asl3 |
| `asl-node-lookup` | Utility to test node lookup when troubleshooting Asterisk/app_rpt connectivity issues | [manpage](../mans/asl-node-lookup.md) | asl3 |
| `asl-play-arn` | Tool to play Amateur Radio Newsline or ARRL Audio News | [manpage](../mans/asl-play-arn.md) | asl3 |
| `asl-repo-switch` | Utility to change package release streams for AllStarLink | [Beta Testing](betatest.md) and [manpage](../mans/asl-repo-switch.md) | asl-apt-repos |
| `asl-say` | Tool for basic statements into Asterisk like the time | [manpage](../mans/asl-say.md) | asl3 |
| `asl-show-version` | Utility to report the package version of all related ASL3 software. Normally used in bug reports and support requests. | [manpage](../mans/asl-show-version.md) | asl3-menu |
| `asl-telemetry` | Send anonymous usage data to the AllStarLink project | [manpage](../mans/asl-telemetry.md) | asl3 |
| `asl-tts` | Text-to-speech engine for AllStarLink | [Text to Speech](../adv-topics/tts.md) and [manpage](../mans/asl-tts.md) | asl3-tts |
| `asl-tts-nodenames` | Make spoken callsign files for node announcements | [manpage](../mans/asl-tts-nodenames.md) | asl3-tts |
| `asl-tts-soundpack` | Build an Asterisk voice pack (telemetry prompts) from a piper voice | [manpage](../mans/asl-tts-soundpack.md) | asl3-tts |
| `asl-tts-voice` | Find, install and remove piper voices for `asl-tts` | [manpage](../mans/asl-tts-voice.md) | asl3-tts |
| `asl-web-ui` | Web management interface for AllStarLink nodes | [ASL Web UI](../web-ui/index.md) and [manpage](../mans/asl-web-ui.md) | asl-web-ui |
| `node-setup` | Text-based menu for setting up nodes, normally run from `asl-menu` | [Menu Use](menu.md#node-settings) and [manpage](../mans/node-setup.md) | asl3-menu |
| `radio-tune-menu` | Utility to help test, adjust, and configure devices using the USBRadio interface | Menu Use and [manpage](../mans/radio-tune-menu.md) | asl3-asterisk |
| `sa818` | CLI tool for configuration SA818/DRA818-based radio modules. Use `sa818-menu` in most cases. | [SA818 Page](../adv-topics/sa818modules.md) and [manpage](../mans/sa818.md) | asl3 |
| `sa818-menu` | Menu for configuring SA818/DRA818-based radio modules | [SA818 Page](../adv-topics/sa818modules.md) and [manpage](../mans/sa818-menu.md) | asl3 |
| `simpleusb-tune-menu` | Utility to help test, adjust, and configure devices using the SimpleUSB Radio interface | Menu Use and [manpage](../mans/simpleusb-tune-menu.md) | asl3 |
