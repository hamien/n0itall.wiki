**n0it@ll** is a terminal networking toolkit: one command, a menu, and twelve tools for finding out what is on a network and who owns what. It is pure Python with no dependencies and needs no root or administrator rights.

<img src="https://raw.githubusercontent.com/hamien/n0itall/main/docs/screenshots/menu.png" alt="Banner and tool menu" width="520">

## Start here

- **[[Installation]]** – Linux, Windows and macOS, step by step.
- **[[Using n0it@ll]]** – the menu, picking targets, saved data.
- **[[Troubleshooting]]** – the problems people actually hit.

## The tools

| # | Tool | What it answers |
|---|---|---|
| 1 | [[Local network scanner]] | What devices are on this network? |
| 2 | [Port scanner](Other-tools#port-scanner) | What is this device running? |
| 3 | [Service discovery](Other-tools#service-discovery-mdns--upnp) | What do devices advertise about themselves? |
| 4 | [Ping monitor](Other-tools#ping-monitor) | Is this link dropping packets? |
| 5 | [Traceroute](Other-tools#traceroute) | What path does traffic take? |
| 6 | [DNS lookup](Other-tools#dns-lookup) | What does this name resolve to, and do resolvers agree? |
| 7 | [[WHOIS lookup]] | Who registered this domain? Who owns this IP? |
| 8 | [My network info](Other-tools#my-network-info) | What is this machine's own network setup? |
| 9 | [TLS certificate check](Other-tools#tls-certificate-check) | Is this certificate valid, and when does it expire? |
| 10 | [Wake-on-LAN](Other-tools#wake-on-lan) | Wake a sleeping machine. |
| 11 | [Subnet calculator](Other-tools#subnet-calculator) | What range does this network cover? |
| 12 | [Check for updates](Updating-and-releases) | Is there a newer version? |

## Reference

- **[[Privacy and outside contacts]]** – exactly what leaves your network, and when.
- **[[Updating and releases]]** – how self-update works and how a release is published.
- **[[How it works]]** – the techniques behind each tool, and the code layout.

## Use it responsibly

Scan only networks you own or have permission to test. A port scan or address sweep on someone else's network can break rules or laws, and will show up in their logs.
