# IP addressing

## User VLANs

In each subnet, the first usable address is the HSRP virtual gateway. The second and third belong to multilayer switch S1 and S2.

| Site | VLAN | Department | Subnet | Gateway (HSRP) | S1 | S2 | DHCP range |
|---|---|---|---|---|---|---|---|
| HQ | 10 | MLOC | 192.168.100.0/26 | 192.168.100.1 | .2 | .3 | .4 to .61 |
| HQ | 20 | MER | 192.168.100.64/26 | 192.168.100.65 | .66 | .67 | .68 to .125 |
| HQ | 30 | MRM | 192.168.100.128/26 | 192.168.100.129 | .130 | .131 | .132 to .189 |
| HQ | 40 | IT | 192.168.100.192/26 | 192.168.100.193 | .194 | .195 | .196 to .253 |
| HQ | 50 | CS | 192.168.101.0/26 | 192.168.101.1 | .2 | .3 | .4 to .61 |
| HQ | 60 | GWA (guest) | 192.168.101.64/26 | 192.168.101.65 | .66 | .67 | .68 to .125 |
| Branch | 70 | NSO | 192.168.101.128/27 | 192.168.101.129 | .130 | .131 | .132 to .158 |
| Branch | 80 | HL | 192.168.101.160/27 | 192.168.101.161 | .162 | .163 | .164 to .190 |
| Branch | 90 | HR | 192.168.101.192/27 | 192.168.101.193 | .194 | .195 | .196 to .222 |
| Branch | 100 | MK | 192.168.101.224/27 | 192.168.101.225 | .226 | .227 | .228 to .254 |
| Branch | 110 | FIN | 192.168.102.0/27 | 192.168.102.1 | .2 | .3 | .4 to .30 |
| Branch | 120 | GWA (guest) | 192.168.102.32/28 | 192.168.102.33 | .34 | .35 | .36 to .46 |

## Servers

VLAN 130, subnet 192.168.102.48/28, gateway 192.168.102.49 (HQ-R G0/2). All addresses are static.

| Server | Address |
|---|---|
| DNS | 192.168.102.50 |
| Email | 192.168.102.51 |
| DHCP | 192.168.102.52 |
| Web | 192.168.102.53 |

| Name | Resolves to |
|---|---|
| www.mhs.local | 192.168.102.53 |
| mail.mhs.local | 192.168.102.51 |

## Internal point-to-point links

| Subnet | Router side | Other side |
|---|---|---|
| 192.168.102.64/30 | HQ-R G0/0: .65 | HQ-Multilayer-S1 G0/1: .66 |
| 192.168.102.68/30 | HQ-R G0/1: .69 | HQ-Multilayer-S2 G0/1: .70 |
| 192.168.102.72/30 | BRANCH-R G0/0: .73 | BRANCH-Multilayer-S1 G0/1: .74 |
| 192.168.102.76/30 | BRANCH-R G0/1: .77 | BRANCH-Multilayer-S2 G0/1: .78 |
| 192.168.102.80/30 | HQ-R S0/0/1: .81 | BRANCH-R S0/0/0: .82 (IPsec) |

## ISP links

| Subnet | Customer side | ISP side | Role |
|---|---|---|---|
| 195.136.17.0/30 | HQ-R S0/0/0: .1 | MAIN ISP S0/0/1: .2 | HQ primary |
| 195.136.17.4/30 | HQ-R S0/1/1: .5 | BACKUP ISP S0/0/0: .6 | HQ backup |
| 195.136.17.8/30 | BRANCH-R S0/0/1: .9 | MAIN ISP S0/0/0: .10 | Branch primary |
| 195.136.17.12/30 | BRANCH-R S0/1/1: .13 | BACKUP ISP S0/0/1: .14 | Branch backup |

These addresses are used only inside the simulation.
