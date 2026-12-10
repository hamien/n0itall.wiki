## Installing

**`'pipx' is not recognized` / `'n0itall' is not recognized` (Windows)**
The window was opened before `pipx ensurepath` changed your PATH. Close it and open a new one. To install without waiting, use `py -m pipx install ...` in the current window.

**`n0itall: command not found` (Linux / macOS)**
Same cause. Run `pipx ensurepath`, then open a new terminal.

**`py --version` shows a different Python than the one just installed**
Harmless. `py` picks the newest Python on the machine; any version from 3.8 up works.

## Scanning

**The scan finds nothing, or only this machine**
- macOS: allow your terminal under System Settings > Privacy & Security > Local Network.
- Windows: allow Python through Windows Defender Firewall on private networks.
- Check you picked the right interface if the machine has several (VPN, virtual machines, Wi-Fi and wired).

**The MAC and VENDOR columns are empty for every device**
MAC addresses only exist for devices on a network this machine is directly attached to. Scanning another subnet, or scanning over a VPN, will never show them. That is how networks work, not a fault.

**MAC addresses are blank on macOS even on the local network** *(known issue)*
On recent macOS versions the system hands a placeholder address (`02:00:00:00:00:00`) to commands started by Python, even though the same command typed in Terminal shows the real one. "My network info" shows the placeholder for your own interfaces when this is happening. A fix is being worked on. Everything except the MAC and vendor columns still works.

**The vendor says "(private/randomized MAC)"**
The device is using a made-up address for privacy, which phones and laptops do on Wi-Fi. Nothing is wrong.

**A device I know is there does not appear**
It may be asleep, on another VLAN, or ignoring both ping and the ports that are checked. See [Why a device might be missing](Local-network-scanner#why-a-device-might-be-missing).

**The table wraps onto two lines per device**
The window is narrower than about 92 columns. Widen it and scan again; the columns size themselves to the window when the scan starts.

## Other tools

**Service discovery shows mDNS devices but no UPnP devices**
A firewall on your machine is probably dropping the UPnP replies (this is the usual result with `ufw` on Linux). mDNS is not affected.

**Traceroute stops after a few hops**
On Linux without `traceroute` installed, the fallback `tracepath` often stalls on internet routes. Install `traceroute`. On any system, routers that do not answer look like a stalled trace; the tool stops after five silent hops.

**WHOIS shows "withheld for privacy" for the registrant**
The registrar hides it, as most now do. See [[WHOIS lookup]].

**WHOIS shows no Operator line, or "No answer"**
The Operator line needs your DNS server to reach an outside service, and the fallback uses TCP port 43, which some office networks block. Try again; the service is sometimes slow.

**Wake-on-LAN does nothing**
The target needs Wake-on-LAN turned on in its firmware and its network adapter settings, and usually must be on the same network as you. Many laptops only wake while on mains power and wired.

## Display

**Odd characters or no colours on Windows**
Use Windows Terminal instead of the old console window.

**I want no colours**
Set `NO_COLOR=1`.

## Updating

**I am never offered updates**
The check runs once every 24 hours and only for tagged releases. Use "Check for updates" in the menu to check now. A git checkout is never updated automatically; use `git pull`.

## Reporting a problem

Open an issue at <https://github.com/hamien/n0itall/issues> with your operating system, the n0it@ll version shown under the banner, and what you saw. Remove addresses and device names you do not want public before posting scan output.
