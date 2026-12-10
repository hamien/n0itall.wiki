Run `n0itall`. You get the banner, the version, and a numbered menu.

## The menu

- Type a number and press Enter to start a tool. Pressing Enter alone takes the default shown in brackets.
- `q` or the last number quits.
- When a tool finishes, press Enter to return to the menu.
- **Ctrl-C** stops a running scan or monitor and keeps what was found so far.

## Picking a target

Tools that work on one device (port scanner, ping monitor, traceroute, TLS check, Wake-on-LAN) ask for an address. You can:

- type an IP address or host name, or
- press **Enter** to pick from the devices found by your last network scan. With many devices you can type a few letters to narrow the list first.

So the usual flow is: scan the network once, then point other tools at what it found.

## Saved data

| What | When it is saved |
|---|---|
| Last scan | Automatically after every network scan |
| Baseline | Only when you choose "Save as baseline" after a scan |
| Exports (CSV / JSON) | Only when you choose to export; written to the current folder |
| Update check time | After each update check |

The data folder is:

| System | Folder |
|---|---|
| Linux | `~/.local/share/n0itall` |
| macOS | `~/Library/Application Support/n0itall` |
| Windows | `%APPDATA%\n0itall` |

Nothing saved there is sent anywhere.

## Settings

There is no settings file. Two environment variables change behaviour:

| Variable | Effect |
|---|---|
| `NO_COLOR=1` | Turns colours off |
| `N0ITALL_NO_UPDATE_CHECK=1` | Turns off the once-a-day update check at startup |
