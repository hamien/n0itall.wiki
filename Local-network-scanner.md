Sweeps a range of addresses and lists every device that answers.

<img src="https://raw.githubusercontent.com/hamien/n0itall/main/docs/screenshots/scan.png" alt="Scanner results" width="820">

*The devices in this screenshot are made-up sample data.*

## Choosing what to scan

1. **Current device LAN** – the network this machine is on. If it has several interfaces you pick one.
   **Remote LAN / other** – any other range you can reach.
2. **Full range** – the whole subnet, or **Partial** – a start and stop address.
3. **Filter (optional)** – type some text to show only devices whose name or vendor contains it. Press Enter to show everything.

Up to 65,536 addresses can be scanned in one go. A /24 (254 addresses) usually takes well under a minute.

## Reading the results

Only addresses with a device on them get a row.

| Column | Meaning |
|---|---|
| **IP** | The device's address |
| **MAC** | Its hardware address. Only available for devices on a network this machine is directly attached to |
| **OPEN** | Which of 18 common ports accepted a connection |
| **NAME** | Its name, from reverse DNS, then mDNS, then NetBIOS |
| **VENDOR** | The manufacturer, looked up from the MAC address |
| **RTT** | Ping round-trip time |
| **TTL** | A hint at the type of device (see below) |

**TTL key.** 64 or less usually means Linux, macOS, a phone or an embedded device. 65 to 128 usually means Windows. Above 128 usually means network gear such as switches and printers. It is a hint, not proof.

**"(private/randomized MAC)"** in the vendor column means the device is using a made-up address for privacy, as phones and laptops do on Wi-Fi. No manufacturer can be read from it.

**The 18 ports checked:** 21 ftp, 22 ssh, 23 telnet, 53 dns, 80 http, 139 netbios, 443 https, 445 smb, 554 rtsp, 631 ipp, 1883 mqtt, 3389 rdp, 5000 upnp, 5900 vnc, 8009 cast, 8080 http-alt, 9100 printer, 62078 iphone. For a full check of one device use the [port scanner](Other-tools#port-scanner).

## After the scan

- **Export to CSV** or **JSON** – writes a file in the current folder.
- **Save as baseline** – remembers this scan as "what normal looks like" for this range.

## New-device detection

Once a range has a baseline, every later full scan of the same range ends with a comparison:

- **NEW** – a device that was not in the baseline.
- **GONE** – a baseline device that did not answer this time.
- **MOVED** – a known device that now has a different IP address.

Devices are matched by MAC address where one is known, otherwise by IP. The comparison only runs when a scan finishes; a scan stopped with Ctrl-C is not compared.

## Why a device might be missing

- It is asleep or on a different network or VLAN.
- It is on another subnet and ignores both ping and all 18 ports. Without ARP there is no other way to see it.
- A firewall on this machine or between the networks is dropping the probes.
