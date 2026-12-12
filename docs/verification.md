# Verification record

The project summary states that ACL, DHCP snooping, and switch port-security behavior was tested in Cisco Packet Tracer. The original test outputs and screenshots are not currently in this repository, so the table below records the checks to preserve with the topology rather than fabricating command output.

| Check | Expected result | Evidence to add |
|---|---|---|
| Staff endpoint obtains addressing from the authorized DHCP service | Valid lease is received | Packet Tracer screenshot and addressing output |
| Rogue DHCP response from an untrusted access path | Dropped by DHCP snooping | Snooping binding/statistics or simulation event |
| Guest endpoint attempts to reach a staff or server resource | Denied by the inter-VLAN policy | ACL counters and failed connectivity test |
| Staff endpoint reaches an explicitly approved service | Allowed | Successful connectivity test and relevant ACL counters |
| Unauthorized endpoint connects to a protected access port | Restricted according to port-security policy | Port-security status and simulation event |
| Authorized endpoint uses the protected access port | Allowed | Port status and successful connectivity test |

## Evidence checklist

- [ ] Include the custom `.pkt` topology and identify Packet Tracer version.
- [ ] Add a topology screenshot with VLAN and device labels.
- [ ] Record VLAN IDs, subnets, trunk links, and gateway interfaces from the actual build.
- [ ] Capture sanitized ACL, DHCP snooping, and port-security verification output.
- [ ] Record which checks passed, failed, or were not run.

Do not include credentials, private addresses from a real network, or unrelated personal information in screenshots.
