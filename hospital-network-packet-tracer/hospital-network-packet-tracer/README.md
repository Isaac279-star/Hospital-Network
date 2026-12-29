# Hospital Network Design (Cisco Packet Tracer)

A two-site hospital network with redundant core switching, dual ISP links, a site-to-site IPsec VPN, and a separate server segment. Built in Cisco Packet Tracer 9.0.0.

The scenario is a fictional brief for "Melbourne Health Services", based on GuruTech Networks Project #7.

![Network topology](docs/images/topology.png)

*Labels such as `.64/30` are short for `192.168.102.64/30`.*

## What's in it

| Area | Implementation |
|---|---|
| Topology | Hierarchical design: access layer (2960), collapsed core/distribution (3560), WAN edge (2911) |
| Segmentation | 13 VLANs: 6 at HQ, 6 at the branch, 1 for servers |
| Addressing | VLSM: /26 for HQ departments, /27 for branch departments, /28 for branch guests and servers, /30 for point-to-point links |
| Gateway redundancy | HSRP on every user VLAN; the active gateway is also the spanning-tree root |
| Routing | OSPF process 10, area 0, plus floating static default routes to the backup ISP |
| Site-to-site VPN | IPsec with AES-256 and SHA-HMAC, pre-shared key |
| Internet access | NAT overload (PAT) at both sites |
| DHCP | One central server with 12 department pools, reached through `ip helper-address` relay |
| DNS and email | DNS records for `www.mhs.local` and `mail.mhs.local`; mail domain `mhs.local` |
| Wireless | One access point per department, WPA2-PSK |
| Guest isolation | Extended ACLs on the guest VLAN interfaces and the edge routers |
| Device access | SSH v2 only on routers and core switches, limited to the IT VLAN |
| Switch hardening | Unused department ports shut down; sticky-MAC port security on the server switch |

**Size:** 4 routers, 4 multilayer switches, 13 access switches, 12 access points, 4 servers and 48 client devices.

## Departments

| Site | Departments |
|---|---|
| HQ | Medical Lead Operation and Consultancy (MLOC), Medical Emergency and Reporting (MER), Medical Records Management (MRM), IT, Customer Service (CS), Guest/Waiting Area (GWA) |
| Branch | Nursing and Surgery Operations (NSO), Hospital Labs (HL), HR, Marketing (MK), Finance (FIN), Guest/Waiting Area (GWA) |
| Server-side site | DNS, email, DHCP and web servers |

## Open the project

1. Install Cisco Packet Tracer **9.0.0 or later**. Older versions may refuse to open the file.
2. Download [`packet-tracer/HOSPITAL_NETWORK_PROJECT.pkt`](packet-tracer/HOSPITAL_NETWORK_PROJECT.pkt).
3. Open it and wait for the link lights to turn green while spanning tree and OSPF converge.
4. Work through [the test plan](docs/testing.md).

## Documentation

| File | Contents |
|---|---|
| [IP addressing](docs/ip-addressing.md) | VLANs, subnets, gateways, DHCP ranges, WAN links |
| [Design and security](docs/design-and-security.md) | How each feature is configured, and why |
| [Cabling](docs/cabling.md) | Every link, port to port |
| [Test plan](docs/testing.md) | Commands and expected results |
| [Known limitations](docs/known-limitations.md) | Gaps in the current version and how to fix them |
| [configs/](configs) | Running configuration of every router and switch |

Passwords, hashes and the VPN key are replaced with `<REDACTED>` in `configs/`. The `.pkt` file still contains lab-only credentials, which should never be used on real equipment.

## Author

Isaac Sarpong ([@Isaac279-star](https://github.com/Isaac279-star))
