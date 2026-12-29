# Design and security

## Redundancy

- **Dual-homed access switches.** Each department switch has a trunk to both multilayer switches (F0/23 and F0/24).
- **HSRP.** S1 has priority 110 and preemption on every VLAN, so it is the active gateway. S2 uses the default priority of 100 and takes over if S1 fails.
- **Spanning tree matches HSRP.** S1 is the STP root (priority 24576) and S2 is the backup root (28672). Traffic therefore reaches its active gateway without an extra switch hop.
- **Dual ISP.** The backup default route has an administrative distance of 10, so it is installed only when the primary link goes down.

```
ip route 0.0.0.0 0.0.0.0 195.136.17.2
ip route 0.0.0.0 0.0.0.0 195.136.17.6 10
```

## Routing

OSPF process 10 runs in area 0 on both edge routers and all four multilayer switches. The guest VLAN interfaces are passive, so routers don't form neighbours through a guest network. Core switches use a static default route to their site's edge router.

The edge routers also advertise a default route with `default-information originate`. If a core switch loses its router uplink, its static default disappears and it learns the OSPF default through the other core switch.

## Site-to-site VPN

| Setting | Value |
|---|---|
| Peers | 192.168.102.81 (HQ-R) and 192.168.102.82 (BRANCH-R) |
| IKE policy 10 | AES-256, pre-shared key, Diffie-Hellman group 5 |
| Transform set | `esp-aes 256 esp-sha-hmac` |
| Interesting traffic | ACL 110, mirrored at each end |

The VPN protects the leased line between the two buildings. ACL 110 matches HQ and server traffic going to branch subnets, and the reverse.

## NAT

Each edge router translates its own site's user subnets (ACL 1) to its primary ISP interface with overload. The server subnet isn't in ACL 1, so servers have no Internet access.

## Guest isolation

Guests are filtered in two places. `GUEST-POLICY` is applied inbound on the guest VLAN interface of each core switch, which stops guests from reaching other departments in the same building. A matching ACL on both LAN interfaces of each edge router acts as a second layer. In order, each one:

1. permits DHCP
2. permits DNS to 192.168.102.50
3. permits HTTP and HTTPS to 192.168.102.53
4. denies guests everything else in 192.168.0.0/16
5. permits all remaining traffic

Guests can't ping their own gateway, because its address is inside the denied range. That is expected.

## Management access

- SSH version 2 only on routers and core switches, with local accounts. Telnet is not accepted there.
- `access-class 10` limits SSH to the IT VLAN (192.168.100.192/26).
- Console sessions time out after 5 minutes, and a warning banner is shown at login.
- `service password-encryption` and `enable secret` are set on every router and switch.

The two ISP routers stand in for a provider's equipment and don't use the SSH or IT-only settings.

## Switch ports

Every department access port is fixed in access mode, and unused ports are shut down.

Every access port on SSS-S uses sticky MAC learning with the default limit of one address. The four server MACs are saved in the configuration, and F0/5 to F0/24 are shut down.
