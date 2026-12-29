# Test plan

The expected results below come from the saved configurations. Run each test in Packet Tracer and add your screenshots to `docs/images/`.

| # | Test | Where | How | Expected |
|---|---|---|---|---|
| 1 | DHCP across sites | PC0, PC12 | `ipconfig` | An address from the VLAN 10 and VLAN 70 pools |
| 2 | Inter-VLAN routing | PC0 | `ping` PC1's address | Replies |
| 3 | HSRP roles | HQ-Multilayer-S1 | `show standby brief` | Active for VLANs 10 to 60 |
| 4 | Gateway failover | PC0 | Continuous ping to PC1, then power off HQ-Multilayer-S1 | A short drop, then replies resume through S2 |
| 5 | STP root | HQ-Multilayer-S1 | `show spanning-tree vlan 10` | "This bridge is the root" |
| 6 | OSPF neighbours | HQ-R | `show ip ospf neighbor` | BRANCH-R and both HQ core switches, all FULL |
| 7 | VPN | PC0, then HQ-R | Ping PC12, then `show crypto ipsec sa` | Encrypted and decrypted packet counts increase |
| 8 | NAT | PC0, then HQ-R | Ping 195.136.17.2, then `show ip nat translations` | Inside address translated to 195.136.17.1 |
| 9 | Backup route | HQ-R | Shut S0/0/0, then `show ip route` | Default route changes to 195.136.17.6 |
| 10 | SSH from IT | PC3 | `ssh -l admin 192.168.102.65` | Password prompt |
| 11 | SSH from elsewhere | PC0 | Same command | Connection refused |
| 12 | Guest to servers | PC5 (HQ guest) | Ping 192.168.102.51 | Blocked |
| 13 | Guest to web | PC5 (HQ guest) | Browse to `http://192.168.102.53` | Page loads |
| 14 | Guest isolation | PC5 (HQ guest) | Ping PC0's address | Blocked |
| 15 | Branch guest to web | PC11 (branch guest) | Browse to `http://192.168.102.53` | Page loads |
| 16 | Branch guest address | PC11 | `ipconfig` | Address from .36 to .46, mask 255.255.255.240 |
| 17 | DNS | PC0 | Browse to `http://www.mhs.local` | Page loads |
| 18 | Uplink failure | HQ-Multilayer-S1 | Shut G0/1, then `show ip route` | Default route is now learned through OSPF (`O*E2`) |
| 19 | Port security | SSS-S | `show port-security` | One learned address on each of F0/1 to F0/4 |

## Already visible in the saved file

The DHCP server holds 48 leases, four in each of the 12 pools. That matches the 48 clients and shows that relay worked for every VLAN at both sites.
