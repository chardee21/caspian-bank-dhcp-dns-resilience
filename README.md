# Caspian Bank | Centralized DHCP and DNS

A Cisco Packet Tracer lab for a fictional bank, with a Baku headquarters, 15 branches, a primary data center and a disaster recovery site. The project focuses on centralized address assignment, redundant DNS, routing, segmentation and operational monitoring rather than a real bank deployment.

![Caspian Bank 15-branch network topology](topology.png)

## Network design

- 116 network devices and four simulator utility objects; 147 physical links.
- Multi-area OSPFv2 with redundant WAN links for each branch.
- DHCP split scopes on two independent IOS routers, 32 client subnets and 33 dynamic endpoints. DNS resolvers are separate from the IOS lease servers.
- Five HSRP groups at headquarters, VLAN separation, routed gateway access lists, SSHv2, port security, DHCP snooping, Dynamic ARP Inspection configuration, NTP and central syslog.
- Headquarters ACLs use physical routed gateway interfaces to preserve policy enforcement across Packet Tracer file reloads.

## RC3 label correction

The simulator inventory was rechecked on 29 December: 15 branch routers, 120 simulation objects and 147 physical links. The topology notes now cover BR1–BR15, the application server landing pages identify 15 branches, and topology.png was exported again. This is a label and content revision, not a fresh full acceptance test.

## Verification (earlier revisions)

| Test | Observed outcome |
|---|---|
| DHCP options (mixed servers, routed candidate) | 33/33 after renewal and retry |
| DNS A records, app and recovery | 66/66 after retries |
| Simultaneous branch ICMP | 15/15 permitted and 15/15 denied on warm repeat |
| HQ HSRP | 5/5 groups; D1 active and D2 standby after reload |
| HQ ACL isolation | Expected denials observed and access-list counters checked after reload |
| NTP | 42/42 synchronized in a single sweep |
| Primary-only DHCP (RC2) | 33/33 with correct split scope and primary DNS |
| Backup-only DHCP (earlier WORKING) | 33/33; current RC2 retest pending |
| WAN failover (earlier WORKING) | 15/15 after convergence |
| Authorized and unauthorized SSH (earlier WORKING) | 15/15 authorized and 15/15 unauthorized denied |
| Syslog reception (earlier WORKING) | All 42 devices observed at both collectors |

Initial traffic can lose packets during ARP or routing convergence; the warm repeat is reported separately. This is a simulation, not a production security audit.

## Known limitations and release status

RC2 recovered 33/33 DHCP clients automatically after a cold file reload, with exact DHCP options verified. No access-list configuration is reapplied by that helper. The rogue DHCP negative/positive control demonstrated snooping enforcement. A DAI negative test did not demonstrate enforcement even with additional MAC/IP validation enabled, and the simulated 2960 rejects IP Source Guard and ARP ACL commands. Do not interpret the configuration as verified production protection or claim zero vulnerabilities.

Use Cisco Packet Tracer 9.0. Open the included RC3 file, permit only the trusted local lab script if comfortable doing so, and allow routing/STP convergence. The script retries only missing dynamic client leases; it does not modify router, switch or ACL configuration. No staging script is intended for use on production networks.

## Project files (RC3 corrected copy)

- Packet Tracer file: Caspian-DHCP-DNS-15-Branch.pkt
- Address plan: addresses.csv
- Physical link inventory: links-rc2.csv
- DHCP scopes: scopes.csv
- DNS records: dns-records.csv
- Evidence: Caspian-DHCP-DNS-Validation-Report.md

## Reference

Cisco Catalyst 2960 Series Switches, Configuring Dynamic ARP Inspection: https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/15-2_3_e/consolidated_guide/b_1523e_2960p_2960c_cg/b_1522e_2960_2960c_2960s_2960sf_2960p_cg_chapter_010110.html

Cisco Networking Academy, Packet Tracer Switch Security Configuration: https://contenthub.netacad.com/courses/srwe-bridge/_common/11.6.1-packet-tracer---switch-security-configuration.pdf


- Branch inventory: branch-list.csv
- Packet Tracer export: topology.png
- SHA-256 (RC3): 3D35E7CE5B6E60408535297F06F352379B75293C6DFF2A3723887F50DD392DF0
