n0it@ll uses only the Python standard library and never needs root. That rules out raw packets, so each tool is built from things an ordinary program is allowed to do.

## Finding devices without root

A classic scanner sends raw ARP or ICMP packets, which needs administrator rights. n0it@ll gets the same information indirectly, for each address:

1. **Ping** it with the system's own `ping` command.
2. **Read the system's ARP table.** Pinging an address on the local network makes the operating system do the ARP lookup itself, so the MAC address appears in its table even if the device ignores the ping. On Linux this is `ip neigh`; on macOS and Windows, `arp`.
3. **Try 18 common ports** with ordinary TCP connections. A connection that is accepted *or actively refused* proves something is there, which catches devices that ignore ping.
4. **Find a name:** reverse DNS, then a direct mDNS question to the device, then a NetBIOS name query.
5. **Look up the vendor** from the first half of the MAC address, using a manufacturer list bundled with the app (about 40,000 entries). No online lookup.

Up to 96 addresses are probed at once, and rows are printed in address order as they complete.

## Other techniques

| Tool | How |
|---|---|
| Interfaces and gateway | Linux: `ip -j`. macOS: `ifconfig` and `route`. Windows: one PowerShell call |
| DNS lookup, name resolution | A small built-in DNS client that builds and parses the packets itself, with TCP retry for large answers |
| Service discovery | mDNS by joining the multicast group on port 5353 and listening; UPnP by an SSDP search |
| Port scanner banners | Read what the service says first; if nothing, try an HTTP request; then a TLS handshake |
| TLS check | A verified handshake first, then an unverified one so a failing certificate can still be shown |
| Traceroute | Wraps the system tool and tidies its output |
| Wake-on-LAN | A UDP broadcast of the standard magic packet |
| WHOIS | RDAP over HTTPS, classic WHOIS on port 43 as a fallback, and a DNS-based IP-to-network lookup |
| Update | Reads the repository's tags from the GitHub API and reinstalls from the tag's zip |

## Code layout

```
n0itall/
  __init__.py     menu, version, tool list
  ui.py           colours, prompts, menus, progress line
  net.py          shared networking: interfaces, ping, ARP, ports, DNS, vendor lookup
  store.py        saved scans, baselines, exports, "pick from last scan"
  scanner.py      local network scanner
  portscan.py     port scanner
  discovery.py    mDNS / UPnP service discovery
  pingmon.py      ping monitor
  trace.py        traceroute
  dnstool.py      DNS lookup
  whois.py        WHOIS lookup
  netinfo.py      my network info
  tlscheck.py     TLS certificate check
  wol.py          Wake-on-LAN
  subnet.py       subnet calculator
  update.py       update check and self-update
  oui.tsv.gz      MAC vendor list
```

## Adding a tool

1. Write a module with one function that takes no arguments, prompts with `ui.ask` / `ui.choose`, and prints its result.
2. Import it in `n0itall/__init__.py` and add `("Menu name", function)` to the `TOOLS` list.
3. If it contacts anything outside the local network, add it to the README and to [[Privacy and outside contacts]].

Keep to the standard library and to things that work without root on all three systems.

## Limits that follow from the design

- No MAC addresses beyond the local network segment.
- No operating-system fingerprinting beyond the TTL hint.
- A device that ignores ping and all checked ports on a remote subnet is invisible.
- UPnP discovery depends on the local firewall letting replies in.
