# Known limitations

- **NAT doesn't follow the backup ISP.** The backup route works, but NAT is tied to the primary interface. After a failover, traffic leaves with the primary ISP's address, and the backup ISP has no route back to it. On real IOS, the fix is one route map per exit interface. Packet Tracer's support for this may be limited.
- **Email has no user accounts.** The mail domain is set, but mailboxes still need to be created on the server and in each client's email app.
- **One link between sites.** Inter-site traffic depends on a single serial link.
- **Older VPN algorithms.** The tunnel uses DH group 5 and SHA-1, which are outdated for production.
- **Predictable Wi-Fi keys.** The keys follow a pattern, which is acceptable only in a lab.
