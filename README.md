# Secure Small-Office Network

A Cisco Packet Tracer network-segmentation and security project focused on separating staff, server, and guest traffic and applying controls to reduce unauthorized access between network zones.

## Project goals

- Segment staff, server, and guest devices into separate VLANs.
- Use access control lists (ACLs) to restrict inter-VLAN traffic to approved flows.
- Enable DHCP snooping to help prevent rogue DHCP services.
- Apply switch port security to limit unauthorized devices on access ports.
- Verify expected connectivity and denied traffic in Packet Tracer.

## Design and verification

- [Network design](docs/small-office-design.md) — zones, traffic policy, and security controls.
- [Verification record](docs/verification.md) — test cases and evidence status.

## Project files

The numbered directories contain Packet Tracer labs, command notes, and course exercise material covering VLANs, routing, ACLs, DHCP-related security concepts, and other networking topics. These are supporting practice materials; they are not the dedicated small-office topology.

The custom small-office `.pkt` file, device configurations, and verification screenshots are not currently included. The design and verification pages distinguish the project summary from evidence available in this repository.

## Tools and concepts

Cisco Packet Tracer · VLANs · inter-VLAN routing · ACLs · DHCP snooping · switch port security · connectivity testing

## Safety and scope

This is a contained learning project. Use simulated or explicitly authorized equipment only.
