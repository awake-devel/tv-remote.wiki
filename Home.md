# TV Remote documentation

TV Remote controls a Samsung Tizen TV from a Linux PC. It comes as two programs built on one shared Rust library:

- `tv-remote`: a desktop app (GTK 4 and libadwaita).
- `tv-remote-tui`: a terminal UI, and a command-line tool for scripts.

With it you can:

- use every remote key, a touchpad and a keyboard;
- launch apps, and open YouTube videos or Netflix;
- cast video, audio and image files from your PC, with a check that tells you whether the TV can play the file and whether your network can carry it;
- turn the TV on and off, and set the volume;
- optionally use SmartThings for picture mode, input source, and power and volume when the local network can't reach the TV;
- control several TVs.

Everything except SmartThings runs on your local network. Nothing is sent to a server.

## Quick start

1. [Install](Installation) the dependencies, then run `./install.sh`.
2. [Connect to your TV](First-Connection): `tv-remote-tui tvs scan`, then `tv-remote-tui tvs add 1`, then accept the prompt on the TV.
3. Open **TV Remote** from your app launcher.

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Requirements for Arch, Debian/Ubuntu and Fedora, installing, updating, uninstalling |
| [First connection](First-Connection) | Finding the TV, pairing, TV settings to change once |
| [Using the app](Using-The-App) | The desktop app page by page, and the terminal UI keys |
| [Casting](Casting) | Direct and TV-friendly modes, what the TV plays, the network check |
| [SmartThings](SmartThings) | Optional cloud features and their one-time setup |
| [Several TVs](Multiple-TVs) | Adding, naming and switching TVs, LAN and cloud fallback |
| [Command-line reference](CLI-Reference) | Every command, with examples and exit codes |
| [Troubleshooting](Troubleshooting) | Common problems and their fixes |
| [FAQ](FAQ) | Short answers, including what Samsung allows |
| [How it works](How-It-Works) | For contributors: architecture, protocols, config file, tests |

## Supported TVs

TV Remote targets Samsung TVs running Tizen (2016 and later) that are on the same network as your PC. It was developed and tested on a 2025 QLED (Q7F series). Older or newer models use the same local interfaces, but some details can differ: see [Troubleshooting](Troubleshooting).

TV Remote is not affiliated with or endorsed by Samsung.
