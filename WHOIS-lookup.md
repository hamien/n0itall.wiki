Type a domain name or an IP address. A pasted URL or email address works too; only the host part is used.

## Looking up an IP address

<img src="https://raw.githubusercontent.com/hamien/n0itall/main/docs/screenshots/whois.png" alt="WHOIS lookup of an IP address" width="520">

| Line | Meaning |
|---|---|
| **Reverse DNS** | The name the address points back to. Often names the exact service |
| **Owner** | The organisation the address block is registered to |
| **Network** | The registered block the address sits in |
| **Operator** | The network that actually carries the address, with its AS number. This is the line that names the cloud or ISP |
| **Announced as** | The route that network advertises to the internet |
| **Registry** | Which regional registry holds the record |
| **Abuse contact** | Where to report problems with the address |

**Owner and Operator can differ.** A company can own a block that runs on someone else's network. A site hosted on Vercel, for example, shows Vercel as the owner and Amazon as the operator, because Vercel runs on AWS.

Private, loopback and other special addresses (192.168.x.x, 10.x.x.x, 127.0.0.1 and so on) are answered on the spot with no outside request, since nobody owns them.

## Looking up a domain

You get two sections.

**Registration:** registrar, registrant, created / expires / updated dates, status, name servers, DNSSEC and the registrar's abuse contact. The expiry date turns yellow under 90 days and red under 30.

**Hosting:** the name is resolved and the IP lookup above is run on the address it points to. If the name resolves to several addresses, the first is shown in full and up to five more are listed with their operator.

The hosting section uses exactly what you typed, so `www.example.com` shows the registration for `example.com` and the hosting for `www.example.com`.

## Why the registrant is usually hidden

Most registrars no longer publish who registered a domain. You will often see:

- **"withheld for privacy"** – the registrar redacted it. The country and a contact-form link are shown when they are published.
- **A privacy service's name** (for example "Domain Protection Services, Inc.") – a stand-in, not the real owner.
- **"not published by the registry"** – the registry gives no registrant at all.

No lookup tool can get around this. The registrar, dates and name servers are still reliable, and the hosting section often says more about who runs a site than the registration does.

## Where the data comes from

- **RDAP** over HTTPS, the modern replacement for WHOIS, through `rdap.org`, which redirects to the registry that holds the record. For `.com` and `.net` the registrar is asked as well.
- **Classic WHOIS** on TCP port 43 as a fallback, for registries with no RDAP (such as `.de`). Some of these publish very little.
- **Team Cymru's IP-to-ASN service** for the Operator line, through your normal DNS server.

Only the name or address you typed is sent. See [[Privacy and outside contacts]].
