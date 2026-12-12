# Small-office network design

## Objective

Separate staff, server, and guest devices into distinct network zones, then apply least-privilege traffic controls. This design summary follows the project description on my CV; it is not a substitute for the original Packet Tracer topology or device configuration.

## Logical layout

```mermaid
flowchart LR
    WAN[Upstream network] --> GW[Router or Layer 3 switch]
    GW --> STAFF[Staff VLAN]
    GW --> SERVER[Server VLAN]
    GW --> GUEST[Guest VLAN]
    SW[Access switch] --> STAFF
    SW --> SERVER
    SW --> GUEST
```

## Trust zones and intended policy

| Zone | Intended access |
|---|---|
| Staff | Approved access to required internal services and upstream resources |
| Servers | Reachable only on the service ports required by the office |
| Guests | Upstream access only; no access to staff or server networks |
| Network infrastructure | Management access limited to authorized administration devices |

The exact VLAN identifiers, subnets, device models, and permitted service ports should match the saved Packet Tracer project. They are intentionally not guessed here because the as-built file is not present in this repository.

## Controls

- **VLAN segmentation:** separates devices by role and creates enforceable network boundaries.
- **Inter-VLAN ACLs:** explicitly permit required flows and deny other inter-zone traffic.
- **DHCP snooping:** trusts only designated DHCP-facing paths and helps reject rogue DHCP responses.
- **Switch port security:** restricts which endpoint MAC addresses may use protected access ports.

## Design considerations

- Apply ACLs in the correct direction and verify both permitted and denied traffic.
- Mark only legitimate DHCP infrastructure-facing ports as trusted.
- Choose port-security violation behavior that fits the lab and document the expected response.
- Avoid allowing guest-to-internal traffic by default.
- Keep management access separate from ordinary user access where the topology supports it.

## Implementation evidence

The CV describes a Packet Tracer implementation and policy testing. The dedicated topology, exact configurations, and screenshots have not yet been added here; this page records the design intent without inventing those artifacts.
