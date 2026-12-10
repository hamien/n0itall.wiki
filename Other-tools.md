## Port scanner

Scans one device and shows what is answering on each open port.

- **Ports:** press Enter for 1-1024, or type a list and ranges such as `22,80,8000-8100`, or `all` for all 65,535.
- **Output:** port, the usual service for that port, and a banner where one can be read: the SSH version, the web server header, or the TLS certificate name.

A full `all` scan is slow and noisy. Use it on devices you manage.

## Service discovery (mDNS / UPnP)

Lists what devices announce about themselves, without probing them: printers, AirPlay and Chromecast devices, file shares, speakers and so on. Each device gets a block with its name, address and the services it offers.

- **mDNS** (Bonjour) finds most Apple, Google, printer and smart-home devices.
- **UPnP** finds routers, TVs and media servers. A firewall on your machine often blocks UPnP replies, so an empty UPnP list does not prove there are none.

## Ping monitor

Pings one or more hosts continuously and keeps a live line per host: packets sent, loss, minimum / average / maximum time and jitter.

- Enter several hosts separated by commas to watch them side by side.
- Give a number of pings, or press Enter to run until Ctrl-C.

Good for catching an unreliable link: loss or jitter that comes and goes shows up here when a single ping looks fine.

## Traceroute

Shows each hop between you and a target, with names and latency. It wraps the system's own tool: `traceroute` or `tracepath` on Linux, `traceroute` on macOS, `tracert` on Windows.

It stops after five silent hops in a row and says so. Many routers on the internet do not answer, so a trace that stops early does not mean the target is unreachable.

## DNS lookup

Looks up a name or address.

- **Record types:** A, AAAA, MX, TXT, NS, CNAME, SOA, PTR, SRV, CAA, or ALL. An IP address is looked up in reverse automatically.
- **Which server:** your system's resolver, a specific server you name, or **compare**, which asks your resolver and three public ones (1.1.1.1, 8.8.8.8, 9.9.9.9) and shows the answers side by side.

Compare mode is the quick way to tell "DNS is wrong here" from "DNS is wrong everywhere".

## My network info

Shows this machine's host name, system, each network interface with its address, network and MAC, the default gateway and the DNS servers.

It then asks whether to check internet access and your public IP. Only if you say yes does it contact 1.1.1.1 and api.ipify.org.

## TLS certificate check

Enter a host (and optionally a port; default 443). Shows who the certificate was issued to and by, the names it covers, when it expires, and whether your system trusts it.

A certificate that fails validation (self-signed, expired, wrong name) is still fetched and shown, with the reason it failed. Days to expiry are coloured as they get close.

## Wake-on-LAN

Sends a "magic packet" to wake a sleeping machine. Enter its MAC address or pick the device from your last scan, and confirm the broadcast address.

The target must have Wake-on-LAN enabled in its firmware and network settings, and normally must be on the same network as you. The tool can only send the packet; it cannot tell whether the machine woke up. Follow it with the ping monitor to see.

## Subnet calculator

<img src="https://raw.githubusercontent.com/hamien/n0itall/main/docs/screenshots/subnet.png" alt="Subnet calculator" width="520">

Enter a network as `192.168.10.37/22` or `192.168.10.37 255.255.252.0`. Shows the network, netmask, wildcard, broadcast address, usable range, host count and address type. It then offers to split the network into smaller subnets of a prefix length you choose.

Works fully offline.
