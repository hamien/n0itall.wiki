n0it@ll has no accounts, no telemetry and no analytics. Scan results stay on your machine. This page lists every case where something is sent outside your own network.

| When | What is contacted | What is sent |
|---|---|---|
| Startup, at most once every 24 hours | `api.github.com` | A request for this project's list of release tags. Nothing about you or your network |
| You accept an update | `github.com` | A download of the new version |
| DNS lookup in **compare** mode | `1.1.1.1`, `8.8.8.8`, `9.9.9.9` | The name you are looking up |
| "My network info", only after you answer yes | `1.1.1.1`, `api.ipify.org` | A connection test and a request for your public IP |
| WHOIS lookup | `rdap.org` and the registry or registrar it redirects to; WHOIS servers on port 43 as a fallback; Team Cymru, through your DNS server | The domain or IP address you typed |
| Any tool you point at an internet address | That address | Pings, connections or lookups, as the tool describes |

Everything else stays on the local network: the network scanner, port scanner, service discovery, ping monitor, Wake-on-LAN and subnet calculator contact only the addresses you choose (the subnet calculator contacts nothing at all).

## Turning the update check off

Set `N0ITALL_NO_UPDATE_CHECK=1`. The check is also skipped whenever input is piped in instead of typed.

## What your own network sees

Scanning is not invisible. A network scan pings every address in the range and tries 18 ports on each device that answers; a port scan tries every port you ask for. Firewalls and intrusion-detection systems will log this. Scan only networks you own or are allowed to test.

## What is stored on your machine

The last scan, any baselines you save, and the time of the last update check, in the data folder listed in [[Using n0it@ll]]. Exports go where you run the command. None of it is uploaded.
