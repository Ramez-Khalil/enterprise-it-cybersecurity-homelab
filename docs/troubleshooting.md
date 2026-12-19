# Verified Network & DNS Troubleshooting Cases

In October 2026, I traced two DNS failures to client settings. The lab laptop needed the resolver supplied by DHCP. The domain workstation needed the DNS service on its domain controller.

## Case 1 — IP connectivity works, names do not

| Stage | Observation |
| --- | --- |
| Expected | A test laptop on the lab VLAN should reach the Internet and resolve domain names. |
| Actual | `ping 8.8.8.8` succeeded, while a hostname lookup/connection failed. |
| Isolation test | `nslookup google.com 1.1.1.1` succeeded, demonstrating the resolver was reachable. |
| Root cause | Old manually assigned DNS servers on the laptop overrode the expected DHCP-delivered resolver settings. |
| Fix | Restored automatic DNS server assignment. |
| Verification | Hostnames resolved after the change. |

**Lesson:** successful IP reachability but failed name resolution points to a different layer than basic routing or NAT.

## Case 2 — Domain workstation queries the wrong DNS server

| Stage | Observation |
| --- | --- |
| Expected | A Windows domain client should resolve the test Active Directory domain using its domain controller. |
| Actual | The client queried the household resolver and received a response indicating the internal domain did not exist. |
| Root cause | Its selected DNS resolver was not the AD domain controller. |
| Fix | Directed the client to the domain controller for DNS and flushed the cache with `ipconfig /flushdns`. |
| Verification | Explicit `nslookup` / `Resolve-DnsName` queries against the domain controller succeeded; domain access worked. |

**Lesson:** for an AD lab, name service must point at the domain DNS service rather than a generic upstream router.

## Related lab work


Related projects: [Active Directory](active-directory.md) · [Networking](networking.md).
